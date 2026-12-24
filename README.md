# Wilson Lees

I build AI tools for people who work with financial data. My background is computer science and
municipal bonds, and I'm based in New York.

### [MuniQuant](https://github.com/wlees2/muniquant)

A live monitor that tracks prices and net asset values for 15 municipal
closed-end funds and flags the ones trading out of line. A daily pipeline collects market data and
SEC filings. Try it at [app.muni-quant.com](https://app.muni-quant.com): choose **View Demo**, no
account needed.

`FastAPI` `React` `PostgreSQL` `GitHub Actions`

### [MuniQuant analyst](https://github.com/wlees2/muniquant-analyst)

The AI layer of MuniQuant as a small standalone project, with a chat API and an MCP server running on one set
of tools. It comes with an eval suite that checks every figure in an answer against the data the
model was given.

`Python` `Claude API` `MCP` `FastAPI`
