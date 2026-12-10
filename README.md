# dsh-opencode-go-header

A DeepSeek Harness plugin that adds the `x-opencode-session` header to OpenCode Go inference requests.

## Why

The OpenCode Go gateway rejects requests without `x-opencode-session`
(`400 MissingSessionID`) because it cannot route them efficiently. pi-ai's
built-in `opencode-go` provider adds that header itself, but only while the
route is served straight from the installed catalog. A route that declares
`api` — required as soon as its `models` list adds model ids the installed
catalog does not describe — is built from a bare protocol implementation and
loses that wrapper.

This plugin listens to the `llm-pi-ai/request-headers` waterfall and sets the
header from the exact prepared call, so every conversation keeps its own
session id.

## Install

The bundle is a plain ES module with no build step.

- **From npm**:

  ```text
  dsh-opencode-go-header
  ```

- **From this repository** (network install, always the latest commit):

  ```text
  github:zlipeng/dsh-opencode-go-header
  ```

In DSH, use **Plugins** > **Add plugin** with that spec, or install it through
`plugin_manager` `install_bundle` with the same spec as `target`. A local
checkout works the same way by pointing at its directory.

A restart of the DSH host loads the new JavaScript generation.

## Route configuration

The plugin only supplies the header; the route still has to describe the
protocol and endpoint of any model the installed catalog does not know:

```yaml
providers:
  opencode-go:
    api: anthropic-messages
    baseURL: https://opencode.ai/inference/go
    apiKeyEnv: OPENCODE_GO_API_KEY
    models:
      - id: minimax-m4
        name: MiniMax-M4
        contextWindow: 1000000
        maxTokens: 262144
        input: [text, image]
        reasoningEfforts:
          'off':
          low: low
          medium: medium
          high: high
          xhigh: xhigh
          max: max
```

A static `x-opencode-session` on the route is unnecessary once this plugin is
active: the plugin overrides it with the real per-conversation id.

## Behavior

- Applies to every route whose resolved model `baseURL` contains `opencode.ai`.
- Uses `request.sessionId`; auxiliary calls without one get
  `dsh-aux-<provider>` so they stay routable instead of failing.
- Overrides a static `x-opencode-session` configured on the route.
- Runs synchronously and only touches the request-owned `Headers` object, as the
  waterfall requires; it registers through `ctx.on` so unload removes it.

## Display metadata

`locale/en.json` and `locale/zh.json` provide the title and description shown in
**Plugins**; `icon.svg` is the row artwork.

## Test

```sh
npm test
```

The suite exercises the waterfall listener directly: session id injection,
override of a static header, the auxiliary fallback, the host filter, and
that `next()`'s return value is passed through.

## Publishing

`.github/workflows/publish.yml` publishes on every `v*` tag push through npm
[trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC), so no
npm token is stored in the repository:

1. On npmjs.com, configure a trusted publisher for this package: repository
   `zlipeng/dsh-opencode-go-header`, workflow `publish.yml`.
2. Bump `version` in `package.json`.
3. Push the matching tag, e.g. `git tag v0.1.2 && git push origin v0.1.2`.

The workflow fails when the tag does not match the package version, and runs
`npm test` before `npm publish --provenance`. Provenance requires the public
GitHub repository and the `id-token: write` permission the workflow declares.

## Limits

- Depends on the `llm-pi-ai/request-headers` waterfall, so only pi-ai adapter
  inference calls are covered; model discovery is not.
- A route on `opencode.ai` using a protocol other than `anthropic-messages` also
  receives the header; the gateway ignores it there.

## License

MIT
