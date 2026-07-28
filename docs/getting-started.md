# Getting Started

## Install and pair the server

1. Install Java 21 and run Paper 1.21.11.
2. Place the Conjure JAR in the server's `plugins` directory and restart the server.
3. Sign in to the Conjure dashboard and add your server.
4. Copy the eight-character pairing code shown by the dashboard.
5. In Minecraft, run `/cj pair <code>` as an operator or a player with
   `conjure.admin`.

Pairing saves an opaque server credential in `plugins/Conjure/config.yml`. Do not
share, publish, or log that credential.

## Create an item

Run `/cj gen <description>` for a direct generation. You can also run `/cj create`
or `/cj gen` with no description to open Paper's native generation dialog.

For a writable-book workflow, run:

```text
/cj gen --book
```

The book and dialog let you review the prompt and controls before submitting.
Drafts belong to the player who created them, expire after 30 minutes by default,
and consume no credit until submitted.

## Choose a preview

Conjure delivers Vanilla, Farmer's Delight, Farm & Charm, and Hybrid preview maps.
Hold the preview you want and run:

```text
/cj keep my_item_name
```

Names use lowercase letters, numbers, and underscores. Keeping requires a compatible
[item backend](item-minting.md). Generation and preview maps still work without one.
