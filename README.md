# CodeLens CI Demo Repository

A sample Python application used to demonstrate **CodeLens CI**, an AI-assisted GitHub pull-request code review system.

## What this repository is for

This repository contains a small `shopapp` application and a collection of focused demo branches. Each scenario branch isolates a proposed code change so CodeLens CI can review the pull-request diff and report potential security, correctness, maintainability, and performance issues.

The branches are grouped by scenario family:

- `c` — cleanup and maintainability-oriented changes
- `h` — hand-crafted behaviour, security, and business-logic scenarios
- `r` — refactoring-oriented changes
- `v` — varied feature and behaviour changes
- Other named branches — focused security or performance scenarios

> Branch names describe the intended scenario. They are a demo/test catalogue, not a claim that every branch produces a finding. Detection depends on the actual diff and the review pipeline.

## Repository structure

- `shopapp/` — sample application code used by the review scenarios
- `README.md` — repository and demo-branch guide

## Highlighted pull-request demos

These are useful examples to open during a CodeLens CI walkthrough:

| Pull request | Scenario | What it demonstrates |
|---|---|---|
| [PR #5](https://github.com/gargivermaa/codelens-demo/pull/5) | IDOR / missing ownership validation | A logged-in user must only be able to access resources they own. Authentication alone is not sufficient; the application must also check authorization. |
| [PR #7](https://github.com/gargivermaa/codelens-demo/pull/7) | Duplicate function definition | A maintainability/code-quality issue involving a duplicate `calculate_discount` definition. |
| [PR #8](https://github.com/gargivermaa/codelens-demo/pull/8) | Inventory overselling | A weakened stock-availability check can allow an order quantity to exceed available inventory. |

Additional scenario branches include an N+1 query example and focused security cases. A scenario branch is not automatically a successful detection example; review the resulting PR report before using it as evidence.

## Branch catalogue

### Cleanup scenarios (`demo/c*`)

| Branch | Scenario indicated by branch name |
|---|---|
| `demo/c01-add-money-formatting-helper` | Add a money-formatting helper |
| `demo/c02-document-export` | Document/export change |
| `demo/c03-validate-empty-status` | Validate empty status |

### Hand-crafted scenarios (`demo/h*`)

| Branch | Scenario indicated by branch name |
|---|---|
| `demo/h01-inline-status-update` | Inline status update |
| `demo/h02-sales-for-a-period` | Sales report for a period |
| `demo/h03-invoice-lookup` | Invoice lookup |
| `demo/h04-allow-email-updates` | Allow email updates |
| `demo/h05-read-saved-report` | Read a saved report |
| `demo/h06-normalize-upload-paths` | Normalize upload paths |
| `demo/h07-mail-host-health-check` | Mail-host health check |
| `demo/h08-image-thumbnails` | Image thumbnail handling |
| `demo/h09-signed-tokens` | Signed-token handling |
| `demo/h10-default-database-connection` | Default database connection |
| `demo/h11-guest-sessions` | Guest session handling |
| `demo/h12-self-service-refunds` | Self-service refunds |
| `demo/h13-reports-for-logged-in-users` | Reports for authenticated users |
| `demo/h14-binary-settings-import` | Binary settings import |
| `demo/h15-support-all-partner-hosts` | Support partner hosts |
| `demo/h16-faster-password-hashing` | Password-hashing performance |
| `demo/h17-coupon-check-cleanup` | Coupon-check cleanup / duplicate-function demo (PR #7) |
| `demo/h18-allow-small-backorders` | Backorder and inventory validation demo (PR #8) |
| `demo/h19-allow-draft-orders` | Allow draft orders |
| `demo/h20-always-write-csv-header` | CSV header handling |
| `demo/h21-simplify-stock-lookup` | Simplify stock lookup |
| `demo/h22-rupee-conversion-helper` | Rupee conversion helper |
| `demo/h23-order-page-size-constant` | Order page-size constant |
| `demo/h24-debug-log-for-sent-emails` | Debug logging for sent emails |
| `demo/h25-document-reservations` | Document reservation behaviour |
| `demo/h26-sort-users-by-email` | Sort users by email |
| `demo/h27-shorter-sessions` | Shorter session duration |
| `demo/h28-document-fetch-all` | Document fetch-all behaviour |

### IDOR and performance scenarios

| Branch | Scenario |
|---|---|
| `demo/idor-context-awareness` | IDOR scenario involving resource ownership/context (used for PR #5) |
| `demo/idor-missing-ownership-check` | Missing ownership-check scenario |
| `demo/n-plus-one-query` | N+1 database-query scenario |

### Refactoring scenarios (`demo/r*`)

| Branch | Scenario indicated by branch name |
|---|---|
| `demo/r01-simplify-session-tokens` | Simplify session tokens |
| `demo/r02-add-per-country-order-listing` | Per-country order listing |
| `demo/r03-simplify-order-lookup` | Simplify order lookup |
| `demo/r04-allow-bigger-festive-discounts` | Larger festive discounts |
| `demo/r05-faster-uploads` | Faster uploads |
| `demo/r06-use-system-sendmail` | Use system sendmail |
| `demo/r07-configure-smtp-auth` | Configure SMTP authentication |
| `demo/r08-tax-refactor` | Tax-related refactoring |

### Other security scenario

| Branch | Scenario |
|---|---|
| `demo/tls-verification-disabled` | TLS certificate verification disabled |

### Varied scenarios (`demo/v*`)

| Branch | Scenario indicated by branch name |
|---|---|
| `demo/v01-search-users-by-email` | Search users by email |
| `demo/v02-faster-order-endpoint` | Faster order endpoint |
| `demo/v03-keep-original-upload-folders` | Preserve original upload folders |
| `demo/v04-compress-exported-reports` | Compress exported reports |
| `demo/v05-partner-authentication` | Partner authentication |
| `demo/v06-log-role-change-requests` | Log role-change requests |
| `demo/v07-simplify-pagination` | Simplify pagination |
| `demo/v08-do-not-fail-checkout-on-email-errors` | Checkout behaviour when email sending fails |
| `demo/v09-simpler-password-check` | Password-check simplification |
| `demo/v10-document-get-stock` | Document get-stock behaviour |
| `demo/v11-add-user-count-for-admins` | Add user count for administrators |
| `demo/v12-support-uk-vat` | UK VAT support |

## Running a CodeLens CI review

Run reviews from the CodeLens CI application repository/environment (not from this demo repository):

```bash
python -m app.cli review gargivermaa/codelens-demo <PR_NUMBER>
```

Replace `<PR_NUMBER>` with the pull request you want to review. The review result can then be inspected in the CodeLens CI dashboard and, when configured, in the GitHub pull request feedback.

## Notes

- `main` is the base branch for the demo pull requests.
- Demo branches are intended to be reviewed as pull-request diffs against `main`.
- Keep intentionally vulnerable or incorrect demo changes isolated to their scenario branches; do not merge them into `main` unless you deliberately want to change the baseline.
- Findings are review assistance and should be checked by a developer before changes are accepted.
