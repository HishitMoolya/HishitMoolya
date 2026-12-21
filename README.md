# Hishit Moolya

**Software engineer · Systems integration, data and applied AI**  
Mumbai, India · [Portfolio & meeting requests](https://hishit-fde-portfolio.vercel.app/) · [Try Conduit](https://conduit-hm.onrender.com/)

## About me

I’m a 2026 Computer Science and Engineering graduate from NMAM Institute of Technology. I’m looking for early-career opportunities in **forward deployed engineering** and software engineering, including roles abroad.

I like working directly with the people who will use a tool. My starting point is usually a question like *“Can you show me the last record you had to fix by hand?”* That example helps me decide what to automate, where a person should review the result and which failure to test first.

## Featured project

### [Conduit](https://github.com/HishitMoolya/Conduit) · Enterprise data integration

A warehouse export has eight rows. Three products need restocking, one has a missing count and four need no action. Treating a blank as zero would create a false alert.

I built Conduit to separate those cases before a transfer. It imports CSV and JSON over REST, uses the Model Context Protocol (MCP) for review and delivery, and returns a receipt that the operator can inspect. The same workflow handles unassigned contacts and overdue support tickets.

[Open the workbench](https://conduit-hm.onrender.com/) · [Follow the pilot](https://github.com/HishitMoolya/Conduit/blob/main/docs/pilot.md) · [Inspect the integration test](https://github.com/HishitMoolya/Conduit/blob/main/tests/transport.test.mjs)

## Selected work

| Project | What I built | Explore |
| --- | --- | --- |
| [Trialframe](https://github.com/HishitMoolya/trialframe) | A Rust evaluation tool for comparing AI releases. In the sample, passes rise from 44 to 54 out of 60, yet one missed identity check blocks the release. | [Review the decision](https://trialframe.onrender.com/) |
| [Traceboard MCP](https://github.com/HishitMoolya/traceboard-mcp) | A Python MCP server that traces imports from a changed module to affected tests and shows the source lines behind each suggestion. | [Plan a change](https://traceboard-mcp.onrender.com/) |
| [Foregrid](https://github.com/HishitMoolya/foregrid-sales-intelligence) | A forecasting pipeline that checks sales exports and compares models against a weekly baseline. On a 28-day synthetic holdout, weighted absolute percentage error fell from 5.91% to 5.22%. | [Read the notebook](https://github.com/HishitMoolya/foregrid-sales-intelligence/blob/main/notebooks/forecast_validation.ipynb) |

I also built [GraphGuard](https://github.com/HishitMoolya/GraphGuard) to compare fraud detection models over time, [Folio](https://github.com/HishitMoolya/folio-rag) to answer questions with document citations and [Relay](https://github.com/HishitMoolya/relay) to run local assistant workflows with approval steps.

## Tools I use

- **Applications and integrations** · Python, TypeScript, Rust, Node.js, FastAPI, React, REST, MCP
- **Data and machine learning** · SQL, PostgreSQL, Supabase, pandas, scikit-learn
- **Testing and deployment** · Docker, GitHub Actions, Playwright, pytest
