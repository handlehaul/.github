# Security policy

## Reporting a vulnerability

Please email **support@handlehaul.com** with the subject line "Security". Do not open a public issue, pull request or discussion for a security problem.

Include what you can:

- the affected host, endpoint, repository or package and version
- steps to reproduce, or a proof of concept
- what an attacker could do with it
- any `request_id` values from your tests

We acknowledge reports within 3 business days, keep you updated while we work on a fix, and credit you when the fix ships if you want to be named.

## Scope

- `handlehaul.com` and `api.handlehaul.com`, including the REST API, the MCP server at `https://api.handlehaul.com/mcp` and the dashboard
- the code in the repositories of this organization (SDKs, MCP metadata, skill)

## Guidelines

- Test only with accounts and API keys you own. Sandbox (`hh_test_`) keys are the safest way to test.
- Do not access, change or delete data that is not yours, and stop as soon as you reach someone else's data.
- Do not run denial-of-service tests, spam, social engineering or physical attacks.
- Give us reasonable time to fix the issue before you disclose it.

If you act in good faith within these guidelines, we will not pursue legal action over your research.

## Leaked API keys

If you find a HandleHaul API key (`hh_live_…`, or `kd_live_…` on older keys) in a public place, email support@handlehaul.com with the location. Key owners can revoke or rotate a key in the dashboard at any time.
