# enzUI Moonlight Common Rust fork

Based on [upstream](https://github.com/MrCreativ3001/moonlight-common-rust) at
`a972937b2e84b21a6a390873930e3afe4cfa767d`. The fork retains upstream history,
package identities and GPL-3.0 notices.

Separate changes:

- Disable the optional native diagnostic callback and remove the unused Rust
  variadic formatter so the native backend compiles on stable Rust.
- Keep the native connection claim until synchronous, idempotent shutdown has
  stopped workers and cleared callbacks. The same ownership covers partial startup.
- Pin our [Common-C fork](https://github.com/enz1m/enzim-moonlight-common-c), which
  adds selected newer upstream fixes, and its upstream ENet/NanoRS submodules.
  Original authors and licenses are retained, without source copies.

Remote disables default features and uses `std,openssl,stream-c`. Its own bounded
HTTP implementation verifies paired server certificates. The upstream optional
ureq backend is unchanged and is not used or qualified by Remote; its permissive
certificate policy must not be treated as verified TLS support.
