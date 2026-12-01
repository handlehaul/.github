# Contributing

Thanks for helping improve HandleHaul's open-source repositories: the SDKs, the MCP server metadata and the Agent Skill.

## Before you start

- **Bugs:** open an issue with the "Bug report" template. Include the SDK or tool version, a minimal example and the `request_id` from the response. Never paste your API key.
- **Features:** open an issue first so we can agree on the shape before you write code.
- **Questions about your account, billing or the API itself:** email support@handlehaul.com instead of opening an issue.
- **Security problems:** follow [SECURITY.md](SECURITY.md). Do not open a public issue.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep the change focused: one fix or feature per pull request.
3. Add or update tests and docs for anything you change.
4. Use a sandbox (`kd_test_`) key for tests. Never commit a key, a `.env` file or real API responses that contain personal data.
5. Describe what changed and why in the pull request.

By contributing, you agree that your contribution is licensed under the repository's license (MIT).

## Ground rules

- HandleHaul covers public data only. Contributions that try to reach private accounts or non-public data, get around rate limits or credit charges, or support uses forbidden by the [acceptable use policy](https://api.handlehaul.com/docs/acceptable-use) will not be accepted.
- Be respectful. Harassment of any kind is not tolerated in issues, pull requests or discussions.
