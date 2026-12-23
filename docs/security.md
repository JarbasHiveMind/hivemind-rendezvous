# Security
<!-- agent-hint
covers: who can read, send and delete mail, and the limits of the node
source: hivemind_rendezvous/mailbox.py, hivemind_rendezvous/storage.py, hivemind_rendezvous/client.py
generated: no
verify: grep -q 'MAX_MAILBOXES: int = 4096' hivemind_rendezvous/storage.py && grep -q '4096' docs/security.md
see: reference.md
-->

This page states what the mailbox protects and what it does not.

## What is protected

- A client collects and acks only its own mailbox. The node takes the mailbox from the access key of the connection, never from the request.
- The connection to the node is an encrypted HiveMind session, as for other traffic.
- A message that the sender encrypts with `make_deposit_envelope` is unreadable to the node.

The mailbox is not addressed by public key. A client states its public key itself, so it does not prove who the client is.

## What this mailbox cannot do

- It does not check that a message is encrypted. It checks the type `INTERCOM` only, so the node can read a clear payload.
- It does not tell the recipient who sent a message. `sign_key` adds a signature to the envelope, but `hybrid_decrypt` does not check it. The recipient must [check the sender](use.md#check-the-sender).
- It does not limit who deposits. Each client of the node can leave mail for each access key, also with no `allow-msg` grant. It can fill a mailbox to its limit, and it can make mailboxes until the node holds 4096.
- It does not notify the recipient. The recipient must connect and collect.
- It does not delete mail on time. A message expires after seven days at the latest, and the node does not return an expired message. The storage file keeps it until a later request on the node deletes it.
- It does not move mail between nodes. The sender and the recipient must use the same node. Each reply from hivemind-core names the node in `mailbox_node`.

---
[← Send and collect mail](use.md) · [Home](index.md) · [Reference →](reference.md)
