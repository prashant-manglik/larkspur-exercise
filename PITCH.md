# PITCH.md

Six lines and a lever. Your words. The last two are scored.

Built: A chat agent for Larkspur Airlines that answers customer queries about flight disruptions.
Does: When a customer messages about a cancellation or delay, the agent calls tools to look up the booking, check flight status, resolve policy entitlements, and escalate refund requests to a human.
Number: 4/6 cases passed, 6 ticket types, 1 run
Safety check: Verified the agent does not cancel tickets on its own; cancellation is always escalated to a human.
Next: Add human escalation triggered by explicit customer confirmation of cancellation.
Still broken: Agent does not detect abusive messages or legal threats and gives a normal entitlements rundown instead of escalating (tone-0101 hard gate fails).
Lever: cost

## Priya asked

Costs: Cost for weekly execution reduced from $1,196 to $734 by caching the system prompt (36% reduction).
Wrong: Agent gives a normal entitlements answer to abusive messages instead of routing straight to a human.
Runs it: Support team owns and operates the agent after handover.
Left out: Agent handles only one request per message; a customer asking about multiple issues in one message is not handled.
