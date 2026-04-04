# SolFoundry GitHub Action

Automatically post GitHub issues as SolFoundry bounties when labeled.

## Overview

This GitHub Action watches for issues with specific labels and automatically posts them as bounties on SolFoundry. It's designed for external repositories that want to integrate with the SolFoundry bounty system.

## Features

- 🔷 **Automatic Bounty Posting** - Automatically post issues as bounties when labeled
- 💰 **Customizable Rewards** - Set default rewards or use label-based tiers
- 🔒 **Secure** - Uses API keys stored as GitHub secrets
- 📝 **Auto-Comment** - Adds a comment to the issue confirming bounty posting

## Usage

### 1. Install the Action

Create `.github/workflows/solfoundry-bounty.yml` in your repository:

```yaml
name: 'SolFoundry Bounty'

on:
  issues:
    types: [labeled]

jobs:
  post-bounty:
    runs-on: ubuntu-latest
    steps:
      - name: 'Post Bounty to SolFoundry'
        uses: solfoundry/solfoundry-github-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          solfoundry-api-key: ${{ secrets.SOLFOUNDRY_API_KEY }}
          bounty-label: 'bounty'
          reward-amount: '100000'
```

### 2. Configure Secrets

Add the following secrets in your GitHub repository settings:

| Secret | Description |
|--------|-------------|
| `SOLFOUNDRY_API_KEY` | Your SolFoundry API key |

Get your API key from [SolFoundry Dashboard](https://app.solfoundry.xyz).

### 3. Add Labels to Issues

When you add the configured label (default: `bounty`) to an issue, the Action will automatically post it as a SolFoundry bounty.

## Configuration Options

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `github-token` | Yes | `${{ github.token }}` | GitHub token for API access |
| `solfoundry-api-key` | Yes | - | SolFoundry API key |
| `bounty-label` | No | `bounty` | Label that triggers bounty creation |
| `reward-amount` | No | `100000` | Default reward in FNDRY tokens |
| `reward-tiers` | No | `{}` | JSON map of labels to reward amounts |
| `ignore-users` | No | - | Comma-separated list of users to ignore |

## Reward Tiers Example

```yaml
- name: 'Post Bounty to SolFoundry'
  uses: solfoundry/solfoundry-github-action@v1
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    solfoundry-api-key: ${{ secrets.SOLFOUNDRY_API_KEY }}
    bounty-label: 'bounty'
    reward-amount: '100000'
    reward-tiers: >
      {
        "bounty-easy": 50000,
        "bounty-medium": 100000,
        "bounty-hard": 250000,
        "bounty-expert": 500000
      }
```

With this configuration:
- Issues labeled `bounty-easy` → 50,000 FNDRY
- Issues labeled `bounty-medium` → 100,000 FNDRY  
- Issues labeled `bounty-hard` → 250,000 FNDRY
- Issues labeled `bounty-expert` → 500,000 FNDRY

## Ignoring Users

Exclude certain users (like bots) from triggering bounties:

```yaml
- name: 'Post Bounty to SolFoundry'
  uses: solfoundry/solfoundry-github-action@v1
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    solfoundry-api-key: ${{ secrets.SOLFOUNDRY_API_KEY }}
    ignore-users: 'bot,github-actions[bot],dependabot[bot]'
```

## Example Workflows

### Basic Setup

```yaml
name: 'SolFoundry Bounty'

on:
  issues:
    types: [labeled]

jobs:
  post-bounty:
    runs-on: ubuntu-latest
    if: contains(github.event.label.name, 'bounty')
    steps:
      - name: 'Post Bounty to SolFoundry'
        uses: solfoundry/solfoundry-github-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          solfoundry-api-key: ${{ secrets.SOLFOUNDRY_API_KEY }}
```

### Multi-Label Support

```yaml
name: 'SolFoundry Bounty'

on:
  issues:
    types: [labeled]

jobs:
  post-bounty:
    runs-on: ubuntu-latest
    steps:
      - name: 'Post Bounty to SolFoundry'
        uses: solfoundry/solfoundry-github-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          solfoundry-api-key: ${{ secrets.SOLFOUNDRY_API_KEY }}
          bounty-label: ${{ github.event.label.name }}
          reward-tiers: >
            {
              "small-bounty": 25000,
              "medium-bounty": 75000,
              "large-bounty": 150000
            }
```

## Troubleshooting

### Bounty not posting?

1. Check that the label name matches exactly
2. Verify the `SOLFOUNDRY_API_KEY` is correct
3. Check GitHub Actions logs for errors

### API errors?

- Ensure your API key has the correct permissions
- Check [SolFoundry API documentation](https://docs.solfoundry.xyz) for rate limits

## License

MIT License - see [LICENSE](LICENSE) for details.

## Support

- 📖 [Documentation](https://docs.solfoundry.xyz)
- 💬 [Discord](https://discord.gg/solfoundry)
- 🐛 [Issue Tracker](https://github.com/solfoundry/solfoundry-github-action/issues)