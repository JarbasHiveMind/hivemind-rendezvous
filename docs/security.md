# Security
<!-- agent-hint
covers: who can read, send and delete mail, and the limits of the node
source: hivemind_rendezvous/mailbox.py, hivemind_rendezvous/storage.py
generated: no
verify: grep -q 'MAX_MAILBOXES: int = 4096' hivemind_rendezvous/storage.py && grep -q '4096' docs/security.md
see: reference.md
-->

This page states what the mailbox protects and what it does not.

## What is protected

- A client collects and acks only its own mailbox. The node takes the mailbox from the access key of the connection, never from the request.
- The connection to the node is a normal HiveMind session.
- A message that the sender encrypts with `make_deposit_envelope` is unreadable to the node.

The mailbox is not addressed by public key. A client states its public key itself, so it does not prove who the client is.

## What this mailbox cannot do

- It does not check that a message is encrypted. It checks the type `INTERCOM` only, so the node can read a clear payload.
- It does not tell the recipient who sent a message. Give `sign_key` to `make_deposit_envelope` if the recipient must check the sender.
- It does not limit who deposits. Each client of the node can leave mail for each access key, fill a mailbox to its limit, and make mailboxes up to 4096.
- It does not notify the recipient. The recipient must connect and collect.
- It does not keep mail for more than seven days.
- It does not move mail between nodes. The sender and the recipient must use the same node. Each reply names the node in `mailbox_node`.

---
[← Send and collect mail](use.md) · [Home](index.md) · [Reference →](reference.md)
