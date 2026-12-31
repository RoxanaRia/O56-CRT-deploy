# O56-CRT Deploy Runner

Automated build and deployment runner for the private `O56-CRT` repository.

- **No source code is stored in this repository.** Source code lives privately in `RoxanaRia/O56-CRT`.
- The runner builds the source and deploys it to Cloudflare Pages.

## Targets

| Use | Payload (`client_payload`) | Result |
| --- | --- | --- |
| Main site (default) | none | `main` deployed to project `o56-crt`: https://o56-crt.pages.dev |
| A feature branch | `{"ref":"claude/crt-7b1e","project":"o56-crt-claude-7b1e","branch":"claude-7b1e"}` | https://o56-crt-claude-7b1e.pages.dev |

Triggers:

- `repository_dispatch` with event type `deploy-o56-crt` (the source repo sends this on pushes to `main`).
- `workflow_dispatch` from the Actions tab, with the inputs `ref`, `project` and `branch`.

Secrets needed (set in this repository): `GH_SOURCE_TOKEN`, `CF_API_TOKEN`, `CF_ACCOUNT_ID`.
Concurrency is per project, so branch deploys never cancel the main deploy.
