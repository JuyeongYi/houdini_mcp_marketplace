# Houdini MCP marketplace

A Claude Code plugin marketplace for [HoudiniMCP](https://github.com/JuyeongYi/HoudiniMCP): the MCP server
connection and subagents. The tools themselves (the MCP server and the Houdini packages) live in the
HoudiniMCP repository.

**The skills that teach the Houdini tools are not here.** The MCP server serves them itself through the
Skills extension (`io.modelcontextprotocol/skills`), so connecting to the server is enough: Claude Code
2.1.331 or later shows them. Their source is inside each pack in the HoudiniMCP repository. A client
without MCP skill support can read the URIs that the server's `get_entries` names as resources.

한국어: [README.md](README.md)

## Install

```text
/plugin marketplace add JuyeongYi/houdini_mcp_marketplace
/plugin install houdini-mcp@houdini-mcp
/plugin install houdini-mcp-dop@houdini-mcp
```

- Pack plugins depend on `houdini-mcp` and `houdini-mcp-base`, which are installed with them.
- The plugins contain no tools. Tools and skills appear only when the HoudiniMCP packages are loaded
  in the Houdini session; install them as the HoudiniMCP README describes.
- `houdini-mcp` declares the MCP server connection (`plugins/houdini-mcp/.mcp.json`,
  `http://127.0.0.1:<port>/mcp`). The port is a plugin option (default `22926`, the server's
  `HOUDINI_MCP_PORT`). If a project `.mcp.json` connects the same server, the tools appear twice under
  two prefixes; use one connection.

Update:

```text
/plugin marketplace update houdini-mcp
/plugin update houdini-mcp-dop@houdini-mcp
```

Installed copies update only when the `version` in `plugin.json` changes. **Bump the plugin's
`version` whenever you change its agents.**

Plugins that held only skills (sop, vex, mat, lop, hda, rig, chop, io, cop, top, groom) were removed from the
catalog. If you installed one, remove it, e.g. `/plugin uninstall houdini-mcp-sop@houdini-mcp`.

The `khouwledge` plugin was removed from the catalog too. Install it from its own marketplace,
[khouwledge-plugin](https://github.com/JuyeongYi/khouwledge-plugin):

```text
/plugin uninstall khouwledge@houdini-mcp
/plugin marketplace add JuyeongYi/khouwledge-plugin
/plugin install khouwledge@khouwledge
```

## Plugins

```
plugins/<plugin>/
  .claude-plugin/plugin.json     manifest (name houdini-mcp-<domain>)
  agents/<agent>.md              subagents (only where useful)
```

| Plugin | HoudiniMCP pack | Contents |
|---|---|---|
| `houdini-mcp` | `houdini_mcp` | MCP server connection |
| `houdini-mcp-base` | `houdini_mcp_base` | subagent `houdini-scene-auditor` |
| `houdini-mcp-render` | `houdini_mcp_render` | subagent `render-qc` |
| `houdini-mcp-dop` | `houdini_mcp_dop` | subagent `simulation-debugger` |
| `houdini-mcp-dop-rbd` | `houdini_mcp_dop_rbd` | subagent `rbd-diagnostician` |

## Staying in step with the tools

With two repositories, a tool rename in HoudiniMCP breaks nothing here on its own. `scripts/check_tools.py`
is the seam: it reads the tool and argument names from the HoudiniMCP source (through its
`scripts/gen_pack_readmes.py`, no Houdini needed) and checks that every backticked snake_case
identifier in the agents exists. Names that are deliberately not tools (node names used as
examples, node types) go in `scripts/tool_check_allowlist.txt`.

```text
python scripts/check_tools.py                    # reads ../HoudiniMCP
python scripts/check_tools.py --mcp-repo <path>
claude plugin validate . --strict                # the marketplace
claude plugin validate plugins/houdini-mcp-dop --strict
```

Run both after editing an agent and after changing tools in HoudiniMCP. The skills are checked there, by
`tests/core/test_skills.py`.

## Writing rules

- Plugin content is English.
- An agent states only facts measured in Houdini or stated by the tool itself. Tool lists and arguments
  live in each pack's generated `README.md` in HoudiniMCP; do not repeat them.
- Tools are named bare (`make_video`), without a prefix: the prefix depends on how the server is connected.
- Subagent frontmatter: `tools` opens only Read/Grep/Glob, `ToolSearch` (loads deferred MCP tools) and the Houdini server's tools, under both prefixes -
  the plugin connection (`mcp__plugin_houdini-mcp_houdini__*`) and a project `.mcp.json` server keyed `houdini`
  (`mcp__houdini__*`). A server under another key is invisible to the agents. `run_python` is blocked with
  `disallowedTools`; `model` and `effort` are set per job (sonnet for mechanical checks, opus for diagnosis).
