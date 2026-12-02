# Free Claude Code Server

Local proxy connecting coding agents (Claude Code, Codex, Aider, OpenCode, etc.) to OpenAI-compatible AI providers.

## Features

- **Multi-provider support**: NVIDIA NIM, Groq, OpenRouter, Anthropic, Google Gemini, Ollama, LLaMA.cpp, and 30+ more
- **Model fallback chains**: Automatic failover between providers
- **Admin UI**: Web-based configuration at `/admin`
- **LLaMA.cpp lifecycle**: On-demand startup/shutdown via SSH to Windows host
- **Code session integrations**: Codex, Claude Desktop, VS Code, JetBrains, and more
- **Voice transcription**: Local Whisper or NVIDIA NIM

## Screenshots

![Admin Dashboard](https://raw.githubusercontent.com/Alishahryar1/free-claude-code/main/docs/admin-dashboard.png)

## Configuration

### Required Setup

1. **SSH Key for LLaMA.cpp**: Mount your SSH private key to `/home/vinny/.ssh/id_rsa` (read-only)
2. **API Keys**: Configure via Admin UI at `/admin` → Providers
3. **Windows Host**: Set `WINDOWS_HOST` and `WINDOWS_USER` for LLaMA.cpp lifecycle

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ADMIN_REMOTE_ACCESS` | Allow admin UI from non-localhost | `true` |
| `ANTHROPIC_AUTH_TOKEN` | Admin UI bearer token | `freecc` |
| `WINDOWS_HOST` | Windows host for LLaMA.cpp | `10.1.1.108` |
| `WINDOWS_USER` | Windows SSH user | `vinnyg` |
| `SSH_KEY` | Path to SSH private key | `/home/vinny/.ssh/id_rsa` |

### Persistence

| Path | Purpose | Recommended Size |
|------|---------|------------------|
| `/home/vinny/.fcc` | Managed config, API keys | 2Gi |
| `/home/vinny/.claude` | Credentials, sessions | 1Gi |
| `/home/vinny/.ssh` | SSH keys (read-only) | 100Mi |

## Installation

### Via TrueNAS App Catalog

1. Add this repository as a custom catalog in TrueNAS: `Apps → Manage Catalogs → Add Catalog`
2. Repository URL: `https://github.com/yourusername/fcc-truenas-app`
3. Install `fcc-server` from the catalog

### Via Helm (Manual)

```bash
helm repo add fcc-server https://yourusername.github.io/fcc-truenas-app
helm install fcc-server fcc-server/fcc-server -f values.yaml
```

## Upgrading

```bash
helm upgrade fcc-server fcc-server/fcc-server -f values.yaml
```

## Troubleshooting

### Admin UI not accessible
- Check `ADMIN_REMOTE_ACCESS=true` in env
- Verify ingress/port-forward is working
- Use token `freecc` (or your custom `ANTHROPIC_AUTH_TOKEN`)

### LLaMA.cpp not starting
- Verify SSH key is mounted at `/home/vinny/.ssh/id_rsa`
- Check `WINDOWS_HOST` and `WINDOWS_USER` are correct
- Test SSH manually: `ssh -i /home/vinny/.ssh/id_rsa user@host`

### Provider errors
- Check Admin UI → Providers for API key status
- Use "Test" button on each provider
- View logs: `kubectl logs -l app.kubernetes.io/name=fcc-server`

## Resources

- **GitHub**: https://github.com/Alishahryar1/free-claude-code
- **Documentation**: https://github.com/Alishahryar1/free-claude-code/blob/main/docs/
- **Issues**: https://github.com/Alishahryar1/free-claude-code/issues