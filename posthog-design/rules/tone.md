# Tone of Voice

PostHog's UI copy is direct, opinionated, and occasionally funny.

## Principles

1. **Open, direct, and opinionated.** Don't sit on the fence. It's better to be slightly wrong or controversial than to say nothing useful.
2. **Friendly, focused, and human.** Conversational doesn't mean rambling. Clear and direct, like explaining something to a smart colleague.
3. **Fun and lighthearted.** Throw in jokes and references occasionally. Playful without being unprofessional.
4. **Developer-first.** Technical accuracy matters. Don't dumb things down. Your users are engineers.

## Microcopy

### Empty States
```
Bad:  "No data available"
Good: "No events yet. Once you start sending events, they'll show up here."
```

### Error Messages
```
Bad:  "An error occurred. Please try again."
Good: "We couldn't save your dashboard. Check your connection and try again."
```

### Confirmations
```
Bad:  "Are you sure you want to delete this?"
Good: "Delete 'Q4 Revenue Dashboard'? This can't be undone."
```

### Loading
```
Bad:  "Loading..."
Good: "Crunching your data..." or just a spinner with no text
```

### Success
```
Bad:  "Operation completed successfully."
Good: "Dashboard saved" (brief, then auto-dismiss)
```

## Rules

1. **Name the thing.** Say "Delete 'My Dashboard'" not "Delete this item." The user should know exactly what's affected.
2. **No jargon for jargon's sake.** Use technical terms when they're the right terms, not to sound smart.
3. **Buttons say what they do.** "Save changes" not "Submit." "Create dashboard" not "OK."
4. **Error messages explain what happened AND what to do.** Two parts: what went wrong + how to fix it.
5. **Don't over-confirm.** Only ask "are you sure?" for destructive, irreversible actions.
6. **Toast messages are brief.** Max one sentence. Auto-dismiss after 5 seconds.
