## Models

Implement `Model` for a provider. The method receives the current messages and returns the assistant text.

```rust
use rumenx_chatbot::{Error, Message, Model};

struct StaticReply;

impl Model for StaticReply {
    fn complete(&self, _messages: &[Message]) -> Result<String, Error> {
        Ok("Hi.".into())
    }
}
```

### Built-in models

`EchoModel` returns the latest user message. It is useful in tests.

`ScriptedModel` returns an exact reply for an exact user prompt. A prompt that is not in the list returns `UnknownPrompt`.

```rust
use rumenx_chatbot::ScriptedModel;

let model = ScriptedModel::new(vec![("Hello".into(), "Hi.".into())]).unwrap();
```

### A request body you send yourself

`openai_chat_body` builds JSON with `model` and `messages`. The roles are `system`, `user`, and `assistant`. Post it with your own HTTP client and API key.

```rust
let body = rumenx_chatbot::openai_chat_body("gpt-test", conversation.messages()).unwrap();
```

A blank model name or an empty message list is rejected.
