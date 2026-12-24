# Security

## Reporting a vulnerability

Please report security issues privately through GitHub's **Report a vulnerability** button on the Security tab, not in a public issue. I'll reply within a week.

## How the tool is built

- **Secrets:** your Pixabay key lives in `.env`, which is git-ignored. Error messages never print the request URL, because the key travels in it.
- **Model output is data.** The topic and your notes are wrapped as untrusted input in every prompt. Model text is only ever spoken, captioned, or written to files, never run.
- **Downloads:** only from `pixabay.com` / `cdn.pixabay.com`, capped at 200 MB each, and cached under `out/.cache`. Output filenames are slugified, so a model-written title can't escape the `out/` folder.
- **Local by default:** scripts come from Ollama on `127.0.0.1`, and the voice runs on your machine. Nothing is uploaded anywhere.
- **Voice cloning is opt-in and gated.** `--voice` refuses to run without `--i-own-this-voice`. Chatterbox also adds an inaudible watermark to everything it generates.

## Accepted dependency advisories

`setuptools` stays at 81.0.0 because 82+ removes `pkg_resources`, which Chatterbox's watermarker imports. CI's pip-audit ignores these two advisories, which don't apply here:

| Advisory | What it affects | Why it doesn't apply |
|---|---|---|
| GHSA-xmj3-9gf7-h52w | setuptools' legacy wheel-to-egg installer on Windows | pip installs every wheel. setuptools is only used at runtime for `pkg_resources.resource_filename`. |
| PYSEC-2026-3447 | `MANIFEST.in` exclusions when building an sdist on macOS | This project never builds an sdist with setuptools. |

Drop the pin and the ignores as soon as `resemble-perth` stops importing `pkg_resources`.

CI also ignores one Pillow advisory, which has no fixed release as of December 23, 2026:

| Advisory | What it affects | Why it doesn't apply |
|---|---|---|
| GHSA-rr9w-vmjp-9cg9 (CVE-2026-137940) | A crash in `ImageMath` divide or modulo on a crafted image | Neither this project nor its pinned Python packages use `ImageMath`. |

Drop this ignore and update Pillow as soon as a fixed release is out.
