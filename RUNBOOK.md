# RUNBOOK

## Start

1. `npm ci`
2. `npm run dev` and open http://localhost:5173.
3. Optional: copy your own ROM dump to public/rom/ti84ce.rom (never commit it).

## Stop

Press Ctrl+C in the terminal that runs the dev server.

## Deploy

1. Merge to main.
2. `.github/workflows/pages.yml` builds and force pushes dist/ to the gh-pages branch.
3. GitHub Pages serves the gh-pages branch.

## Roll back

- Revert the bad merge commit on main and push. The Pages workflow redeploys the older build.
- Or run the Pages workflow by hand (workflow_dispatch) from an older commit.

## Check health

- Open https://shreyas-tech7.github.io/Vertex/ and the calculator page.
- Check the latest "Deploy to GitHub Pages" and "pages build and deployment" runs in the Actions tab.
- `npm run scan` must say clean. It guards against a ROM or TI asset in the repo or the build.

## Rotate a key (owner steps)

This project has no secrets. The Pages workflow uses the built in GITHUB_TOKEN, which GitHub rotates on every run.

## Common errors

| Error                                    | Cause                                        | Fix                                                                    |
| ---------------------------------------- | -------------------------------------------- | ---------------------------------------------------------------------- |
| Calculator says no ROM is installed      | No file at rom/ti84ce.rom in the build       | Expected on the public site. Locally, copy your own dump to public/rom |
| `npm run scan` fails                     | A ROM or OS file sits in the repo or dist    | Move the file out of the repo                                          |
| Playwright cannot download browsers      | Sandbox blocks downloads                     | Set VERTEX_CHROMIUM_PATH and skip Firefox and WebKit                   |
| CI "Generated pages are committed" fails | src/site changed without `npm run gen:pages` | Run `npm run gen:pages` and commit the pages                           |
