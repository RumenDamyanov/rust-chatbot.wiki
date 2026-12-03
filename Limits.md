## Limits

`Limits::max_chars` rejects a user message that is longer than that many characters. The default is 4,000. Zero is rejected when the conversation is created.

`block` stores a phrase in lowercase. A user message that contains it, in any case, returns `Blocked` and is not stored.

```rust
conversation.block("secret").unwrap();
```

`Window` counts messages for a client id you choose.

```rust
let mut window = rumenx_chatbot::Window::new(20).unwrap();
window.allow("ada").unwrap();
```

The next call after the allowance returns `RateLimited`. `reset` starts the counts again. This beta does not expire a window by time. Call `reset` from your own timer if you want that.
