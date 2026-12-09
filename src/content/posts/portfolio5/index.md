---
title: Cloud Resume Challenge - Visitor Count Rate Limiting
published: 2026-12-08
description: "How I fixed the visitor counter with rate limiting."
image: "./archdiagram.png"
tags: ["Project", "AWS", "Cloud Resume Challenge"]
category: Cloud Projects
draft: False
---

## Overview
After a long 10 months, I have finally decided it was time to fix my visitor counter. Whereas before, everytime you clicked to a new site tab or refreshed the page, it would add to the count. I'm aware that the current total count may be *slightly* bloated because of this. *Let me live a little.*

## The Desired Behavior
:::note
My thought process was that when a user checks out my website, I don't want the visitor count to be updated by that same user for another 24 hours.
:::

## Why?
If one day, a bad actor decides to attack my website with bots endlessly refreshing my page to, unbeknownst to me, make an AWS bill so outrageously expensive that I will have no choice but to take the portoflio down.

## The Fix 
I removed most of the original infrastructure of my original portfolio and kept the route53, certificate, cloudfront, and s3 files and edited them as needed. Only cloudfront and s3 have significant changes, while route53 and certificate have the same functionality as the original.

API Gateway (HTTP API)
throttles to a max of 5 requests per second
and if burst 10 over limit then error 420

If thats good then lambda grabs the salted encrypted source IP and the conditional put

dynamodb tracked
the total visitors on the site
and the visitor#<hash> which expires (TTL, 24h)

## Backend Update
`api.tf` added a `default_route_settings` to the `$default` API Gateway stage, limiting the API to 5 requests/sec with bursts of 10. The limit is shared by all callers, and the requests over it get HTTP 429. This caps Lambda and DynamoDB costs if the API if flooded.
```hcl
resource "aws_apigatewayv2_route" "default_route" {
  api_id    = aws_apigatewayv2_api.api.id
  route_key = "GET /"
  target    = "integrations/${aws_apigatewayv2_integration.lambda_integration.id}"

}

resource "aws_apigatewayv2_stage" "default_stage" {
  api_id      = aws_apigatewayv2_api.api.id
  name        = "$default"
  auto_deploy = true

  # Shared (not per-IP) limit across all callers: caps Lambda/DynamoDB/S3 spend if the API is flooded.
  # Requests above the limit get HTTP 429.
  default_route_settings {
    throttling_rate_limit  = var.api_throttle_rate_limit
    throttling_burst_limit = var.api_throttle_burst_limit
  }
}
```


`variables.tf` added the `api_throttle_rate_limit` default set to 5, and the `api_throttle_burst_limit` default set to 10, so the limits can be changed without editing the stage resource. Added `visitor_windows_hours` default set to 24, this is how long an encrypted IP is remembered before a return visit counts again.
```hcl
variable "api_throttle_rate_limit" {
  description = "Steady-state requests per second allowed on the visitor count API (all callers combined)"
  type        = number
  default     = 5
}

variable "api_throttle_burst_limit" {
  description = "Burst capacity for the visitor count API (all callers combined)"
  type        = number
  default     = 10
}

variable "visitor_window_hours" {
  description = "How long an IP is remembered before a repeat visit counts again"
  type        = number
  default     = 24
}
```


`db.tf` turned on TTL (automatic expiry) for the exisiting `nicolexanportfolio-views` table, using an `expires_at` field. Visitor entries are deleted automatically once they expire. The counter item does not have this field so it would not expire.
```hcl
resource "aws_dynamodb_table" "db" {
  name           = "${var.bucket_name}-views"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "ID"

  attribute {
    name = "ID"
    type = "S"
  }

  # Visitor markers (ID = "visitor#<hash>") carry expires_at and are auto-deleted after it passes.
  # The counter item has no expires_at, so it is never deleted.
  ttl {
    attribute_name = "expires_at"
    enabled        = true
  }

  tags = {
    Project = var.domain_name
  }
}

resource "aws_dynamodb_table_item" "initial_views" {
  table_name = aws_dynamodb_table.db.name
  hash_key   = aws_dynamodb_table.db.hash_key

  item = jsonencode({
    "ID"    = { "S" = "nicolexanportfolio" }
    "views" = { "N" = "2289" }
  })

  lifecycle {
    ignore_changes = [item]
  }
}
```

`lambda.tf` adds a `random_password.ip_hash_salt` resource to encrypt visitor IPs so that the raw IPs are **never** stored. We also added the `VISITOR_WINDOW_HOURS` and `IP_SALT_HASH` environment variables to the Lambda alongside `TABLE_NAME`.

``hcl
resource "aws_lambda_function" "view_counter" {
  function_name = "${var.bucket_name}-view-counter"
  handler       = "view_counter.lambda_handler"
  runtime       = "python3.11"
  role          = aws_iam_role.lambda_exec_role.arn
  filename      = data.archive_file.lambda.output_path

  source_code_hash = data.archive_file.lambda.output_base64sha256

  environment {
    variables = {
      TABLE_NAME           = aws_dynamodb_table.db.name
      VISITOR_WINDOW_HOURS = tostring(var.visitor_window_hours)
      IP_HASH_SALT         = random_password.ip_hash_salt.result
    }
  }
}
```

`view_counter.py` reads the caller's IP from the `requestContext.http.sourceIp` and API Gateway takes it from the network connection, so a header can't spoof it. Added `visitor_id()`, which hashes the IP with the salt (HMAC-SHA256) into an ID of the form: `visitor#<hash>`, **for legal and security compliance reasons I cannot see your IP, it's encrypted.** Added `claim_visit()` with a single conditional `put_item` which succeeds only if the visitor has no entry or the entry has expired.

