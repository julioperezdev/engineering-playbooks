---
name: structured-logging-cloudwatch
description: Create structured application logs and CloudWatch Logs Insights-friendly patterns. Use this when adding logs, audit logs, exception logs, or diagnostic observability in backend APIs.
license: Proprietary
---

# Purpose
Standardize logs so they are queryable, consistent, and useful for debugging, audit, and monitoring.

# When to use
- Adding new endpoint logs
- Adding exception logs
- Adding audit trail logs
- Improving CloudWatch queryability

# Rules
- Prefer stable keys over free text.
- Include correlation-friendly fields when available.
- Distinguish info, warning, error, and audit events.
- Do not log sensitive secrets or full tokens.
- Make message structure easy to query in CloudWatch Logs Insights.

# Required fields when available
- event
- username
- endpoint
- method
- status
- traceId / requestId
- module
- exceptionType
- businessId / entityId

# Deliverables
- log pattern
- example log statements
- CloudWatch Logs Insights queries