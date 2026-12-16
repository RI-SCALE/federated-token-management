# RI-SCALE federated token management

RI-SCALE services request access tokens for specific resources. When one service calls another on behalf of a user, it can request a token for the downstream service through token exchange.

The [federated token management design](docs/design.md) describes token creation, audience checks, exchange, consent, renewal and revocation. It includes an example validation matrix for the proposed profile.

The `tests/` directory is reserved for profile validation tests.
