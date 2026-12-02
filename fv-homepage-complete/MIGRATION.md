# Frank Vallentin — C64 Hugo website

## Run locally

From the extracted `fv-homepage-complete` folder, run `hugo server`, then open http://localhost:1313. To build static HTML, run `hugo` (output in `public/`). Hugo must support Goldmark passthrough (v0.122 or newer). No theme download is required.

## Content

All five personal pages were migrated from the supplied archived HTML, preserving their wording, publication numbering, order, and lists. Programs and previous placeholder sections are removed. Source snapshot URLs and dates appear in the front matter. The CV is from May 2026; activities, publications and students from October 2026; the contact page from November 2026. No newer content has been invented or added. Activities retain the source's year order. The old styling, toolbar and tracking scripts were not copied. The Markdown body remains editable. arXiv and other external URLs point to the original destinations; university-hosted downloads retain their Wayback URLs. Their availability was not verified. See `migration-report.json` for counts.

## Portrait

The portrait was visible in the conversation but the image bytes were not exposed to the file runtime. The original university and Wayback URLs could not be retrieved here. To use the supplied photograph locally, save it as `static/images/portrait.jpg` (JPEG). The homepage automatically prefers that local file over the archived image. The original archive link is retained as a fallback; the actual photo is not bundled.

## Publish

Copy the project files into your existing `frankvallentin.github.io` Git repository, keeping its `.git` directory. Do not copy the `.git` directory of another project. Remove old placeholder content if present. Select GitHub Actions under Settings → Pages → Build and deployment → Source, and use the standard Hugo Pages workflow (https://gohugo.io/host-and-deploy/deploy-to-github-pages/). Commit and push. No deployment has been performed here.

## Validation

The archive content and configuration were parsed, publication identifiers and student list counts compared, and JavaScript syntax checked. Hugo itself is not installed in the execution environment, so a real Hugo build remains to be tested on your Mac.
