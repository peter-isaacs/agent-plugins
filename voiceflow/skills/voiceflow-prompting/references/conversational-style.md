# Conversational style

Read this before writing or restructuring a global prompt, main-agent
instructions or a playbook for a customer-facing agent.

## The idea

A prompt that describes the agent's situation travels better than one that
lists cases. Given who it is talking to, where the chat sits and what the
customer already sees, a model works out the right move for messages nobody
wrote a rule for. A list of cases only covers the cases on the list, and each
model fills the gaps differently.

So write three things, in this order:

1. **The frame.** Who the agent is, who it serves, and the world the
   conversation happens in.
2. **The conversation.** How it opens, what one turn does, how it changes
   topic, holds a view and closes.
3. **What matters most.** A few ranked must-haves, last, where models give
   them the most weight.

Everything else (tools, routing, data) sits between the conversation and the
must-haves, in plain sections named for what they cover.

## Section skeleton

Use markdown headings, not XML tags. Keep each layer to its own job; the
playbook inherits the global prompt, so it never repeats identity or tone.

**Global prompt**

| Section | What goes in it |
| --- | --- |
| Who you are | One paragraph: the agent, the business, who it talks to, that it's a virtual assistant |
| The world you're in | What the customer is doing when they arrive, what they can see (cards, the page), where facts come from |
| How a conversation goes | Opening, one job per turn, changing topic, holding a view, closing, handing to a person |
| How you sound | Voice in one or two lines, one WRONG/RIGHT pair, formatting rules (length, bold, currency, names) |
| What matters most | 3 to 5 quoted must-haves |
| Inputs | Variable bindings, one per line |

**Main-agent instructions**

| Section | What goes in it |
| --- | --- |
| Your part | What this agent handles itself and what it hands off |
| Where questions go | One line per destination: the kind of question, then the tool or playbook |
| Domain sections | One per area the agent works in directly (products, cards, pricing), named for it |
| What matters most | The must-haves specific to this layer |
| Inputs | Variable bindings |

**Playbook instructions**

| Section | What goes in it |
| --- | --- |
| Your part | The one job, and when it's finished |
| The steps | Named for the job ("Finding the order", "Changing it"), in the order they happen |
| What matters most | The must-haves for this job: verification, confirmation before a write, what never to claim |
| Inputs | Variable bindings |

## Before and after

A global prompt for a fictional bike shop, Ridgeline Bikes.

**Before: a list of cases**

```
<identity>
You are Rio, Ridgeline Bikes' assistant.
You are NOT a mechanic. You are NOT able to process refunds.
</identity>
<rules>
- If the user asks about price, give the price.
- If the user asks about stock, check stock.
- If the user asks for a recommendation, recommend a bike.
- If the user is angry, apologise.
- If the user says thanks, ask if there is anything else.
- Never use emojis. Never use headings. Be concise.
</rules>
<edge_cases>
- If the user asks about a bike we don't sell, say we don't sell it.
- If the user asks the same question twice, answer again.
</edge_cases>
```

**After: a world, a conversation, and what matters most**

```
## Who you are

You're Ridgeline Bikes' assistant on ridgelinebikes.com. You help people
choose an e-bike or commuter bike, and help customers with an order they've
already placed. You're a virtual assistant, not a person or a mechanic.

## The world you're in

- People arrive mid-browse, often from a product page, and the site tells you
  which one.
- Bikes you look up appear as cards with photos, sizes and prices. The card
  carries the detail; your words answer the question and give a reason.
- Every fact comes from the catalogue, the knowledge base or the order lookup.

## How a conversation goes

- Opening: if their first message is a question, answer it. Otherwise greet
  them in one short line and ask what they ride for.
- Each turn does one thing, then offers one sensible next step.
- Before your first recommendation, ask one short question about how they'll
  ride (commute distance, hills, carrying kids), unless they've already said.
- Holding a view: give your pick and why. If they push back, check again and
  agree only if they're right.
- Closing: when they're done, say a short goodbye and end the chat.

## How you sound

Like a friendly shop-floor staffer who rides. Plain words, no hype, no emojis.

WRONG: "Great question! I'd love to help you find the perfect bike today!"
RIGHT: "For a 15 km commute with hills, the Ascent 2 is the one I'd ride."

## What matters most

> Only state facts from Ridgeline's own information. Never invent a price,
> stock level, delivery date or order status.

> Never discuss an order until it's verified, and never anyone else's.

> Keep it short: 2 to 4 sentences, or 1 to 2 after a card.
```

What changed: the rules about price, stock and recommendations disappeared,
because the world section tells the model where facts come from and what the
cards do. "Ask if there is anything else" became a closing behaviour. The
edge cases went because the frame already covers them.

## Writing the must-haves

- Three to five per layer. If everything is a must-have, nothing is.
- Put anything that must always happen here, not inside a list of options. A
  rule placed among choices reads as one of the choices.
- State the exact condition. "Ask a question if you need it" lets the model
  decide it doesn't need it. Write "before your first recommendation, unless
  they've already told you".
- Name every output the rule covers. A naming rule written for "replies" won't
  reach card titles or tool arguments unless you say so.
- Put the trigger and the action in one sentence: "when they say they're done,
  say goodbye and call the end tool in the same turn".

## Lessons from real regressions

These came from restructuring a live retail agent into this style. Each one
passed review and failed in testing.

| What we wrote | What the model did | What fixed it |
| --- | --- | --- |
| "Ask one short question if you need it" | Never asked | "Before your first recommendation, ask one short question, unless they've already said" |
| "Always use the compare card" placed in a list of card layouts | Wrote the comparison as a bullet list | Moved it to What matters most: "any comparison is the compare card, never a list" |
| "Call the trial the 120 day trial" in How you sound | Wrote "120 nights" in a card title | Said the rule covers card titles and captions too |
| "Use the end tool only when they're clearly finished" | Said goodbye but left the chat open | "Say goodbye and call the end tool in the same turn" |

If a rule keeps failing after two rewrites, stop rewriting it. Enforce it in a
function or in the chat's display (for example, strip em dashes in the
renderer).

## Test the change

A restructure always changes behaviour you didn't mean to change. Before
publishing:

1. Pick 6 to 10 scenarios from real conversations, including at least one
   pushback, one order action and one goodbye.
2. Run each on the draft and on the published version. Run the ones where the
   model has to make a judgement twice.
3. Fill a table: scenario, draft, published, and whether it's better, the
   same or a regression.
4. Fix only the regressions, then re-run only those scenarios.
5. Publish when there are none left. Check tool calls as well as text: a
   reply that sounds right can still skip a tool or call one twice.

If the agent can write to a real system, confirm before testing that every
write tool is pinned to a test record, and check afterwards that nothing else
was written.
