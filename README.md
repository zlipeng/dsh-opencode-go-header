# dsh-opencode-session

Adds the `x-opencode-session` header to OpenCode Go inference requests.

## Why

The OpenCode Go gateway rejects requests without `x-opencode-session`
(`400 MissingSessionID`) because it cannot route them efficiently. pi-ai's
built-in `opencode-go` provider adds that header itself, but only while the
route is served straight from the installed catalog: a route that declares
`api` — required as soon as its `models` list adds model ids the installed
catalog does not describe — is built from a bare protocol implementation and
loses the wrapper.

This plugin listens to the `llm-pi-ai/request-headers` waterfall and sets the
header from the exact prepared call, so every conversation keeps its own
session id.

## Behavior

- Applies to every route whose resolved model `baseURL` contains `opencode.ai`.
- Uses `request.sessionId`; auxiliary calls without one get
  `dsh-aux-<provider>` so they stay routable instead of failing.
- Overrides a static `x-opencode-session` configured on the route.
- Runs synchronously and only touches the request-owned `Headers` object.

## Limits

- Depends on the `llm-pi-ai/request-headers` waterfall, so only the pi-ai
  adapter's inference calls are covered; model discovery is not.
- A route using an API other than `anthropic-messages` on the same host would
  also receive the header; the gateway ignores it there.
