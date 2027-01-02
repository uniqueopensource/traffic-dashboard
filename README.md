<div align="center">

<h1>Traffic Dashboard</h1>

**Keep your GitHub traffic history, and show it in your README.**

A GitHub Action that archives daily views, visitors and clones.

[Website](https://uniqueoss.com) · [Releases](https://github.com/uniqueopensource/traffic-dashboard/releases) · [Issues](https://github.com/uniqueopensource/traffic-dashboard/issues)

[![Tests](https://github.com/uniqueopensource/traffic-dashboard/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/uniqueopensource/traffic-dashboard/actions/workflows/test.yml)
[![GitHub stars](https://img.shields.io/github/stars/uniqueopensource/traffic-dashboard?logo=github&label=stars&color=F5B301)](https://github.com/uniqueopensource/traffic-dashboard/stargazers)
[![License](https://img.shields.io/badge/license-MIT-2EA44F)](LICENSE)

</div>

Run one of these in your repository. It saves the workflow, ready for you to edit.

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Force .github/workflows | Out-Null; irm https://raw.githubusercontent.com/uniqueopensource/traffic-dashboard/main/assets/refresh.yml -OutFile .github/workflows/traffic-dashboard.yml
```

**macOS and Linux (Terminal)**

```sh
curl -fsSL --create-dirs -o .github/workflows/traffic-dashboard.yml https://raw.githubusercontent.com/uniqueopensource/traffic-dashboard/main/assets/refresh.yml
```

A GitHub Action that archives daily repository traffic and generates a dashboard you can embed in a README.

![Sample dashboard with daily charts for page views, visitors, clones, and cloners plus top referrers and popular pages](assets/dashboard.svg)

The preview uses sample data. The action saves daily counts to JSON so you can keep them beyond GitHub’s 14-day window. The SVG displays the latest 14 days with separate charts and GitHub’s deduplicated window totals.

## Install

1. Create a fine-grained personal access token scoped to your repository with **Administration: Read-only**. Save it as the Actions secret `TRAFFIC_TOKEN`. See [GitHub’s traffic API permissions](https://docs.github.com/en/rest/metrics/traffic).
2. Copy [the workflow](assets/refresh.yml) to `.github/workflows/traffic-dashboard.yml` on your default branch. The example commits updates to that branch. If your branch rules require pull requests, adapt the publishing step to your rules.
3. Open **Actions → Refresh traffic dashboard → Run workflow**. After the first successful run, add this line to your README.

   ```markdown
   ![Repository traffic dashboard](traffic/dashboard.svg)
   ```

The schedule runs at minute 17 each hour. GitHub updates views and full clones hourly and referrers and popular pages daily. Actions scheduling and README caching can delay what readers see. See [GitHub’s traffic documentation](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/viewing-traffic-to-a-repository).

## Data visibility

The sample workflow commits traffic counts, referrer names, and popular paths. In a public repository, those outputs and their commit history are public. Keep the output in a restricted repository if your traffic should remain private. The token stays in the Actions secret and is used only to call GitHub’s API.

## Development

Run `python3 -m unittest -v` and regenerate the sample with `python3 traffic.py --demo --output assets`. Python 3’s standard library handles collection and rendering.

The [github-traffic-archive](https://github.com/HafidIdrissi/github-traffic-archive) project inspired the archival use case. Traffic Dashboard uses its own collector and SVG renderer.

## License

[MIT](LICENSE).

<!-- CONTRIBUTORS:START -->
<h2>Contributors <a href="https://github.com/uniqueopensource/traffic-dashboard/graphs/contributors"><img src="https://raw.githubusercontent.com/uniqueopensource/traffic-dashboard/main/.github/contributors/count.svg" alt="2" height="20" align="top"/></a></h2>
<p>
  <a href="https://github.com/KPhanindraReddy" title="KPhanindraReddy"><img src="https://raw.githubusercontent.com/uniqueopensource/traffic-dashboard/main/.github/contributors/kphanindrareddy.svg" width="40" height="40" alt="KPhanindraReddy"/></a>
  <a href="https://github.com/claude" title="claude"><img src="https://raw.githubusercontent.com/uniqueopensource/traffic-dashboard/main/.github/contributors/claude.svg" width="40" height="40" alt="claude"/></a>
</p>
<!-- CONTRIBUTORS:END -->
