# O56-CRT Deploy Runner

Automated build and deployment runner for the private `O56-CRT` repository.

- **No source code is stored in this repository.**
- Source code lives privately in `RoxanaRia/O56-CRT`.
- Every push to `main` in `O56-CRT` triggers this workflow via `repository_dispatch` (or it can be triggered manually with `workflow_dispatch`).
- Builds are deployed to Cloudflare Pages: **https://o56-crt.pages.dev**
