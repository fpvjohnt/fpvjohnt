# John Tapia

**AI operations · Analytics engineering · Data quality**

I build tools that help teams check the numbers behind a decision and trace how an AI system reached a result.

## Featured project · Relay AI Operations Command Center

**[Launch the live demo](https://fpvjohnt.github.io/relay-ai-command-center/)** · [Source code](https://github.com/fpvjohnt/relay-ai-command-center) · [Tests](https://github.com/fpvjohnt/relay-ai-command-center/tree/main/tests)

Try five workflows in your browser without an account or API key. For a quick test, choose **Run workflow → Invoice processing**, remove the total and run it. Then retry with the complete sample and approve the result. Run history shows the original failure and the corrected submission.

[![Relay dashboard with workflow volume, review queue and recent runs](https://raw.githubusercontent.com/fpvjohnt/relay-ai-command-center/main/preview1440.png)](https://fpvjohnt.github.io/relay-ai-command-center/)

## Atlas retail analytics

**Where should a retail operations team investigate first?** I built a dashboard using one million fictional transactions. Annual sales grew 11.7%, yet four of five regions missed the service target. I’d start with the West, where 94.13% of issues were resolved on time against a 95% goal.

The dashboard keeps receipts and support tickets separate so a single sale never gets counted twice because of multiple tickets. The project includes 17 Python tests and six browser tests.

## Atlas data pipeline

**What happens when a load stops at 40%?** I built a recovery exercise with 10,000 synthetic records. The worker saves its progress, resumes at record 4,001 and checks every recovered record against the source before publishing. A reporting team can see the gap while recovery is underway.

Built with Python, PostgreSQL, Airflow and dbt. The recovery examples and automated checks run against local test data.

## More projects

**[Watch a 40-second data quality demo](https://github.com/fpvjohnt/pumpkin-number-checker/releases/download/v0.1/pumpkin-labs-demo.mp4)** · [View the example queries](https://github.com/fpvjohnt/pumpkin-number-checker/tree/main/examples/sql)

| Project | What it does | Where to look |
| --- | --- | --- |
| [Metric verification](https://github.com/fpvjohnt/pumpkin-number-checker) | Checks a dashboard or AI claim against raw BigQuery data. A second calculation helps distinguish a bad claim from a problem in the query. | [Python tests](https://github.com/fpvjohnt/pumpkin-number-checker/tree/main/tests) |
| [MCP orchestrator](https://github.com/fpvjohnt/MessiOrchestrator) | Routes a request to specialized tools, combines their results and checks service health. | [TypeScript router](https://github.com/fpvjohnt/MessiOrchestrator/blob/main/src/router.ts) · [Regression suite](https://github.com/fpvjohnt/MessiOrchestrator/blob/main/regression.mjs) |
| [Housing market dashboard](https://github.com/fpvjohnt/Real-Estate-Market) | Combines local housing data and mortgage rates to compare trends across five Southern California ZIP codes. | [Python pipeline](https://github.com/fpvjohnt/Real-Estate-Market/blob/main/scripts/run_re.py) |
| [SQL Server tools](https://github.com/fpvjohnt/SQLMCP) | Exposes schema inspection, query execution and database monitoring through the Model Context Protocol (MCP). | [Tool reference](https://github.com/fpvjohnt/SQLMCP/blob/main/TOOLS_REFERENCE.md) |

## A closer look at data quality

A dashboard can display a plausible number even when a field is aggregated incorrectly. In the [Austin bikeshare example](https://github.com/fpvjohnt/pumpkin-number-checker/tree/main/examples), I compare a reported total against source records and recompute it independently. The demo includes a deliberately incorrect claim so reviewers can see how a mismatch is reported.
