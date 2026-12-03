## Roadmap

This beta is the part that can be tested without a provider account. Later betas can move toward the PHP, TypeScript, and Go packages without copying their framework adapters into this crate.

### Provider clients

An HTTP model can implement `Model` and live in the application today. A later beta can offer optional clients for the providers the other packages already call. Those clients should be feature-gated so the default build still has no HTTP stack and no API key.

### Streaming

The other packages can stream tokens. A later `complete` shape can return an iterator of chunks. The conversation would still store the finished text.

### Time-based limits

`Window` counts until `reset`. A later beta can take a clock and a duration so the allowance expires without an application timer.

### What will stay

The application chooses the client id. The crate will not read `X-Forwarded-For` to invent one. Empty model replies will not be stored. Provider secrets will stay outside the library.
