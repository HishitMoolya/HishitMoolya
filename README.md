# Hishit Moolya

**Software engineer · Systems integration, data and applied AI**  
Mumbai, India · [Portfolio & meeting requests](https://hishit-fde-portfolio.vercel.app/) · [Try Conduit](https://conduit-hm.onrender.com/)

## About me

I’m a 2026 Computer Science and Engineering graduate from NMAM Institute of Technology. I’m looking for early-career opportunities in **forward deployed engineering** and software engineering, including roles abroad.

When I’m building a tool, I like to ask the people who’ll use it, *“Can you show me the last thing you had to fix by hand?”* Two of my projects reflect that approach.

- I built [**SiteLedger**](https://github.com/HishitMoolya/siteledger) to help owners, site engineers and accountants track purchases from approval to payment. When only part of an order arrives, the team can see what’s in stock and what the supplier still owes.
- I built [**Relay**](https://github.com/HishitMoolya/relay), my own AI assistant, to run on my computer using local models through Ollama. It can read my meeting notes, pick out commitments and propose tasks for me to approve before it saves them.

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

[GraphGuard](https://github.com/HishitMoolya/GraphGuard) compares fraud detection models over time, and [Folio](https://github.com/HishitMoolya/folio-rag) answers questions with citations to the source documents.

## Tools I use

- **Applications and integrations** · Python, TypeScript, Rust, Node.js, FastAPI, React, REST, MCP
- **Data and machine learning** · SQL, PostgreSQL, Supabase, pandas, scikit-learn
- **Testing and deployment** · Docker, GitHub Actions, Playwright, pytest
