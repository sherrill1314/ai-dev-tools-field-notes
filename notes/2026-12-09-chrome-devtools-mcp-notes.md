## What It Solves

Coding assistants and AI agents often lack direct visibility into the runtime behavior of web applications. `chrome-devtools-mcp` bridges this gap by exposing Chrome DevTools capabilities to agents (such as Claude, Cursor, Copilot, or Antigravity) through the Model Context Protocol (MCP) as well as a standalone CLI.

Key capabilities provided directly through the server include:

- **Performance Insights**: Records traces and extracts actionable performance insights using the underlying Chrome DevTools frontend.
- **Browser Debugging**: Inspects network requests, captures screenshots, and checks console messages with source-mapped stack traces.
- **Reliable Automation**: Executes browser interactions powered by Puppeteer with built-in waiting mechanisms for action results.

## Quick Setup

### Prerequisites
- Node.js LTS version
- Google Chrome (current stable version or newer, or Chrome for Testing)
- npm

### MCP Configuration

Add the server to your agent's MCP configuration:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

To test the connection, execute a prompt like:

```
Check the performance of https://developers.chrome.com
```

## Practical Caveats & Limitations

- **Browser Support**: Only Google Chrome and Chrome for Testing are officially supported. Other Chromium-based browsers are not guaranteed to work as expected.
- **Sensitive Data Exposure**: The MCP client receives access to inspect, debug, and modify any data in the connected browser instance. Avoid using sessions containing confidential or personal credentials.
- **CrUX Network Calls**: Performance tools may transmit trace URLs to Google's CrUX API to pair lab data with field metrics. Pass `--no-performance-crux` to disable this behavior.
- **Usage Telemetry**: Tool invocation success rates, latency, and environment metrics are collected by default. Disable telemetry via the `--no-usage-statistics` argument or by setting the `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` or `CI` environment variables.
- **Registry Checks**: Update notifications check the npm registry on run. Disable checks via `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS=true`.

## Related Open-Source Tools

- [sherrill1314/sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel): Open-source invoice extraction into structured spreadsheet formats.
- [SheetSnap Cloud Run Web Service](https://sheetsnap-650127435643.us-central1.run.app): Live hosted deployment for automated invoice parsing.
- [Free AI Invoice Starter Template](https://yangster321.gumroad.com/l/free-ai-invoice-starter): Ready-to-use template for quick financial data extraction.
