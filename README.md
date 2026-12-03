# IPC-CFX PCB Validation Documentation

This repository stores the public GitHub Pages documentation site for IPC-CFX PCB Validation.

Public entry points:

```text
/                                            Documentation landing page
/usage-manual/                               Latest IPC-CFX PCB Validation end-user manual
/manuals/ipc-cfx-pcb-validation/versions.html  Version selector
```

Published manual: https://sick-engineering-hub-apac.github.io/ipc-cfx-pcb-validation-documentation/usage-manual/index.html

## Repository Layout

```text
.
|-- .github/workflows/deploy-pages.yml  GitHub Pages CI/CD workflow
|-- assets/site/                        Shared CSS and JavaScript for index pages
|-- manuals/ipc-cfx-pcb-validation/     Manual source files
|   |-- manifest.json                   Manual metadata and published versions
|   `-- versions/v1.0.0/                Prepared end-user manual pages and assets
|-- tools/Build-Site.ps1                Builds the publishable static site into _site/
`-- _site/                              Generated site output, ignored by Git
```

## Build Locally

```powershell
.\tools\Build-Site.ps1
```

Open `_site/index.html` in a browser to check the generated site.

## Publish

The GitHub Actions workflow deploys the generated static site to GitHub Pages when a `v*` tag is pushed or when the workflow is started manually.

Recommended release flow:

```bash
git add .
git commit -m "Add IPC-CFX PCB Validation documentation"
git push origin main
./tools/release-docs.sh
```

The release script reads the default tag from `manuals/ipc-cfx-pcb-validation/manifest.json` field `latest`.