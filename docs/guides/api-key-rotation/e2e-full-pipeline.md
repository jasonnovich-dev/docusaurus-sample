# Rotating API Keys

## Rotating a Key

1. Go to Settings > API Keys and select "Generate New Key."
2. Update your services one at a time to use the new key, testing each one before moving to the next.
3. Once every service is confirmed working on the new key, go back to Settings > API Keys and select "Revoke" next to the old key.

:::warning
Revocation is immediate and can't be undone. The old key stops working the instant you select it, so only do this after you've fully verified the rotation.
:::

## Why Rotate Keys

API keys should be rotated periodically to limit the damage if one is ever leaked or compromised. Two active keys are supported at once specifically so you can rotate without any downtime. This matters because if there were only one key, revoking it before the new one is deployed everywhere would break the integration mid-rotation.

Both the old and new key will now work simultaneously. This overlap period is intentional and there's no time limit on it. Take as long as needed to update every service, script, and CI job that uses the old key before revoking it.

Rotating keys on a fixed schedule, like every 90 days, is recommended rather than only after a suspected leak, since a fixed schedule limits how long a leaked-but-undetected key could remain usable.

## Key Format

- Keys are prefixed with `sk_live_` for production or `sk_test_` for test mode
- Keys are 48 characters long including the prefix
- Keys never expire on their own; they remain valid until explicitly revoked