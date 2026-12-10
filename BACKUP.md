# Backup: Global Backends docs #840 before the 2026-12-10 review changes

This branch keeps wso2/docs-api-platform#840 as it was at `997047e46`, before the changes the
reviewers asked for after the demo on 2026-12-10. It is not meant to be merged.

## Why

- Choosing a Backend per request (`backendExpression`, `availableBackends`, `onNoMatch`,
  `backendKeyExpression`) is no longer part of the built-in Dynamic Endpoint policy. It is
  offered as a custom policy, `dynamic-backend-router`.
- An API whose `upstream.main.ref` or `upstream.sandbox.ref` names a missing Backend is refused
  with 400, instead of deploying with a `BACKEND_NOT_FOUND` warning and answering 503.

## What was removed or rewritten

- `en/docs/api-gateway/next/backends/global-backends.md`:
  - removed: "Route each request by the request context", "Add a Backend without changing the
    API", the expression and `onNoMatch` text in "How Backends work", Step 2 (Kubernetes) and
    "Delete a Backend", the `960006`, `availableBackends` and `905005` rows in "Errors", and the
    expression limitation;
  - "Route to a host chosen per request" (templated Backends with `backendKeyExpression`) became
    the short section "Templated Backends (custom policies)";
  - "Use a Backend as the API's upstream": "You can deploy the API before the Backend"
    (`BACKEND_NOT_FOUND`) became "Create the Backend first" (400).
- `en/docs/api-gateway/next/about-this-release.md`: the Dynamic Endpoint v1.1 parameter list and
  the expression and templated-host bullets.
- `en/docs/api-gateway/next/policies/overview.md`: "or to the Backend that an expression names".

## Restoring

    git checkout backup/gb-840-expression-routing -- <path>
