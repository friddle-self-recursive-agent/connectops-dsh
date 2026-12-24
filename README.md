# DSH ConnectOps

Cored reads this declaration at build time. The model-list operation reads
the model catalogue for a bound Provider over HTTPS. It never starts a
conversation. Keep account endpoints and credentials in the deployment.

## Binding

Use a global Provider with the full ConnectorOps reference from
`connector.yaml`, `spec.kind: llm`, `spec.auth.scheme: bearer` and a
`spec.auth.secret.source` reference to the secret store. Set
`spec.config.baseUrl` to the account's HTTPS API root. Select a
`defaultModel` from the returned models. The executable adapter for
`openai-models-v1` ships with cored. No service or secret is bundled.

## Operations

- `status` reads the local binding, revision and last health observation.
- `model-list` performs a bounded GET on the API root's `/models` path
  without redirects. Results contain filtered model IDs and a reason.
  Catalogue access does not imply a successful inference or available quota.

Changes must be reviewed and pinned by commit in cored. To update the
offline snapshot, run `go generate ./internal/modelprovider` there.
