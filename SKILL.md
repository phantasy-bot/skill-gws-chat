---
name: gws-chat
version: 1.0.0
description: "Google Chat: Send messages and manage spaces in Google Chat."
metadata:
  workspace: business
  extensionKind: integration
  openclaw:
    category: productivity
    requires:
      bins:
        - gws
    install:
      - kind: npm
        package: "@googleworkspace/cli"
        bins:
          - gws
  agent:
    triggers:
      - "google chat"
      - "chat message"
---

# Google Chat (gws chat)

Send messages and manage Google Chat spaces using the `gws chat` command.

## Prerequisites

Install and authenticate the gws CLI first (see **[gws](/skills/gws)** skill).

## Spaces

```bash
# List spaces
gws chat spaces list --params '{"pageSize": 10}'

# Get space details
gws chat spaces get --params '{"name": "spaces/SPACE_ID"}'
```

## Messages

```bash
# Send message to space
gws chat spaces messages create --params '{"parent": "spaces/SPACE_ID"}' --json '{
  "text": "Hello from the CLI!"
}'

# Send with card (rich formatting)
gws chat spaces messages create --params '{"parent": "spaces/SPACE_ID"}' --json '{
  "cards": [{
    "header": {"title": "Update"},
    "sections": [{"widgets": [{"textParagraph": {"text": "Deployment complete!"}}]}]
  }]
}'
```

## Tips

- Use Chat API in developer preview mode for full functionality
- Messages require a space ID (get from `gws chat spaces list`)
