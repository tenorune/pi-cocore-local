# pi-cocore-local

A [pi](https://pi.dev) provider that talks to your own machine's cocore/MLX
engines through the local [cocore-local-gateway](https://github.com/tenorune/cocore-local-gateway),
instead of the cocore.dev network. No API key — it points at
`http://127.0.0.1:1234/v1` (override with `COCORE_LOCAL_BASE_URL`).

## Install

```bash
git clone <this-repo>
pi install ./pi-cocore-local   # or the path wherever you cloned it
```

Requires the cocore-local gateway to be running.

## Attribution

Derived from [`github.com/willnewby/pi-cocore`](https://github.com/willnewby/pi-cocore)
(MIT). The network-provider, API-key, and tool-call-handling logic originate there;
this variant repoints it at the local gateway and removes the network/auth path.
See `LICENSE`.
