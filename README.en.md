# download-paper-collection

<!-- techdou-show:begin -->

[简体中文](README.md)

![Download Paper Collection project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Download, validate, and organize paper PDFs from an Excel literature list. Inspect the sheets and columns first, then use public sources or authorized institutional access. The reports record failures and items that need manual completion.

## What it does

- Detects headers and paper-bearing worksheets in `.xlsx` or `.xlsm` files containing titles, DOIs, source URLs, and other fields. Review ambiguous column mappings before downloading.
- Preserves the source workbook and archives papers under `<worksheet>/<journal-or-conference>/<paper title>.pdf`. Existing valid results can be reused.
- Checks PDF headers, EOF markers, file sizes, page counts, titles, and DOIs where supplied. Writes a schema report, download manifests, a run log, and a download report, with SHA-256 values for independent validation.

## Quick start

### Install

Load this skill in an Agent Skills client using [SKILL.md](SKILL.md). The core flow needs Python 3.10+, a writable local directory, and network access when downloading. Python dependencies include `openpyxl>=3.1` and `PyYAML>=6`. Install Poppler’s `pdfinfo` and `pdftotext` for deep PDF validation.

~~~bash
pip install -r requirements.txt
~~~

The institutional browser workflow also requires Node.js 18+ and Kimi WebBridge with its browser extension connected. WebBridge defaults to `127.0.0.1:10086`. The project's optional Windows command below downloads and runs an installer script. Run it only when the installation is authorized.

~~~powershell
irm https://cdn.kimi.com/webbridge/install.ps1 | iex
~~~

### Basic usage

Run from the repository root. This example uses `papers.xlsx` and writes to `./collection`.

~~~bash
python scripts/download_papers.py --input papers.xlsx --inspect-only
python scripts/download_papers.py --input papers.xlsx --output ./collection --resume
~~~

Review the inspection report. If a sheet or column is ambiguous, prepare a mapping using the [schema configuration example](references/schema-config.example.json) and pass it with `--schema-config`. `--resume` reuses valid results. `--force` attempts another download and preserves an existing valid PDF if that attempt fails.

## Download decision tree

1. Try a legitimate open-access source first.
2. For subscription content the user is entitled to access, use their authorized EZproxy, CARSI, or other institutional route. The browser path uses an existing authorized WebBridge session.
3. If a page presents a CAPTCHA, Cloudflare or Arkose challenge, single sign-on, or a one-time code, stop automation on that page. Let the user finish in the browser, then validate the manually downloaded file. Other legitimate sources or records can still be processed.
4. If no lawful full-text source is available, record the item as `manual_needed`.

For the institutional batch example, prepare `ieee_queue.json` and an authorized browser session first:

~~~bash
node scripts/institutional_proxy_batch.mjs --queue ieee_queue.json --session paper-ieee
~~~

## Security boundaries

Use only access authorized by the user. Access each host serially, with 8–15 seconds between papers on the same host. Do not bypass challenges, spoof browser fingerprints, or rotate proxies. The browser workflow uses the user's existing session and must never read, export, or display passwords, cookies, session tokens, or Authorization headers.

The direct downloader accepts authorized custom headers via `--header` and supports `--cookie` and `--cookie-file` for user configuration. Supply values privately and keep them out of README files, command examples, manifests, and logs. Reject login pages, error pages, and supplements as substitutes for the main paper PDF.

## Supported publishers

| Source | Access path and limits |
|---|---|
| arXiv, CVF (CVPR / ICCV / WACV), NeurIPS, AAAI (OJS), PMLR (ICML), ESSD (Copernicus) | Try the public PDF first. |
| MDPI | Use the public PDF and hand off any challenge to the user. |
| IEEE Xplore, ACM DL | Use an authorized institutional proxy session. |
| ScienceDirect (Elsevier), Wiley | Institutional proxy access depends on the session and the site. Manual download may be needed. |

## Validation

Validate a single PDF with the expected title and DOI, or check the whole collection independently for manifest consistency, paths, sizes, and hashes. Replace the example title and DOI with the target paper's metadata.

~~~bash
python scripts/validate_pdf_deep.py --pdf paper.pdf --title "[EN] Some Title" --doi "10.xxx/yyy"
python scripts/validate_collection.py --collection ./collection --strict
~~~

Run the skill structure, workflow, and challenge-detection checks:

~~~bash
python scripts/validate_skill.py .
python scripts/smoke_test.py --verbose
node scripts/lib/challenge_detect.mjs --test
~~~

## Documentation

- [Skill entry point and workflow](SKILL.md)
- [Workbook inspection and schema](references/workbook-schema.md)
- [Example column mapping](references/schema-config.example.json)
- [Source resolution and retries](references/source-resolution.md)
- [Agent routing](references/agent-routing.md)
- [Institutional proxy guide](references/institutional-proxy.md)
- [Publisher PDF endpoints](references/publisher-pdf-endpoints.md)
- [Browser workflow and manual handoff](references/browser-download-playbook.md)
- [Changelog](CHANGELOG.md)

## License

[MIT](LICENSE).