```py
VISITOR_PREFIX = "visitor#"

dynamodb = boto3.resource("dynamodb", region_name="us-east-1")
table = dynamodb.Table(os.environ.get("TABLE_NAME", "nicolexanportfolio-views"))

VISITOR_WINDOW_SECONDS = int(float(os.environ.get("VISITOR_WINDOW_HOURS", "24")) * 3600)
IP_HASH_SALT = os.environ.get("IP_HASH_SALT", "").encode()


def visitor_id(ip):
    """Salted HMAC of the IP so raw addresses are never stored."""
    digest = hmac.new(IP_HASH_SALT, ip.encode(), hashlib.sha256).hexdigest()
    return f"{VISITOR_PREFIX}{digest}"


def claim_visit(vid, now):
    """
    Record this visitor and return True if the visit should be counted:
    no marker exists, or the existing marker has expired. The conditional write is
    atomic, so concurrent requests from the same IP are counted once. The condition
    checks expires_at itself, so it doesn't matter when DynamoDB TTL actually deletes.
    """
    try:
        table.put_item(
            Item={"ID": vid, "expires_at": now + VISITOR_WINDOW_SECONDS},
            ConditionExpression="attribute_not_exists(ID) OR expires_at < :now",
            ExpressionAttributeValues={":now": now},
        )
    except ClientError as e:
        if e.response["Error"]["Code"] == "ConditionalCheckFailedException":
            return False  # seen within the window
        raise
    return True
```

### Visitor Count Request Logic
```
Browser ──GET /──► API Gateway ──over limit?──► 429 ──► site retries, shows saved count
                        │
                        ▼
                     Lambda: hash IP → put visitor#<hash> IF none OR expired
                        │
          ┌─────────────┴──────────────┐
      put succeeded               condition failed
      (new in 24h)                (seen in last 24h)
          │                            │
   ADD views + 1                  GET views
          └─────────────┬──────────────┘
                        ▼
                 200 {"views": N}
```

`tests/test_counter.py` contains new logic to test 8 different cases:
- a new visitor is counted, and the expiry, condition and values are sent to DynamoDB are correct
- a repeat visitor within the 24h window is not counted
- the window defaults to 24h
- the raw IP is never stored
- a visitor entry can't overwrite the counter item
- different IPs get different IDs
- an event with no IP still works
- unexpected DynamoDB errors are raised


## Frontend Update
`src/components/Navbar.astro` fixed a bug to only ever write a real number into the counter whereas in testing, the throttled request would return `{"message":"Too Many Requests"}`. The count is also saved in the browser (`localStorage`) while the request runs. If the request returns a throttled (`429`), a server-error (`5xx`), or a network-failure, it will retry after 1, 2, and then 4 seconds. A throttled request never reaches Lambda, so retrying will not update the visitor count unintentionally. If every retry fails, the saved count remains without an error.

```astro
<script>
const VIEW_COUNTER_URL = "__VIEW_COUNTER_URL__";
const VIEW_CACHE_KEY = "viewCount";
const RETRY_DELAYS_MS = [1000, 2000, 4000]; // throttling is per-second, so a short wait clears it

function showViewCount(views: number | string) {
  const counter = document.getElementById("view-counter");
  if (counter) {
    counter.textContent = `${views}`;
  }
}

function readCachedViews(): string | null {
  try {
    return localStorage.getItem(VIEW_CACHE_KEY);
  } catch {
    return null;
  }
}

function cacheViews(views: number) {
  try {
    localStorage.setItem(VIEW_CACHE_KEY, String(views));
  } catch {}
}

const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

// The API only increments for a new visitor (once per IP per 24h) and returns the
// current count for everyone else. A throttled (429) request never reaches the
// Lambda, so retrying it is safe: a new visitor is still counted exactly once.
async function fetchViewCount() {
  const cached = readCachedViews();
  if (cached !== null) {
    showViewCount(cached); // show the last known count immediately, no blank or "undefined"
  }

  for (let attempt = 0; attempt <= RETRY_DELAYS_MS.length; attempt++) {
    try {
      const response = await fetch(VIEW_COUNTER_URL);
      if (response.ok) {
        const data = await response.json();
        if (Number.isFinite(data?.views)) {
          showViewCount(data.views);
          cacheViews(data.views);
          return;
        }
      } else if (response.status !== 429 && response.status < 500) {
        return; // not retryable; keep the cached count on screen
      }
    } catch {
      // network error: retry below
    }
    if (attempt < RETRY_DELAYS_MS.length) {
      await sleep(RETRY_DELAYS_MS[attempt]);
    }
  }
  // All retries used up: the cached count (if any) stays on screen, no error shown.
}


if (document.readyState === "loading") {
  document.addEventListener("DOMContentLoaded", fetchViewCount);
} else {
  fetchViewCount();
}
</script>
```

## Resources
Feel free to check out the source code for both the cloud infrastructure and portfolio source code.

::github{repo="nicolexan/nicolexanportfolio"}

::github{repo="nicolexan/cloud"}

:::note[Reflection]
This was on my to-do list for ages. I have gained inspiration for a new project so I wanted to knock this out before starting on it. More on that in the future.
:::