# SIF4T X DIABLO — User Tracking Update

## Changes
- Guild team files now persist `owner_username` when a user launches a guild.
- Admin Panel > Live Squads displays `Launched by: @username` on each guild card.
- Existing team files without an owner field are matched against user launch history by clan ID and closest launch timestamp.
- Coupon redemption already persisted `used_by` and `used_at`; the Admin Panel now displays both the username and redemption date/time.
- Existing login, guild launch, coupon redemption, API, and bot worker flows are retained.

## Deployment
Replace the previous project files with the contents of this ZIP and restart the Python app. New guild launches will record the launcher automatically. Legacy guild owner names are inferred from the existing `users.json` launch history where a matching record exists; otherwise the panel displays `Unknown`.


## Free Credit (Offerwall.me)
- Dashboard > Coupons includes a Free Credit button. Users open the hosted Offerwall.me page using a server-generated signed user ID.
- A successful, signature-verified Offerwall.me postback credits the matching username directly. Duplicate transaction IDs are ignored. Chargeback status `2` reverses the original credited amount.
- The one-hour cooldown starts only after the first valid successful task postback; failed or abandoned visits do not start the cooldown.
- Admin Panel is now available at `/sif4txadmin` (the old `/admin-panel` route is no longer registered).
- In Admin Panel > Free Credit, enter the Offerwall.me Public API Key and Private Secret Key, set the credit multiplier, enable the feature, then copy the displayed Postback URL into the placement's PTC, shortlink, and task postback settings.
- Configure the Offerwall.me placement currency as `Credits` and set its exchange rate/rounding to match your reward plan. The app keeps the private secret server-side.
- Offerwall.me requires signed user IDs as of 1 October 2026; this project generates the required one-hour HMAC-SHA256 signed link server-side.
- New self-registered accounts start with `0` credits. Existing account balances are preserved.

## Deployment
Replace the project files with this ZIP and restart the Python app. After deployment, open `/sif4txadmin`, save Offerwall.me credentials, configure the displayed postback URL at Offerwall.me, and test one approved task before enabling Free Credit for users.
