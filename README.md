name: Update GitHub stats
on:
  schedule:
    - cron: "17 */3 * * *"
  workflow_dispatch:
permissions:
  contents: write
jobs:
  stats:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build stats card
        env:
          TOKEN: ${{ github.token }}
          LOGIN: ${{ github.repository_owner }}
        run: |
          python3 - <<'PY'
          import json, os, urllib.request
          q = """query($login:String!){ user(login:$login){
            contributionsCollection{ contributionCalendar{ totalContributions } }
            repositories(privacy:PUBLIC, ownerAffiliations:OWNER){ totalCount } } }"""
          body = json.dumps({"query": q, "variables": {"login": os.environ["LOGIN"]}}).encode()
          req = urllib.request.Request("https://api.github.com/graphql", body,
                {"Authorization": "bearer " + os.environ["TOKEN"]})
          u = json.load(urllib.request.urlopen(req))["data"]["user"]
          total = u["contributionsCollection"]["contributionCalendar"]["totalContributions"]
          repos = u["repositories"]["totalCount"]
          svg = f'''<svg xmlns="http://www.w3.org/2000/svg" width="600" height="140" font-family="monospace" text-anchor="middle">
          <rect width="600" height="140" rx="12" fill="#0D1117"/>
          <g font-size="36" fill="#00FF66"><text x="150" y="70">{total}</text><text x="450" y="70">{repos}</text></g>
          <g font-size="14" fill="#ffffff"><text x="150" y="105">contributions in the last year</text><text x="450" y="105">public repositories</text></g>
          </svg>'''
          open("stats.svg", "w").write(svg)
          PY
      - name: Save if changed
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add stats.svg
          git diff --cached --quiet || (git commit -m "Update stats" && git push)
