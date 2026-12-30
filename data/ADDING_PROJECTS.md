# Adding a project to the portfolio

Projects live in **`data/projects.json`**, not in `index.html`. To add or change a project, edit that one file on GitHub and commit. GitHub Pages republishes the site in about a minute.

## Steps (on github.com, no tools needed)

1. Open `data/projects.json` in this repo and click the pencil icon.
2. Copy the template below and paste it inside the `"projects": [ ... ]` list.
   - Featured projects show first, in the order they appear in the file.
   - Put a comma between entries, and none after the last one.
3. Click **Commit changes**, then refresh the site with Ctrl+F5.

## Template

```json
{
  "id": "short-unique-name",
  "featured": false,
  "title": "Project name: what it does",
  "area": "Analytics engineering",
  "categories": ["ae"],
  "description": "Two sentences: what you built and why it matters.",
  "results": [
    { "value": "42", "label": "dbt checks passing" },
    { "value": "$966", "label": "possible monthly saving" }
  ],
  "skills": [
    { "name": "dbt", "detail": "10 models, 42 checks" },
    { "name": "Python", "detail": "Anomaly detection" }
  ],
  "tools": ["dbt", "SQL", "Python"],
  "also": "Also: DuckDB, Streamlit",
  "code_url": "https://github.com/RohitK160497/repo-name",
  "live_url": "https://link-to-live-dashboard",
  "picture": "images/project-screenshot.png",
  "picture_caption": "Real dashboard screenshot"
}
```

## What each field does

| Field | Required | Notes |
|---|---|---|
| `id` | yes | Short, unique, no spaces. |
| `featured` | yes | `true` puts it in the top cards. Keep about 4 featured. |
| `title`, `description` | yes | Shown on the card. |
| `area` | yes | Small label under the title. |
| `categories` | yes | Filter buttons: `ae` Analytics engineering, `saas` SaaS and revenue, `fc` Forecasting and ML, `fin` Finance, `bi` BI and NLP, `dm` Data modeling, `sim` Simulations, `finops` FinOps. A new word creates a new filter button. |
| `results` | no | Up to 3 headline numbers. Only use numbers you can defend in an interview. |
| `skills` | yes | Shown as tags. |
| `tools` | no | Powers search and the Skills section counts. Defaults to the skill names. |
| `code_url` | yes | GitHub repo link. |
| `live_url` | no | Adds a "Live dashboard" link. |
| `picture` | no | Either a screenshot path (upload the image to the `images` folder first) or one of the built-in drawings: `mrr`, `anomaly`, `funnel`, `shelf`, `clv`, `variance`, `bubbles`, `forecast`, `models`, `erd`, `paygap`, `rank`, `bullwhip`, `candles`, `corr`. |
| `picture_caption` | no | Say "Illustration" for drawings and "Real screenshot" for real images. |
| `colors` | no | Two hex colours `["#accent", "#dark"]`. Picked automatically if left out. |

## If the projects don't appear

The page shows "Projects could not load" when the JSON has a typo, usually a missing or extra comma. Paste the file into [jsonlint.com](https://jsonlint.com) to find the line.
