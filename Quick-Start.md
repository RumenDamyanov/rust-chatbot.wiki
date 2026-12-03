## Quick start

```rust
use rumenx_chatbot::{Conversation, EchoModel, Limits};

let mut conversation = Conversation::new(Some("Be brief."), Limits::default(), 8).unwrap();
let reply = conversation.ask(&EchoModel, "Hello").unwrap();
```

`reply` is `Hello`. The stored messages are the system text, the user message, and the assistant reply.

`max_turns` is the number of user and assistant messages kept after the system message. After a successful reply, older turns are dropped. A blank reply is not stored, and the user message for that attempt is removed.
