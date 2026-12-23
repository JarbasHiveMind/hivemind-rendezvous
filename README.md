# hivemind-rendezvous
<!-- agent-hint
covers: what the package does and how to enable it
source: pyproject.toml, hivemind_rendezvous/mailbox.py
generated: no
verify: grep -q 'cmd == "deposit"' hivemind_rendezvous/mailbox.py && sed '1,/-->/d' README.md | grep -q 'max_pending_per_mailbox' && grep -q 'max_pending_per_mailbox' hivemind_rendezvous/mailbox.py
see: docs/index.md
-->

A mailbox on a HiveMind node, for two nodes that are never online at the same time. One node leaves an `INTERCOM` message, and the other collects it later. It runs inside hivemind-core, on the same port and with the same credentials as its other traffic.

## Quickstart

On the node that holds mail, install hivemind-core and this package (Python 3.11 or later):

```bash
uv pip install -U --prerelease=allow hivemind-core "hivemind-rendezvous>=2.0.0a1"
```

Set this block in `~/.config/hivemind-core/server.json`, keep the other keys, and restart hivemind-core:

```json
{
  "rendezvous": {
    "enabled": true,
    "max_pending_per_mailbox": 256
  }
}
```

The log shows `rendezvous mailbox enabled`.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Set up a node](docs/setup.md) | install, enable and check a rendezvous node |
| [Send and collect mail](docs/use.md) | the two client scripts |
| [Security](docs/security.md) | who can do what, and what the node cannot do |
| [Reference](docs/reference.md) | commands, replies, limits and storage |
| [HiveMind community docs: discovery](https://jarbashivemind.github.io/HiveMind-community-docs/concepts/discovery/) | where the mailbox fits in a HiveMind mesh |

## License

Apache-2.0
