---
name: listen-once
description: Capture a single voice input and respond in text only - use for dictation, speech-to-text, transcribe what I say, one-time microphone listen, or STT without spoken reply
---

# Listen Once

Single-shot voice capture: records one spoken input via microphone, transcribes it, and responds in text only. No voice reply, no follow-up listen.

## When to Use

- User says "listen to me", "dictate", "transcribe what I say", or "use microphone"
- One-time speech-to-text capture is needed
- Text response is preferred over voice response

## Implementation

Call `mcp__voicemode__converse` once with these parameters:

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `message` | `"Listening..."` | Brief notification |
| `wait_for_response` | `true` | Capture voice input |
| `skip_tts` | `true` | Suppress spoken output |
| `listen_duration_max` | `30` | Timeout in seconds |

## Example

User invokes `/listen-once`

```
mcp__voicemode__converse(
  message="Listening...",
  wait_for_response=true,
  skip_tts=true,
  listen_duration_max=30
)
```

Tool returns: `"Voice response: What's the weather like today?"`

You respond in text: "I heard you ask about the weather. [Then answer normally in chat text]"

## Constraints

| Rule | Why |
|------|-----|
| Call converse exactly once | This is single-shot, not a conversation loop |
| Respond in text only | Set `skip_tts=true`; never speak the response aloud |
| Do not listen again after responding | Skill ends after the first transcription |
| Keep the pre-listen message brief | Long messages delay the actual listening |
