# Hishit Moolya

**Software engineer focused on data systems and forward deployment** · Mumbai, India

[Portfolio and meeting requests](https://hishit-fde-portfolio.vercel.app/) · [GitHub projects](https://github.com/HishitMoolya?tab=repositories)

If a supplier delivers half an order, how much of the budget is still committed? Running my own construction business taught me to start with questions like this and ask the people doing the work to show me how they handle them.

I’m a computer science graduate interested in early-career roles in software engineering, scientific computing and forward deployed engineering. I like working with users, building the tools they need and testing what happens when the data is incomplete.

## Selected projects

### [Conduit](https://github.com/HishitMoolya/Conduit) · Enterprise integration

Which records need a person’s attention? I built Conduit to map unfamiliar CSV and JSON columns, flag exceptions and send reviewed records through MCP. The demo shows how a team can route low-stock items while holding missing counts for correction. The tests cover duplicate transfers, stalled deliveries and PostgreSQL workspace isolation.

[Try the live workbench](https://conduit-hm.onrender.com/) · [Follow the walkthrough](https://github.com/HishitMoolya/Conduit/blob/main/docs/pilot.md) · [See the integration tests](https://github.com/HishitMoolya/Conduit/actions)

### [Foregrid](https://github.com/HishitMoolya/foregrid-sales-intelligence) · Forecasting and data quality

Can a trained model beat repeating the last week of sales? I used Python and SQL to check the input data, compare models over time and test a four-week forecast on unseen dates. The notebook includes synthetic data, the baseline and a breakdown by store.

[Read the Jupyter analysis](https://github.com/HishitMoolya/foregrid-sales-intelligence/blob/main/notebooks/forecast_validation.ipynb) · [Inspect the PostgreSQL schema](https://github.com/HishitMoolya/foregrid-sales-intelligence/tree/main/migrations/versions) · [Run history](https://github.com/HishitMoolya/foregrid-sales-intelligence/actions)

### [SiteLedger](https://github.com/HishitMoolya/siteledger) · Construction operations

Owners, engineers and accounts staff track an order from approval to delivery and payment. A partial delivery moves only the received quantity into site costs. The integration tests follow an event from PostgreSQL through a Rust component and Kafka on a temporary Kubernetes cluster.

[Try the demo](https://siteledger-hm.onrender.com/) · [See the three logins](https://github.com/HishitMoolya/siteledger#demo-logins) · [Inspect the cluster test](https://github.com/HishitMoolya/siteledger/blob/main/tests/cluster.sh)

### [Traceboard MCP](https://github.com/HishitMoolya/traceboard-mcp) · Software quality

Which tests might a code change affect? This Python tool traces imports between files and links each suggested test to the source lines behind the recommendation.

[Explore a change](https://traceboard-mcp.onrender.com/) · [Read the architecture](https://github.com/HishitMoolya/traceboard-mcp/blob/main/docs/architecture.md)

## Other experiments

- [GraphGuard](https://github.com/HishitMoolya/GraphGuard) compares graph and tabular fraud detection models while keeping future transactions out of past predictions.
- [Trialframe](https://github.com/HishitMoolya/trialframe) compares two AI runs on the same prompts and highlights failures that an average score can hide.
- [Folio](https://github.com/HishitMoolya/folio-rag) answers questions about uploaded documents and links each answer to supporting passages.
- [Relay](https://github.com/HishitMoolya/relay) connects local assistant workflows to external services and asks for approval before changes.

## Tools I use

| Area | Tools |
| --- | --- |
| Data analysis | Python, SQL, Jupyter, pandas, NumPy, scikit-learn |
| Applications | TypeScript, JavaScript, Rust, FastAPI, React, PostgreSQL |
| Testing and deployment | Git, GitHub Actions, Playwright, Docker, Kafka, Kubernetes, Terraform |
