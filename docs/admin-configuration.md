# Administrator Configuration

Conjure creates `plugins/Conjure/config.yml` on first start. Stop the server before
editing it, then start the server again after saving.

## Server identity

| Setting | Purpose |
| --- | --- |
| `server-uuid` | Stable installation identifier; generated automatically. |
| `server-secret` | Credential issued by `/cj pair`; never share or log it. |
| `server-name` | Optional friendly name shown in the dashboard. |
| `server-address` | Optional public address shown in the dashboard. |

The packaged Supabase URL, public key, and dashboard URL are release settings. Do
not replace them unless you are operating an authorized custom environment.

## Generation interface

```yaml
generation-ui:
  default: dialog
  dialog-enabled: true
  book-enabled: true
  draft-expiry-minutes: 30
```

Set `default` to `dialog` or `book`. Disabling an interface prevents players from
opening it. `development-commands-enabled` must remain `false` on production
servers.

## Item backend

```yaml
minting:
  backend: auto
  priority:
    - nexo
    - itemsadder
    - craftengine
  automatic-apply: true
```

`backend` accepts `auto`, `nexo`, `itemsadder`, or `craftengine`. With `auto`, the
first compatible backend in `priority` wins. When `automatic-apply` is `true`,
Conjure reloads and verifies the backend during minting. Existing configurations
without this key fall back to the legacy `nexo.automatic-apply` value.
