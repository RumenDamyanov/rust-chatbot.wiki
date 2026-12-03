## rumenx-chatbot

`rumenx-chatbot` keeps a conversation and asks a model for the next reply. The model is a trait. This beta does not call OpenAI, Anthropic, or any other provider.

Repository: [RumenDamyanov/rust-chatbot](https://github.com/RumenDamyanov/rust-chatbot)

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Models](Models)
- [Limits](Limits)
- [Roadmap](Roadmap)
- [Development](Development)

### How this crate differs

- [php-chatbot](https://github.com/RumenDamyanov/php-chatbot), [npm-chatbot](https://github.com/RumenDamyanov/npm-chatbot), and [go-chatbot](https://github.com/RumenDamyanov/go-chatbot) include provider HTTP clients. This beta does not.
- There is no streaming, database, or framework adapter.
- The allowance is a count until you reset it. The other packages use a clock.
- You pass the client id. The crate does not read forwarded IP headers.

The other Rust crates include [rust-geolocation](https://github.com/RumenDamyanov/rust-geolocation), [rust-seo](https://github.com/RumenDamyanov/rust-seo), and [rust-sitemap](https://github.com/RumenDamyanov/rust-sitemap). Each has its own API.
