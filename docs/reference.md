# Reference
<!-- agent-hint
covers: each command, reply reason, limit and the storage file
source: hivemind_rendezvous/mailbox.py, hivemind_rendezvous/storage.py, hivemind_core/protocol.py in hivemind-core
generated: no
verify: python3 -c "import re,sys;s=open('hivemind_rendezvous/mailbox.py').read()+open('hivemind_rendezvous/storage.py').read();[sys.exit(r) for r in re.findall(r'^\| \x60([a-z_]+)\x60 \| (?:The|A|An|No)',open('docs/reference.md').read(),re.M) if r not in ('not_a_rendezvous_node','mailbox_error') and chr(34)+r+chr(34) not in s]"
see: index.md
-->

This page lists the wire format of the `RENDEZVOUS` payload, the limits and the storage.

## Commands

| `cmd` | Fields | Reply |
| :--- | :--- | :--- |
| `deposit` | `target_key`: access key of the recipient. `payload`: a serialised `INTERCOM` message. `ttl`: optional, in seconds | `deposit_id` |
| `collect` | none | `messages`: a list of `deposit_id` and `payload` |
| `ack` | `deposit_ids`: a list | `removed`: the number of deleted messages |

Each reply has `status`, `ok` or `error`. An error has a `reason`. An ack of an unknown id deletes nothing. Each reply from hivemind-core also has `mailbox_node`: the public key of the node that answered, or `null` when the node has no public key.

## Reasons

| `reason` | Cause |
| :--- | :--- |
| `not_a_rendezvous_node` | The node has no mailbox. |
| `no_client_identity` | The connection has no access key. |
| `unknown_command` | The `cmd` is not one of the three. |
| `missing_fields` | A `deposit` has no `target_key` string or no `payload`, or an `ack` has no `deposit_ids` list. |
| `invalid_payload` | The `payload` is not a string that holds a serialised HiveMind message. |
| `payload_must_be_intercom` | The message has a different type. |
| `invalid_ttl` | The `ttl` does not convert to an integer above zero. |
| `payload_too_large` | The `payload` is larger than 256 KiB. |
| `mailbox_full` | The mailbox holds `max_pending_per_mailbox` messages. |
| `too_many_mailboxes` | The node holds 4096 mailboxes, and the deposit needs one more. |
| `mailbox_error` | The mailbox raised an error, for example on a failed write to the disk. |

## Limits and storage

`max_pending_per_mailbox` is 256 by default. A message expires after `ttl` seconds. The default and the maximum are seven days. The node never returns an expired message. A `deposit` or a `collect` also deletes the expired messages of all mailboxes, at most once in 5 minutes.

The mail is in `$XDG_DATA_HOME/hivemind/rendezvous.json`, usually `~/.local/share/hivemind/rendezvous.json`. The file uses SHA-256 fingerprints in place of access keys. The node replaces the file at each change and holds all mail in memory. It renames an unreadable file to `rendezvous.json.corrupt-<time>` and starts empty.

## Tests

```bash
uv venv
uv pip install --python .venv/bin/python --prerelease=allow -e ".[dev]"
.venv/bin/pytest test/
```

---
[← Security](security.md) · [Home](index.md)
