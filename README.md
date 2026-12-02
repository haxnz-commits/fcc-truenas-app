# TrueNAS App: Free Claude Code Server

This directory contains a Helm chart for deploying Free Claude Code Server on TrueNAS SCALE via the Apps system.

## Quick Start

### Option 1: Install from Local Chart (Recommended for Development)

```bash
# On your TrueNAS SCALE, copy this directory to the TrueNAS host
# Then install via Helm:
helm install fcc-server ./fcc-server -n ix-fcc-server --create-namespace
```

### Option 2: Add as Custom Catalog

1. Push this `truenas-app` directory to a Git repository (e.g., GitHub)
2. In TrueNAS SCALE: **Apps → Manage Catalogs → Add Catalog**
   - **Name**: `fcc-local`
   - **Repository URL**: `https://github.com/yourusername/fcc-truenas-app`
   - **Branch**: `main`
   - **Catalog Type**: `Helm`
4. Click **Save**, then **Apps → Discover Apps → fcc-server → Install**

### Option 3: Manual Install via TrueNAS UI

1. **Apps → Custom App**
2. Paste the contents of `values.yaml` into the YAML editor
3. Adjust settings as needed
4. Click **Install**

## Configuration

### Required Pre-Setup

Before installing, prepare these on your TrueNAS host:

#### 1. SSH Key for LLaMA.cpp Lifecycle
```bash
# On TrueNAS host, create dataset for SSH keys
mkdir -p /mnt/pool/ix-apps/fcc-server/ssh
chmod 700 /mnt/pool/ix-apps/fcc-server/ssh
cp ~/.ssh/id_rsa /mnt/pool/ix-apps/fcc-server/ssh/
chmod 600 /mnt/pool/ix-apps/fcc-server/ssh/id_rsa
```

#### 2. Create Datasets for Persistence
```bash
# Config dataset
mkdir -p /mnt/pool/ix-apps/fcc-server/config
chown -R 1002:1002 /mnt/pool/ix-apps/fcc-server/config

# Claude dataset
mkdir -p /mnt/pool/ix-apps/fcc-server/claude
chown -R 1002:1002 /mnt/pool/ix-apps/fcc-server/claude
```

#### 3. Configure Values

Edit `values.yaml` or use the TrueNAS UI to set:

| Setting | Value | Notes |
|---------|-------|-------|
| `persistence.config.existingClaim` | `fcc-server-config` | Or leave empty to auto-create |
| `persistence.claude.existingClaim` | `fcc-server-claude` | Or leave empty |
| `persistence.ssh.existingClaim` | `fcc-server-ssh` | Or leave empty |
| `env.WINDOWS_HOST` | `10.1.1.108` | Your Windows LLaMA.cpp host |
| `env.WINDOWS_USER` | `vinnyg` | Windows SSH user |
| `env.ANTHROPIC_AUTH_TOKEN` | `your-secure-token` | Change from default! |

### Using Host Path Volumes (Alternative to PVCs)

If you prefer host paths over PVCs, modify `templates/deployment.yaml` to use `hostPath` instead of `persistentVolumeClaim`.

## Building the Image

The chart expects a locally built image named `fcc-server:local`. Build it on the TrueNAS host:

```bash
# Copy the project to TrueNAS
scp -r /path/to/localllm root@truenas:/tmp/localllm

# On TrueNAS, build
cd /tmp/localllm
docker build -t fcc-server:local .
```

Or use the build args in the chart:
```yaml
build:
  enabled: true
  context: /path/to/localllm
```

## Accessing the App

After installation:

1. **Via Ingress** (if enabled): `http://fcc-server.yourdomain.com/admin`
2. **Via Port Forward**: `kubectl port-forward -n ix-fcc-server svc/fcc-server 8083:8083`
3. **Via NodePort** (if configured): `http://truenas-ip:30083/admin`

Default admin token: `freecc` (change via `ANTHROPIC_AUTH_TOKEN`)

## Updating

```bash
# Via Helm
helm upgrade fcc-server ./fcc-server -n ix-fcc-server -f values.yaml

# Or via TrueNAS UI: Apps → Installed → fcc-server → Update
```

## Uninstalling

```bash
helm uninstall fcc-server -n ix-fcc-server
# PVCs are retained by default
```

## Troubleshooting

### Pod Stuck in Pending
```bash
kubectl describe pod -n ix-fcc-server -l app.kubernetes.io/name=fcc-server
# Check events for PVC binding issues, node selector, resources
```

### Admin UI Returns 403
- Verify `ADMIN_REMOTE_ACCESS=true`
- Check `ANTHROPIC_AUTH_TOKEN` matches your request header
- Ensure ingress/port-forward is working

### LLaMA.cpp Won't Start
- Verify SSH key is mounted: `kubectl exec -it pod -- ls -la /home/vinny/.ssh/`
- Test SSH manually: `kubectl exec -it pod -- ssh -i /home/vinny/.ssh/id_rsa user@host`
- Check Windows host firewall allows SSH

### ImagePullBackOff
- Ensure image exists locally: `docker images | grep fcc-server`
- Or push to registry and update `image.repository`/`image.tag`

## File Structure

```
truenas-app/
└── fcc-server/
    ├── Chart.yaml           # Chart metadata
    ├── values.yaml          # Default configuration
    ├── questions.yaml       # TrueNAS UI schema
    ├── app-readme.md        # App description
    └── templates/
        ├── _helpers.tpl     # Template helpers
        ├── deployment.yaml  # K8s Deployment
        ├── service.yaml     # K8s Service
        ├── ingress.yaml     # Ingress (optional)
        ├── pvc.yaml         # PersistentVolumeClaims
        └── NOTES.txt        # Post-install notes
```

## Customization

To customize for your environment:

1. Fork this directory to your own Git repo
2. Modify `values.yaml` with your defaults
3. Adjust `questions.yaml` for your preferred UI options
4. Add to TrueNAS as custom catalog

## License

AGPL-3.0-only (same as free-claude-code)