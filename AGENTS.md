# AGENTS.md: hivemind-rendezvous

The store-and-forward mailbox that hivemind-core loads when `rendezvous.enabled` is set.

## Map

| Path | Content |
| :--- | :--- |
| `hivemind_rendezvous/mailbox.py` | `RendezvousMailbox`, the three commands |
| `hivemind_rendezvous/storage.py` | `RendezvousStore`, the JSON file and the limits |
| `hivemind_rendezvous/client.py` | `make_deposit_envelope` for senders |
| `test/` | tests |
| `docs/` | user pages, start at `docs/index.md` |

## Setup and test

```bash
uv venv
uv pip install --python .venv/bin/python --prerelease=allow -e ".[dev]"
.venv/bin/pytest test/
```

## Rules

- `collect` and `ack` use the mailbox of the access key of the connection. A request cannot name a mailbox.
- `collect` does not delete. Only `ack` does.
- Accept `INTERCOM` only, and do not read its payload.
- Check the count limits inside the lock of the store.
- hivemind-core calls `RendezvousMailbox(max_pending_per_mailbox=...)` and `handle(message, owner)`. Keep both.
- hivemind-core reads `VERSION_MAJOR`, `VERSION_MINOR` and `VERSION_BUILD` from `version.py`. Keep these names.
- Tests give the store a temporary `data_dir`.
