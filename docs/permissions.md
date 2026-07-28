# Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `conjure.use` | Everyone | Use basic Conjure commands. |
| `conjure.gen` | Everyone | Generate and reroll pixel art. |
| `conjure.keep` | Operators | Mint a held preview as a permanent item. |
| `conjure.admin` | Operators | Pair the server, open server management, and apply staged backend files. |
| `conjure.*` | Operators | Grants every Conjure permission. |

Use your permissions plugin to change these defaults. For example, a public server
may grant `conjure.keep` only to selected groups while leaving generation available
to everyone.

!!! warning
    Only trusted administrators should receive `conjure.admin`. Pairing changes the
    credential used by the server to access its Conjure account.
