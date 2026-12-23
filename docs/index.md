# hivemind-rendezvous documentation
<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9-]*\.md)' docs/index.md | tr -d '()' | sort -u)
see: ../README.md
-->

A node with this package holds mail for other nodes. It serves the `RENDEZVOUS` message type of HiveMind.

```mermaid
sequenceDiagram
    participant A as Sender
    participant R as Rendezvous node
    participant B as Recipient
    A->>R: deposit for B
    Note over R: B is not connected
    B->>R: collect
    R->>B: messages
    B->>R: ack
```

## Quickstart

```bash
uv pip install -U --prerelease=allow hivemind-core "hivemind-rendezvous>=2.0.0a1"
```

```json
{
  "rendezvous": {
    "enabled": true,
    "max_pending_per_mailbox": 256
  }
}
```

Set the block in the `server.json` of hivemind-core and restart it. [Set up a node](setup.md) gives each step.

## Pages

| Page | What you get there |
| :--- | :--- |
| [Set up a node](setup.md) | install, enable and check a rendezvous node |
| [Send and collect mail](use.md) | the two client scripts |
| [Security](security.md) | who can do what, and what the node cannot do |
| [Reference](reference.md) | commands, replies, limits and storage |
