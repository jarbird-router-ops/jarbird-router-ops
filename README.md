# Jarbird

We build an OpenRouter-compatible router for Chat Completions. Our examples let you check a client and compare costs without an API key.

## What happens when a prompt cache goes cold?

[Open the prompt caching calculator](https://elevenyellow.github.io/openrouter-vs-jarbird-live/prompt-caching.html) and select **Jarbird misses**. In the example, the lower input rate loses its advantage when each call writes the prefix again. Change the number of reads to find the break-even point for your workload. The calculator uses a dated price snapshot.

## Check a client before switching

The [OpenRouter migration guide](https://elevenyellow.github.io/openrouter-vs-jarbird-live/openrouter-migration.html) has local checks for LiteLLM, the Vercel AI SDK, OpenCode and Inspect AI. For a real comparison, match the model and task, then compare the total cost of every attempt on each service.

[Current prices](https://jarbird.com/pricing/?utm_source=github&utm_medium=profile&utm_campaign=d3tools) | [API guide](https://jarbird.com/docs/?utm_source=github&utm_medium=profile&utm_campaign=d3tools) | [Relay privacy](https://jarbird.com/safety/)

Live calls can incur charges. Ordinary relays can see and may log prompts and replies. Use public test data.
