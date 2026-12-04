# Merih Filiz — GitHub Profile Pack

Target repository: `merihfiliz/merihfiliz`

## Install

1. Download and extract this ZIP.
2. Upload/replace `README.md` in the root of `merihfiliz/merihfiliz`.
3. Upload the entire `.github` folder, preserving its path:
   `.github/workflows/*.yml`
4. Commit to the `main` branch.
5. Open **Settings → Actions → General → Workflow permissions** and select
   **Read and write permissions**.
6. Open **Actions** and run these workflows manually:
   - Generate Contribution Arcade
   - Generate 3D Contribution Calendar

## What works without extra secrets

- Snake animation
- Pac-Man contribution animation
- 3D contribution calendar
- GitHub stats cards, language card, streak card, activity graph
- Trophy display, visitor counter, typing headline, social links

The Arcade workflow generates Snake and Pac-Man into the same `output` branch
in one run. This is intentional: separate publishing workflows can overwrite
each other's generated files.

## Optional integrations requiring setup

### GitHub Metrics

Create a GitHub Personal Access Token (classic or fine-grained with the
minimum repository/user read permissions required by the selected metrics
plugins). Add it under:

**Repository → Settings → Secrets and variables → Actions → New repository secret**

Name: `METRICS_TOKEN`

Then run **GitHub Metrics**. Metrics is an additional generated dashboard
and can be embedded in README later if desired. The workflow currently
generates the default `github-metrics.svg` in the repository root.

### WakaTime

Install the WakaTime editor extension and create/configure a WakaTime account.
Add the WakaTime OAuth token as an Actions secret named:

`WAKATIME_API_KEY`

Then run **Update WakaTime Stats**. Keep these markers in README exactly:

`<!--START_SECTION:waka-->`
`<!--END_SECTION:waka-->`

### Spotify

Spotify "Now Playing" is not enabled in this package because it requires a
Spotify account/app authorization flow and a separate hosting/secret setup.
No Spotify account credentials are assumed or included.

## Notes

- GitHub Actions can take a few minutes on the first run.
- The Snake and Pac-Man images will be blank/unavailable until the Arcade
  workflow succeeds and creates the `output` branch.
- The 3D calendar image will be unavailable until its workflow succeeds and
  commits the `profile-3d-contrib/` folder.
- If a workflow does not appear under Actions, confirm the workflow files are
  committed under `.github/workflows/` on the default branch.
- This pack does not change your GitHub repository automatically. It contains
  files ready for you to upload.
