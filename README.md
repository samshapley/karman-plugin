# Karman plugin

Ask [Karman](https://karman.si) which small Solar System bodies move in ways gravity does not explain, why, and how sure it is.

Karman is an anomaly tracker for everything above the Kármán line. This repository holds only the Claude Code plugin and the agent skill. Both talk to the read-only MCP server at `https://karman.si/mcp`; no account or key is needed.

## Claude Code

```
/plugin marketplace add samshapley/karman-plugin
/plugin install karman@karman-si
```

## Any other MCP client

Add `https://karman.si/mcp` as an HTTP MCP server.

## ClawHub

```
clawhub install karman
```

## Care with words

Karman reports nothing to anyone and is not an official warning service. A label is the most likely cause on the evidence, not an identification. "Unexplained" objects are only ever a count.

## Skills

| Skill | Use it for |
|---|---|
| `karman` | which tool answers which question, and how to word the answers |
| `explain-object` | one body's status, cause, evidence and credits |
| `check-interstellar` | whether an object is unbound from the Sun, and how sure that is |

## Tool names (0.3.0)

The MCP tools now have one naming style: `list_bodies` (new: bodies by status), `search_bodies`, `get_body`,
`explain_body`, `get_residuals`, `list_alerts`, `get_watch_status`, `subscribe_alerts`. The old names still answer for
one release and say what they are now called.

