# Set up a rendezvous node
<!-- agent-hint
covers: how to install the package and switch the mailbox on in hivemind-core
source: hivemind_rendezvous/mailbox.py, hivemind-core service.py
generated: no
verify: python3 -c "import re,json;t=open('docs/setup.md').read();d=json.loads(re.findall(r'\x60{3}json\n(.*?)\x60{3}',t,re.S)[0]);assert set(d['rendezvous'])=={'enabled','max_pending_per_mailbox'}"
see: use.md
-->

This page shows the node side.

A rendezvous node is a hivemind-core node, with Python 3.11 or later. Install the package into the environment of hivemind-core:

```bash
uv pip install --prerelease=allow "hivemind-rendezvous>=2.0.0a1"
```

Version 2.0.0a1 is the oldest that hivemind-core accepts. Then add the block to `~/.config/hivemind-core/server.json`:

```json
{
  "rendezvous": {
    "enabled": true,
    "max_pending_per_mailbox": 256
  }
}
```

Start the node with `hivemind-core listen`. The log shows:

```text
rendezvous mailbox enabled
```

A node without the package, or with `enabled` false, answers each request with `{"status": "error", "reason": "not_a_rendezvous_node"}`. A client can then try a different node. That reply differs from a successful collect with no mail.

Add each sender and recipient as a client:

```bash
hivemind-core add-client --name alice --access-key alice-key --password alice-key-password-long-enough-42
hivemind-core add-client --name bob --access-key bob-key --password bob-key-password-long-enough-42
```

---
[Home](index.md) · [Send and collect mail →](use.md)
