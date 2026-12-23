# Send and collect mail
<!-- agent-hint
covers: the client scripts that leave and fetch a message, and the sender check
source: hivemind_rendezvous/client.py, hivemind_rendezvous/mailbox.py
generated: no
verify: python3 -c "import re;t=open('docs/use.md').read();[compile(b,'page','exec') for b in re.findall(r'\x60{3}python\n(.*?)\x60{3}',t,re.S)]" && grep -q 'def make_deposit_envelope' hivemind_rendezvous/client.py
see: security.md
-->

This page shows a sender and a recipient. Both are normal HiveMind clients of the node.

## Install

Each client needs Python 3.10 or later. The sender also needs `hivemind-rendezvous`, for `make_deposit_envelope`.

On the machine of the sender:

```bash
uv pip install -U --prerelease=allow hivemind-bus-client "hivemind-rendezvous>=2.0.0a1"
```

On the machine of the recipient:

```bash
uv pip install -U --prerelease=allow hivemind-bus-client
```

## Identities

Each client keeps its own identity. For a node on a different machine, replace `127.0.0.1` with its address.

```bash
hivemind-client --app alice set-identity --key alice-key --password alice-key-password-long-enough-42 --host 127.0.0.1 --port 5678
hivemind-client --app bob set-identity --key bob-key --password bob-key-password-long-enough-42 --host 127.0.0.1 --port 5678
```

The sender needs two facts about the recipient: the access key on the node, which is the mailbox address, and the public key, which encrypts the message. Run this command as the recipient, then give `bob.pub` to the sender:

```bash
python -c 'from hivemind_bus_client.identity import NodeIdentity; print(NodeIdentity(app_name="bob").public_key)' > bob.pub
```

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

The script prints the `status` of the reply, which is `ok` for a stored message.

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

The first run prints `hello`. The second run prints no message, because the first run sent `ack`.

`collect` does not delete. Send `ack` after you store or use the messages. Each `collect` returns a message again until you ack it or it expires, so expect a message twice.

The script cannot decrypt a clear message, or a message for a different public key. Such a message raises an error in `on_reply`, and the script then sends no `ack`. Each client of the node can leave one. To remove it, catch the error and ack its deposit id.

## Check the sender

The node does not tell the recipient who sent a message. The sender can sign the envelope, and the recipient must check the signature, because `hybrid_decrypt` does not.

In the sender script, replace the `envelope` line:

```python
envelope = make_deposit_envelope(open("bob.pub").read(), "hello",
                                 sign_key=open(client.identity.private_key).read())
```

Give the public key of the sender to the recipient:

```bash
python -c 'from hivemind_bus_client.identity import NodeIdentity; print(NodeIdentity(app_name="alice").public_key)' > alice.pub
```

In the recipient script, replace the `on_reply` function with this code:

```python
import pybase64
from poorman_handshake.asymmetric.utils import verify_RSA


def signed_by(public_key, envelope):
    try:
        ciphertext = pybase64.b64decode(envelope.get("ciphertext", ""))
        signature = pybase64.b64decode(envelope.get("signature", ""))
    except (TypeError, ValueError):
        return False
    return verify_RSA(public_key, ciphertext, signature)


def on_reply(reply):
    mail = reply.payload.get("messages", [])
    ids = []
    for entry in mail:
        inner = HiveMessage.deserialize(entry["payload"])
        if signed_by(open("alice.pub").read(), inner.payload):
            print(hybrid_decrypt(open(identity.private_key).read(), inner.payload).decode())
        ids.append(entry["deposit_id"])
    if ids:
        client.emit(HiveMessage(HiveMessageType.RENDEZVOUS,
                                payload={"cmd": "ack", "deposit_ids": ids}))
```

This function prints only a message that the sender signed. Its `ack` also removes each refused message. The signature covers the ciphertext only. A signed message that the script cannot decrypt, such as one for a different public key, still raises an error, and the script then sends no `ack`.

---
[← Set up a node](setup.md) · [Home](index.md) · [Security →](security.md)
