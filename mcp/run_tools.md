---
layout: default
title: Use MCP
nav_order: 2
parent: MCP - Query data interactively with an AI agent
---

{:.no_toc}
# Use MCP

This page describes how to run a local agent and connect to a Data Commons MCP server to query datacommons.org, using the centrally hosted server at `https://api.datacommons.org/mcp/*`. 

For procedures for Custom Data Commons instances, please see instead [Use MCP tools](/custom_dc/mcp.html).

* TOC
{:toc}

We provide specific instructions for [Google Antigravity](#antigravity) (CLI or IDE). For other clients/agents, see the relevant documentation; you should be able to easily adapt the configurations detailed here.

## Prerequisites

This is required for all clients accessing Google Data Commons:

- A (free) Data Commons API key. To obtain an API key, go to <https://apikeys.datacommons.org>{: target="_blank"} and request a key for the `api.datacommons.org` domain.

## Server endpoints {#endpoints}

The MCP server provides endpoints for different versions. For most casual, interactive use, the default `/mcp`, which always points to the latest version, is recommended. For programmatic use, you should use a specific version, as new versions may introduce breaking changes.

| Endpoint | Description |
|----------|-------------|
| /mcp/latest   | The latest version of the server (equivalent to the latest version number). See details about tools and resources on the [main page](index.md). Recommended for interactive use. |
| /mcp/v2  | Provides 4 tools, including a new `resolve_entities` (details in [Tools](index.md#tools)) tool. Removes 3 "child/parent" tools and all skills. Recommended if your application depends on the tools available in this version. |
| /mcp/v1  | Provides 6 tools (3 "child/parent" tools) and 3 skills. Recommended if your application depends on the 3 child tools and skills. |

{: #antigravity}
## Use Google Antigravity

1. Download and install Google Antigravity from <https://antigravity.google/download>.
2. To configure Antigravity to connect to the Data Commons server, use the IDE or a text editor to open `~/.gemini/config/mcp_config.json` and add the following:
   <pre>
   {
      "mcpServers": {
         "datacommons-mcp": {
            "serverUrl": "https://api.datacommons.org/<var>ENDPOINT</var>",
            "headers": {
               "X-API-Key": "<var>YOUR_DATA_COMMONS_API_KEY</var>"
            }
         }
      }
   }
   </pre>
   Available endpoints are listed in [Server endpoints](#endpoints) above.
3. Run the IDE or CLI as usual.
4. Start sending [natural-language queries](#sample-queries).

To see the Data Commons tools, use `/mcp tools`. To see the Data Commons resources, use `/mcp resources`.

## Sample queries

The Data Commons MCP tools excel at natural-language queries that involve:
- Comparisons between two or more entities, such as countries or metrics
- Exploring data available for a given topic

Here are some examples of such queries:

- "What health data do you have for Africa?"
- "What data do you have on water quality in Zimbabwe?"
- "Compare the life expectancy, economic inequality, and GDP growth for BRICS nations."
- "Generate a concise report on income vs diabetes in US counties."
