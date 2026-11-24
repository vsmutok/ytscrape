# ytscrape-mcp

<!-- mcp-name: io.github.vsmutok/ytscrape -->

Launcher distribution for the **[ytscrape](https://pypi.org/project/ytscrape/) MCP server** — a read-only
[Model Context Protocol](https://modelcontextprotocol.io) server for YouTube: search videos, read comments
and fetch transcripts. No API key, no quota.

The server itself lives in the [`ytscrape`](https://pypi.org/project/ytscrape/) package (extra `mcp`).
This package contains no code: it exists so the PyPI project name matches the executable that MCP clients
resolve from the [official MCP Registry](https://registry.modelcontextprotocol.io/) entry
[`io.github.vsmutok/ytscrape`](https://github.com/vsmutok/ytscrape), making the one-liner below work with any
`uv`-based client.

```bash
uvx ytscrape-mcp
```

Installing `ytscrape-mcp` pulls in `ytscrape[mcp]` and runs `ytscrape.mcp_server:main`
(stdio transport by default).

## Use with Claude Code

```bash
claude mcp add ytscrape -- uvx ytscrape-mcp
```

## Use with any MCP client

```json
{
  "mcpServers": {
    "ytscrape": {
      "command": "uvx",
      "args": ["ytscrape-mcp"]
    }
  }
}
```

Proxy setups: append `"--proxy", "http://user:pass@proxy.example.com:8080"` to `args`, or set
`HTTPS_PROXY` in `env`.

## Links

- Docs: <https://vsmutok.github.io/ytscrape/guides/mcp/>
- Source: <https://github.com/vsmutok/ytscrape>
- Issues: <https://github.com/vsmutok/ytscrape/issues>
