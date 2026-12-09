---
"@cloudflare/config": minor
"@cloudflare/dev-helpers": minor
"@cloudflare/workers-utils": minor
"miniflare": minor
"wrangler": minor
---

Support `remote: true` on `oidc_tokens` bindings in local development

There's no local OIDC token signer, so an `oidc_tokens` binding wasn't available in `wrangler dev`, and `remote: true` was a configuration error. With `remote: true`, `getToken()` now goes to a remote dev session of the deployed Worker, which signs real tokens:

```jsonc
"oidc_tokens": [{ "binding": "AWS_TOKEN", "audience": "sts.amazonaws.com", "remote": true }]
```

The tokens' subject is `worker:<script tag>:dev`, never the deployed Worker's `worker:<script tag>`. A cloud accepts them only if its trust policy names the dev subject, so add it to a role you use for development. The Worker must already be deployed: the session names it by its script tag.
