## Architectural Advice

Before implementing:

Keep identity configuration declarative.

Avoid embedding application-specific roles directly.

Standardize JWT claims early (sub, roles, tenant, permissions).

Design claim structure for future multi-tenancy even if you don't need it today.

Keep gateway rules versioned and environment-specific.

