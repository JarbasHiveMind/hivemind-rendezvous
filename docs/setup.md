# Set up a rendezvous node
<!-- agent-hint
covers: how to install the package and switch the mailbox on in hivemind-core
source: hivemind_rendezvous/mailbox.py, hivemind_rendezvous/version.py, hivemind_core/service.py in hivemind-core
generated: no
verify: python3 -c "import re,json;t=open('docs/setup.md').read();d=json.loads(re.findall(r'\x60{3}json\n(.*?)\x60{3}',t,re.S)[0]);assert set(d['rendezvous'])=={'enabled','max_pending_per_mailbox'}"
see: use.md
-->

This page shows how to make a hivemind-core node hold mail.

You need Python 3.11 or later. Install the two packages into one environment:

```bash
uv pip install -U --prerelease=allow hivemind-core "hivemind-rendezvous>=2.0.0a1"
```

The prereleases are necessary, because hivemind-core 4.0.0 has no mailbox. hivemind-core does not enable a mailbox from a `hivemind-rendezvous` release older than 2.0.0a1.

Set the block in `~/.config/hivemind-core/server.json`, and keep the other keys of the file. The first start of hivemind-core writes this file. If the file does not exist, create it with this block only, and hivemind-core uses its defaults for the other keys:

```json
{
  "rendezvous": {
    "enabled": true,
    "max_pending_per_mailbox": 256
  }
}
```

Add each sender and recipient as a client:

```bash
hivemind-core add-client --name alice --access-key alice-key --password alice-key-password-long-enough-42
hivemind-core add-client --name bob --access-key bob-key --password bob-key-password-long-enough-42
```

The mailbox commands need no `hivemind-core allow-msg` grant.

Start the node with `hivemind-core listen`. The log shows:

```text
rendezvous mailbox enabled
```

The mailbox commands do not use the agent of the node. Other traffic, such as a question, needs the agent.

A node without the package, or with `enabled` false, answers each mailbox request with `status` `error` and `reason` `not_a_rendezvous_node`. A client can then try a different node. That reply differs from a successful collect with no mail.

---
[Home](index.md) · [Send and collect mail →](use.md)
