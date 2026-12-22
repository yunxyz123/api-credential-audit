# Audit API credentials and balances before production

<!-- adc-guide-date=2026-12-22 -->

A support worker fails while its Ace Data Cloud Application still shows Credits. Before recharging, check whether the worker's own credential has expired, reached its cap, or lost access to the endpoint. An Application balance tells you about quota, not whether any particular key can make a call.

This walkthrough turns Ace Data Cloud's production governance guide into a release check. The example runs offline by default; its optional live mode reads Application metadata without making a billable business API call.

## Prerequisites

- Python 3.9+ (standard library only).
- For live mode: an Ace Data Cloud Application you own, its ID, and an Account Token from the [Account Token Console](https://platform.acedata.cloud/console/platform-tokens?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=api_credential_audit_readme_api_key). An OAuth token needs `applications:read`. Inject the token as `PLATFORM_TOKEN` with your secret manager; don't put it in the README, shell history, or worker configuration.

## 1. Give the worker its own key

Create a runtime API Credential for the worker's Application. In the [credential creation reference](https://platform.acedata.cloud/documents/platform-credential-create?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=api_credential_audit_readme_docs), map `application_id` to the paying Application, use a recognizable `name` such as `support-worker-prod`, set `limited_amount` in Credits and `expired_at` as an explicit timestamp, and set `allowed_api_ids` to the endpoint UUIDs the worker needs. **An empty allowlist means unrestricted, not denied.** Store the returned secret securely and keep its credential ID in the deployment inventory. Do not embed the Account Token in the worker; the runtime credential and Account Token authorize different surfaces.

## 2. Run a quota preflight

Save the code as `quota_check.py`. The offline fixture represents a worker with 6 Credits left and a 10-Credit alert threshold. The live path reads exactly one page of owned Applications per request and searches by ID; it never prints raw responses or credentials.

```python
import json
import os
import sys
from decimal import Decimal
from urllib.error import HTTPError, URLError
from urllib.parse import urlencode
from urllib.request import Request, urlopen

BASE = "https://platform.acedata.cloud/api/v1/applications/"


def find_application(application_id, token):
    offset = 0
    while True:
        query = urlencode({"user_id": "me", "affiliation": "owner", "limit": 100,
                           "offset": offset, "ordering": "created_at"})
        request = Request(f"{BASE}?{query}", headers={
            "Authorization": f"Bearer {token}", "Accept": "application/json"})
        with urlopen(request, timeout=10) as response:
            page = json.load(response)
        for item in page["items"]:
            if item["id"] == application_id:
                return item
        offset += len(page["items"])
        if not page["items"] or offset >= page["count"]:
            raise SystemExit("UNKNOWN: Application not found in owned Applications")


def check(app):
    if app.get("disabled"):
        return "BLOCKED: Application is disabled"
    remaining = app.get("remaining_amount")
    unit = (app.get("service") or {}).get("unit")
    if remaining is None or unit != "Credit":
        return "UNKNOWN: no comparable Credit balance"
    if Decimal(str(remaining)) < Decimal("10"):
        return f"ALERT: remaining {remaining} Credit (< 10 Credit)"
    return f"OK: quota threshold met ({remaining} Credit remaining)"


if __name__ == "__main__":
    application = {"remaining_amount": "6", "service": {"unit": "Credit"},
                   "disabled": False}
    if sys.argv[1:] == ["--live"]:
        try:
            application = find_application(os.environ["APPLICATION_ID"],
                                           os.environ["PLATFORM_TOKEN"])
        except KeyError:
            raise SystemExit("UNKNOWN: missing live configuration or response field")
        except HTTPError as error:
            raise SystemExit(f"UNKNOWN: application list returned HTTP {error.code}")
        except (URLError, TimeoutError):
            raise SystemExit("UNKNOWN: could not reach the management API")
    elif len(sys.argv) != 1:
        raise SystemExit("Usage: python3 quota_check.py [--live]")
    result = check(application)
    print(result)
    sys.exit(0 if result.startswith("OK:") else 1)
```

```text
$ python3 quota_check.py
ALERT: remaining 6 Credit (< 10 Credit)
```

The fixture exits with status 1 so a deployment gate can surface the alert. To read real metadata, supply `APPLICATION_ID` and `PLATFORM_TOKEN` and run `python3 quota_check.py --live`. The 10-Credit threshold is a local example, not a platform default. An alert is not proof of an outage: inspect expiry, credential restrictions and service status separately. Eligible Usage Applications can have global balance fallback, and administrator-authorized overdraft is a separate setting; do not infer either from the remaining amount.

## 3. Triage a failure before changing billing policy

Use the [usage records reference](https://platform.acedata.cloud/documents/platform-usage-list?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=api_credential_audit_readme_docs) to filter a short time window by both Application ID and credential ID. Use the diagnostic that answers your question:

| Symptom | Next check |
| --- | --- |
| Management read reports 401/403 | Check the Account Token, read permission and Application ownership. A runtime key is not a management token. |
| Positive Application balance, but one worker is blocked | Check that key's expiry, cap and endpoint allowlist before increasing the Application balance. |
| Billing differs from the request count | Use `perspective=billing` and inspect `deducted_amount`; use `actor` when diagnosing calls initiated by your account. |
| A trace has no request or response body | The original guide documents 30-day body retention versus 60 days for call records and billing summaries. Use status, trace ID and billing fields where available. |
| A key may have leaked | Revoke it promptly, then review usage by credential ID. For planned rotation, provision a separate restricted key, update the worker, verify the cutover, then revoke the old key. |

## Sources

- [Ace Data Cloud: Production API Governance](https://platform.acedata.cloud/blog/production-api-credential-balance-governance?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=api_credential_audit_readme_source_blog) — original article.
- [Application list API reference](https://platform.acedata.cloud/documents/platform-application-list?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=api_credential_audit_readme_docs) — authentication, query parameters, pagination, and balance units.
- The official credential creation and usage records references are linked in the relevant steps above.
