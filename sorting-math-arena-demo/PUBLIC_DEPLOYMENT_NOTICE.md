# Public deployment boundary

This directory contains only the limited static browser demo required for public interaction.

It must not contain:

- payment or webhook secrets;
- database credentials;
- authentication authority;
- subscription entitlements;
- premium server logic;
- private source repositories;
- creator-only export services; or
- administrator credentials.

All paid, account, subscription, and premium functionality belongs in the separately hosted server application.
