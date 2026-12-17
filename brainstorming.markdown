# Brainstorming

Andrew's notes on where this app could go. These are ideas, not decisions or specs.

## The interface comes first, the chat second

Humans don't need to look at the code when bots write it so quickly, so well and with so few bugs. But a chatbot isn't the best way for humans to understand a code base either. Someone who already knows the domain still has to ask the bot a question just to get an answer, which is like a round trip to a database for no reason.

Instead, there should be an interface that humans can fully understand, look through and start doing work in:

- adjusting current features
- adding features
- adjusting the domain understanding
- and so on

Either the bot understands that interface itself, or the interface deterministically converts to something a bot fully understands.

After that, the bot can start a chat session with the user about the work. For example:

> You said you wanted to add this feature. That would have X, Y and Z side effects, issues or ambiguities that I need resolved before I create a GitHub issue for it.

Chat still has a purpose. It's just not the entry point, or the main way a user understands the code base.

---

## Understand the domain before changing the app

When software developers go into an app, they can often just change the code directly, because they understand technical solutions and can sometimes catch bugs. But this often has side effects or causes bigger issues. A developer who wants to contribute to a project or fix a bug first has to understand the domain, the business use case, etc.

This dovetails with the first idea. Before AI, doing anything with an app took both a technical background and an understanding of the domain. With AI, both might still matter. The technical knowledge you need just isn't necessarily coding; it's more like architecture, infrastructure and design decisions.

So the domain visualizer, whatever form this interface takes, should assume that the user is technical, but that they primarily need to understand the domain before they can have a meaningful chat with the bot. That's already true today, and skipping it already causes issues. Lean into that.

What the interface should be:

- **Meaningful to technical users**, and possibly understandable, at least in brief, to business users.
- **Open to vibe coders**, so they can build themselves, while letting technical users thrive and nuance things better.
- **1:1 with the code, and bounded by it**, so that it's meaningful and not an arbitrary or inaccurate image.
