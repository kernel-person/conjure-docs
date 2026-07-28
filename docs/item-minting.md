# Item Minting

Conjure supports one active item backend per server. Generation and preview maps
continue to work when no compatible backend is installed.

## Supported backends

| Backend | Certified build | Additional requirement |
| --- | --- | --- |
| Nexo | `1.17-dev` supplied fixture | A separate valid Nexo licence |
| ItemsAdder | `4.0.16` | Compatible ProtocolLib installed and enabled |
| CraftEngine | `26.6` | None beyond the backend itself |

Other versions are accepted only when Conjure's runtime capability probe passes.
Run `/cj mint status` to see which backend was selected, its probe results, and any
unverified-version warning.

## Selection

With the default `auto` setting, Conjure selects the first installed, compatible
backend from this priority list: Nexo, ItemsAdder, then CraftEngine. Selecting a
specific backend disables fallback to the others.

## Mint a preview

1. Hold the preview map you want to keep.
2. Run `/cj keep <name>` using lowercase letters, numbers, and underscores.
3. Conjure writes its item files, reloads the selected backend, and verifies that
   the item registered before replacing the preview.

If automatic apply is disabled, Conjure stages the files. An administrator must run
`/cj mint apply`, then the player can mint the preview again. `/cj nexo apply` is an
alias only when Nexo is the selected backend.

Conjure does not overwrite foreign item IDs. A failed reload or verification rolls
back its files and leaves the player's preview intact.
