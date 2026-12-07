# Release Note Agent

Python project for turning GitHub pull request context into structured release notes. The CLI can inspect a pull request, generate a draft with Amazon Bedrock and optionally post a preview. Publishing to a GitHub Release is a separate command.

## Start here

From the repository root, install the dependencies in a virtual environment and inspect the CLI options.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m agents.release_notes_agent --help
python -m agents.release_notes_agent generate --help
```

To inspect PR context, configure `GITHUB_TOKEN` or `GITHUB_PAT` outside the repository and pass the owner, repository and PR number.

```bash
python -m agents.release_notes_agent --owner OWNER --repo REPO --pr 123 --json
```

Draft generation also needs AWS credentials with access to the configured Bedrock model. See [environment settings](configs/config.py). Use `--no-comment` when generating a draft for local inspection, as the CLI enables preview comments by default.

## Follow the workflow

| Part | Where to read |
| --- | --- |
| CLI and PR context | [Release notes agent](agents/release_notes_agent.py) |
| Pull request source | [GitHub MCP and REST fallback](utils/pr_data_source.py) |
| Prompts and structured draft | [Prompts](prompts/) and [output validation](utils/structured_output.py) |
| Publish permissions and safeguards | [Permissions](utils/permissions.py), [idempotency](utils/idempotency.py), and [release publisher](utils/release_publisher.py) |

This repository contains the Python CLI and supporting modules. The setup above describes the source interface. Live GitHub and Bedrock calls require credentials and a target repository.

[MIT license](LICENSE)
