# Hishit Moolya

**Software engineering · Data systems · Applied AI**  
Mumbai, India · B.Tech in Computer Science and Engineering, 2026 · [Portfolio](https://hishit-fde-portfolio.vercel.app/)

I’m looking for an early-career role in **forward deployed engineering**. I like sitting down with the people who run a process, tracing where their data goes and building tools they can check for themselves.

One example is [Conduit](https://github.com/HishitMoolya/Conduit). A blank stock count and a zero can look identical after an import. One needs a recount. The other may need a purchase order. I built a review step that keeps those decisions separate and shows exactly which records reached the destination.

[Try the inventory demo](https://conduit-hm.onrender.com/) · [Walk through a pilot](https://github.com/HishitMoolya/Conduit/blob/main/docs/pilot.md) · [Inspect the tests](https://github.com/HishitMoolya/Conduit/tree/main/tests)

## Selected projects

| Project | Engineering question | What to inspect |
| --- | --- | --- |
| [Trialframe](https://github.com/HishitMoolya/trialframe) · Rust | Should an AI release ship if more tests pass but one identity check fails? | [Review the blocked release](https://trialframe.onrender.com/) to see why improving from 44 to 54 passes out of 60 still left a critical failure. |
| [Traceboard MCP](https://github.com/HishitMoolya/traceboard-mcp) · Python | Which tests might a change to a shared module affect? | In the [playground](https://traceboard-mcp.onrender.com/), choose **Plan a change** and follow the imports to the source lines. |
| [Foregrid](https://github.com/HishitMoolya/foregrid-sales-intelligence) · Python and SQL | Does a trained forecast beat repeating last week’s sales? | In a [28-day test on synthetic data](https://github.com/HishitMoolya/foregrid-sales-intelligence/blob/main/notebooks/forecast_validation.ipynb), weighted absolute percentage error fell from 5.91% to 5.22%. |

## More work

- [GraphGuard](https://github.com/HishitMoolya/GraphGuard) compares graph models with simpler fraud classifiers while keeping future transactions out of past predictions.
- [Folio](https://github.com/HishitMoolya/folio-rag) lets readers trace a document answer back to the passages that support it.
- [Relay](https://github.com/HishitMoolya/relay) runs assistant workflows locally and asks for approval before making changes.

I work across **Python, TypeScript, Rust and PostgreSQL**. I use Docker, GitHub Actions and Playwright to make the projects easier to run and verify.
