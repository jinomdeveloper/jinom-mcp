# jinom-mcp

Marketplace plugin Claude Code untuk MCP internal Jinom.

## Install

```bash
claude plugin marketplace add jinomdeveloper/jinom-mcp
```

Lalu install plugin yang dibutuhkan:

```
/plugin install jinom-panel@jinom-mcp
/plugin install corntext@jinom-mcp
/plugin install cornchat@jinom-mcp
/plugin install jinom-finance@jinom-mcp
/plugin install monday@jinom-mcp
/plugin install drawio@jinom-mcp
/plugin install sidiagram@jinom-mcp
```

## Credential

Token tidak disimpan di repo. Isi env var di `~/.zshrc`:

```bash
export CORNTEXT_API_KEY="ctx_..."
export CORNCHAT_API_KEY="..."   # menu AI Bridger → pintu CornChat
export SIDIAGRAM_API_KEY="sdg_..."
```

`jinom-panel`, `drawio`, dan `monday` tidak butuh token (monday pakai OAuth browser).

`jinom-finance` menunjuk ke `https://finance.jinom.net/mcp/finance` — per 2026-12-11 endpoint ini balas 500 untuk semua request.
