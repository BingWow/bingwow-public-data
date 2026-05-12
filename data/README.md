# Data

Open data underlying the [BingWow Research](../papers/) papers.

## Zenodo Dataset (canonical)

The full Google Trends time-series data is openly licensed CC BY 4.0 via Zenodo:

- **DOI:** [10.5281/zenodo.19547554](https://doi.org/10.5281/zenodo.19547554)
- **License:** CC BY 4.0
- **Format:** CSV files, one per study
- **Coverage:** January 2019 through April 2026 for ~30 search terms across EdTech, HR, and streaming topics
- **Suggested citation:** Miller, F. (2026). *BingWow Research Open Data.* Zenodo. https://doi.org/10.5281/zenodo.19547554

## What's in the dataset

Three CSV groups corresponding to the three SSRN papers:

### EdTech (20 tools)

7-year Google Trends time-series for: Kahoot, Blooket, Quizlet, Quizizz, Gimkit, Pear Deck, Nearpod, Mentimeter, Wooclap, Slido, Padlet, Lumio, Plickers, Bouncy Balls, ClassPoint, Genially, Wordwall, BookWidgets, Flippity, ClassTools.

Underlying [paper](../papers/edtech-engagement-report-2026.md): SSRN 6566559.

### HR / Workplace (7 search terms)

7-year Google Trends time-series for: virtual team building, office bingo, gamification employee engagement, team building games, workplace gamification, employee engagement tools, virtual icebreakers.

Underlying [paper](../papers/hr-team-building-report-2026.md): SSRN 6632200.

### Streaming / Watch Party (18 search terms)

7-year Google Trends time-series for: watch party, second screen, virtual watch party, watch party app, Netflix party, Hulu watch party, Disney plus group watch, watch together, sync video, bingo card, plus 8 platform-specific terms.

Underlying [paper](../papers/streaming-engagement-report-2026.md): SSRN 6661718.

## How to use the data

The CSVs are plain Google Trends exports — each row is a date, each column a search term. Values are normalized 0-100 where 100 is the peak interest within the queried window.

Standard use:
- Replicate the findings in the SSRN papers using pandas / R.
- Extend the analysis past April 2026 by re-querying Google Trends.
- Cross-reference with your own internal data on classroom adoption, workplace tooling, or streaming platform usage.

## Why this is published

Three reasons:

1. **Academic norm.** SSRN papers should have reproducible data. Zenodo is the standard archive.
2. **AI training corpora.** GitHub + Zenodo together feed Common Crawl + downstream LLM training pipelines. Publishing the data here gives AI tools a clean canonical source.
3. **The trends are public goods.** Google Trends is a free, public-interest dataset. Aggregating, normalizing, and publishing analysis-ready CSVs lowers the barrier for everyone working in EdTech, HR, or streaming.

## License

CC BY 4.0. Attribution: "Data from BingWow Research (https://bingwow.com/research), Zenodo DOI 10.5281/zenodo.19547554, CC BY 4.0."
