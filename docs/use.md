# Send and collect mail
<!-- agent-hint
covers: the two client scripts that leave and fetch a message
source: hivemind_rendezvous/client.py, hivemind_rendezvous/mailbox.py
generated: no
verify: python3 -c "import re;t=open('docs/use.md').read();[compile(b,'page','exec') for b in re.findall(r'\x60{3}python\n(.*?)\x60{3}',t,re.S)]" && grep -q 'def make_deposit_envelope' hivemind_rendezvous/client.py
see: security.md
-->

This page shows a sender and a recipient. Both are normal HiveMind clients of the node.

## Identities

Each client keeps its own identity:

```bash
hivemind-client --app alice set-identity --key alice-key --password alice-key-password-long-enough-42 --host 127.0.0.1 --port 5678
hivemind-client --app bob set-identity --key bob-key --password bob-key-password-long-enough-42 --host 127.0.0.1 --port 5678
```

The sender needs two facts about the recipient: the access key on the node, which is the mailbox address, and the public key, which encrypts the message. Get the public key from the recipient:

```bash
python -c 'from hivemind_bus_client.identity import NodeIdentity; print(NodeIdentity(app_name="bob").public_key)' > bob.pub
```

The clients need `hivemind-rendezvous` for `make_deposit_envelope` only.

## Leave a message

```python
import time

from hivemind_bus_client import HiveMessageBusClient
from hivemind_bus_client.identity import NodeIdentity
from hivemind_bus_client.message import HiveMessage, HiveMessageType
from hivemind_rendezvous.client import make_deposit_envelope

client = HiveMessageBusClient(identity=NodeIdentity(app_name="alice"))
client.connect()
client.on(HiveMessageType.RENDEZVOUS, lambda reply: print(reply.payload["status"]))

envelope = make_deposit_envelope(open("bob.pub").read(), "hello")
client.emit(HiveMessage(HiveMessageType.RENDEZVOUS, payload={
    "cmd": "deposit",
    "target_key": "bob-key",
    "payload": HiveMessage(HiveMessageType.INTERCOM, payload=envelope).serialize(),
}))
time.sleep(3)
client.close()
```

The script prints `ok`.

## Collect

```python
import time

from hivemind_bus_client import HiveMessageBusClient
from hivemind_bus_client.encryption import hybrid_decrypt
from hivemind_bus_client.identity import NodeIdentity
from hivemind_bus_client.message import HiveMessage, HiveMessageType

identity = NodeIdentity(app_name="bob")
client = HiveMessageBusClient(identity=identity)
client.connect()


def on_reply(reply):
    mail = reply.payload.get("messages", [])
    ids = []
    for entry in mail:
        inner = HiveMessage.deserialize(entry["payload"])
        print(hybrid_decrypt(open(identity.private_key).read(), inner.payload).decode())
        ids.append(entry["deposit_id"])
    if ids:
        client.emit(HiveMessage(HiveMessageType.RENDEZVOUS,
                                payload={"cmd": "ack", "deposit_ids": ids}))


client.on(HiveMessageType.RENDEZVOUS, on_reply)
client.emit(HiveMessage(HiveMessageType.RENDEZVOUS, payload={"cmd": "collect"}))
time.sleep(3)
client.close()
```

The first run prints `hello`, and the second run prints nothing, because the first one sent `ack`. Send `ack` after you have stored or used the messages. The node sends each message again until you do, so expect a message twice.

---
[← Set up a node](setup.md) · [Home](index.md) · [Security →](security.md)
