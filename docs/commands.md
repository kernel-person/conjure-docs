# Commands

`/conjure` and `/cj` are equivalent.

| Command | Description | Permission |
| --- | --- | --- |
| `/cj gen <prompt>` | Generate an asset directly. | `conjure.gen` |
| `/cj gen` or `/cj create` | Open the configured generation interface. | `conjure.gen` |
| `/cj gen --book` | Start the writable-book workflow. | `conjure.gen` |
| `/cj reroll` | Generate again from the previous settings for one credit. | `conjure.gen` |
| `/cj keep <name>` | Mint the held preview as an item. | `conjure.keep` |
| `/cj previews retry` | Retry delivery of preserved previews. | `conjure.use` |
| `/cj previews clear` | Discard preserved previews. | `conjure.use` |
| `/cj credits` | Show the current generation-credit balance. | `conjure.use` |
| `/cj credits buy` | Open the credit-purchase flow. | `conjure.use` |
| `/cj dashboard` | Open server management in the dashboard. | `conjure.admin` |
| `/cj mint status` | Show the selected item backend and compatibility checks. | `conjure.use` |
| `/cj mint apply` | Apply manually staged item-backend files. | `conjure.admin` |
| `/cj pair <code>` | Pair the server using a dashboard code. | `conjure.admin` |
| `/cj uuid` | Show your Minecraft UUID. | `conjure.use` |
| `/cj help` | Show the in-game command summary. | `conjure.use` |
| `/cj man <topic>` | Show detailed in-game help. | `conjure.use` |

## Generation controls

Use `/cj gen help` for the current flag syntax and allowed values. Controls cover
palette size, content size, outline style, outline weight, and detail handling.
The prompt must contain between 1 and 500 characters.

!!! tip
    `/cj man gen`, `/cj man outline`, `/cj man shading`, and `/cj man detail`
    explain the generation options in game.
