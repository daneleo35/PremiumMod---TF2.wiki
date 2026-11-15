# Grant Premium automatically after a payment

Your store confirms the payment and tells Premium which Steam account gets access. Premium reads the membership from its database and applies the perks you’ve enabled. The plugin has no checkout, payment webhook or billing system of its own.

The flow is **link Steam account → verify payment → save membership → refresh in-game access**. This is separate from the in-game points shop, rentals and trials.

## What your store needs to do

1. **Link the buyer’s Steam account before checkout.** Use Steam sign-in and save the verified Steam ID against the order on your server. Use that saved ID when fulfilling the order, even if the buyer changes their display name. [Steam sign-in for websites](https://partner.steamgames.com/doc/features/auth#website)
2. **Wait for confirmed payment.** A webhook is a message sent by your payment provider to your backend. Verify its signature, then check the provider’s payment record against your order. Confirm the payment succeeded and the product, amount and currency match. Keep the order pending until the provider confirms payment. Use your provider’s instructions for the exact events and status checks. [Stripe Checkout example](https://docs.stripe.com/checkout/fulfillment?ui=full-page)
3. **Grant access once per order.** Save the provider’s payment ID, your order ID, Steam ID and fulfilment status in your own order records. Use a unique key for fulfilment so repeated notifications cannot grant the same order twice or extend a subscription twice. Keep paid orders pending fulfilment if the database is unavailable, and retry until the grant is saved. On retry, check that the order still qualifies, so a refunded order cannot restore access. [Example of webhook retries and duplicate events](https://docs.stripe.com/webhooks#handle-duplicate-events)
4. **Confirm the grant after it’s saved.** Record the order as fulfilled once the membership write has committed or the server has confirmed it. Tell already-connected players to reconnect if you haven’t arranged a refresh. Players can check access with `!premium_status`.

## Option 1: Write to the shared MySQL database

Use this when your website and TF2 server can both reach the same MySQL database.

1. Add a MySQL entry called `premium` to `tf/addons/sourcemod/configs/databases.cfg`. Set `driver` to `mysql` and fill in the host, database name, user, password and port. Merge the entry into the existing file. [SourceMod database example for Premium](https://github.com/daneleo35/PremiumMod---TF2/blob/main/configs/premium-databases.example.txt)
2. In `tf/cfg/sourcemod/premium_rebuilt.cfg`, set:

   ```cfg
   premium_enable "1"
   premium_use_mysql "1"
   premium_database "premium"
   ```

3. Restart the server to load the new settings. SourceMod’s log should show `Premium schema ready on premium (MySQL).` The selected database must already exist. The plugin creates its membership and trial tables inside that database. Moving from SQLite to MySQL requires migrating existing memberships and other saved data separately. [Storage and recovery](Storage-and-Recovery)
4. Give the payment backend its own database login with `SELECT`, `INSERT` and `UPDATE` on `premium_v3_members`. Allow `DELETE` if it removes access. Keep the database credentials and webhook secret on the backend, and restrict database access to trusted hosts.

The table is `premium_v3_members`. It has one column, `steamid`, a `VARCHAR(32)` primary key. A row gives that Steam account Premium membership. Use the canonical Steam3 format, such as `[U:1:246912]`. If Steam sign-in gives you Steam64, parse it as a 64-bit integer or BigInt, subtract `76561197960265728`, then put the result in `[U:1:<account ID>]`. The account ID must be between `1` and `4294967295`. For example, `76561197960512640` becomes `[U:1:246912]`. In JavaScript, keep Steam64 as a string until you convert it to `BigInt`.

After payment is verified, run this prepared query and bind the player’s Steam3 ID to `?`. Repeating the query for the same account leaves a single membership row. [MySQL duplicate-key update behaviour](https://dev.mysql.com/doc/refman/8.0/en/insert-on-duplicate.html)

```sql
INSERT INTO premium_v3_members (steamid) VALUES (?)
ON DUPLICATE KEY UPDATE steamid = steamid;
```

Store payment references, subscription dates and order status in the store’s own tables. Premium only reads the Steam ID from this membership table.

**When access appears in-game.** The plugin reads the database when a player connects. For players already online, an admin can run `sm_prem_reload` in the server console after the write has committed. Run it on each TF2 server with connected players that needs an immediate refresh. Spawn bonuses such as starting ammo and metal take effect on the next spawn.

## Option 2: Use the TF2 server console

A trusted backend with server console access can run the same command an admin uses. This also works with the default local SQLite database. The player can be offline. The plugin accepts Steam2, Steam3 or Steam64 and stores it as Steam3.

```text
sm_premadduser "[U:1:246912]"
```

Pass only a validated Steam ID from the order. Keep console access in the backend and build the command from that fixed command name and the validated ID. The database write happens in the background. Wait for the plugin’s `Updated [U:1:…]` confirmation or check that the membership row exists before marking the order fulfilled. After the write succeeds, Premium refreshes the matching online player on that server. [Membership commands](Commands)

## Expiry, refunds and cancellations

Database membership lasts while the row exists. For a permanent grant, leave it in place. For a timed pass or subscription, the store must track the paid-through date and run a scheduled job to remove expired access. Process refunds and chargebacks according to your store’s access rules. A subscription set to cancel at the end of its paid period can keep access until that date.

Before removing an account’s membership, check for other active paid orders and any manual grant you intend to keep. The plugin stores one row per player and cannot tell which order or admin created it. Keep that information in your store if you automate removals. Use the same membership route you used for grants, then refresh online access as needed.

```sql
DELETE FROM premium_v3_members WHERE steamid = ?;
```

```text
sm_premremuser "[U:1:246912]"
```

SourceMod flag access and active Premium trials are separate. A player who qualifies through either can still have Premium after the database membership is removed.

## Check the setup before taking payments

Use your payment provider’s test mode and a Steam account without admin flags, a trial or existing Premium. Confirm that a successful payment grants the right account, that pending or failed payments grant nothing, and that resending a successful notification does not fulfil it twice. Check both a reconnect and a refresh while online. If the store sells timed access, also check renewal and expiry. If `!premium_status` still shows a normal player, check the saved Steam3 ID, the database used by the game server, the server log and the refresh step.
