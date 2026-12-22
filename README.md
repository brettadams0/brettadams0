# Brett Adams

I build backend services and data pipelines. I’m a Computer Science student in the Software Engineering program at the University of Windsor, graduating in 2027, and a Data Analyst Intern, Global Data Operations, at Geotab. I’m based in Vineland, Ontario.

## Projects

- **[Border Waits](https://brettadams.ca/border-waits/)** is a Python, dbt and DuckDB pipeline over the wait estimates CBSA and CBP publish for Canada–US land crossings. Every run is checked against a row contract, including at least 25 distinct crossings per source, and a failed check writes no snapshot. dbt tests gate publishing, and a failed build keeps the captured readings and the last good export. [Source](https://github.com/brettadams0/border-waits-pipeline)
- **[mcp-surface](https://github.com/brettadams0/mcp-surface)** is a CLI and GitHub Action that connects to an MCP server the way a client does and fails CI when the tools it advertises change. A Zod 3 to 4 upgrade across five servers changed 66 of 69 tool schemas while all 112 unit tests passed. [Playground](https://brettadams.ca/mcp-surface/)
- **[TechNest](https://github.com/brettadams0/TechNest)** is an electronics store in framework-free PHP. Checkout is one transaction, and it takes stock with a conditional update (`WHERE id = ? AND stock >= ?`), so two customers can’t both buy the last unit.
- **[neuronet-arena](https://github.com/brettadams0/neuronet-arena)** evolves agents steered by hand-written neural networks in Python, and a JavaScript demo reproduces the Python engine bit for bit. Across eight runs of 150 generations each, evolved agents eat 13.7× as much as a population with selection turned off, measured over the final ten generations. [Live simulation](https://brettadams.ca/neuronet-arena/)

[Portfolio](https://brettadams.ca/) · [Résumé](https://brettadams.ca/assets/resume/Resume_BrettAdams.pdf) · [LinkedIn](https://www.linkedin.com/in/bretta/)
