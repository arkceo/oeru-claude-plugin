# Oeru for Claude

Claude plans. Oeru finishes it. Oeru gets real-world jobs done in Malaysia by verified people. Tell Claude what you need in your own words. Claude plans it with Oeru: each step's service, the Worker who does it, the price in ringgit and the time, with one total. You book and pay on oeru.com, or on Oeru's card in Claude, with your own press. Claude never books or pays for you.

## What is in this plugin

- **The Oeru connector** (`.mcp.json`): Oeru's remote MCP server at `https://oeru.com/api/mcp`. It is the same server as the Oeru connector at https://oeru.com/connect, so if you have both you see one set of tools.
- **The skill `oeru-get-it-done`**: tells Claude when to use Oeru and how to plan an ask well (pass your own words, name the thing in every part, keep your timing, never say it booked or paid).
- **The command `/oeru`**: type `/oeru get my car washed on Saturday` to start a plan.

## Setup

1. Install the plugin. In Claude Code:

   ```
   /plugin marketplace add arkceo/oeru-claude-plugin
   /plugin install oeru@oeru
   ```

   In Claude Cowork or claude.ai, find Oeru in the directory and select Install.
2. On the first Oeru call, Claude opens Oeru's sign-in page. Sign in or register on oeru.com and allow Claude to read and plan for you (OAuth 2.0). You can revoke this at any time on oeru.com.
3. To book with a card, link it and set its limits on oeru.com.

You need an Oeru account. Jobs are in Malaysia only: Kuala Lumpur, Petaling Jaya, Subang Jaya and Shah Alam first.

## What Oeru does

From gig work to professional work, across nine directories:

- Transport & Vehicles: take the car for its Puspakom inspection, change a flat battery where it's parked, move a sofa
- Learning & Leisure: decorate for a birthday or a kenduri, film a wedding, makeup and hair at home
- Money & Insurance: file Form C company tax, an annual accounts audit, an SST return, an appeal on a tax assessment
- Law & Government: SSM annual return, a letter of demand, a tenancy agreement, a trademark application, a will
- Business Services: set up a POS system, service a generator, shred office documents, train your safety committee
- Food & Shopping: a wet market run, a rose bouquet, a festive hamper, a cake taken to the venue upright
- Health & Care: walk the dog, pet-sit at home, take a pet to the vet and back
- Land & Building: cut the grass, check the roof, a gutter inspection
- Home & Repairs: service an aircon, unclog a sink, install a water heater, deep clean before you move

When a job or an area is not open yet, Oeru tells you plainly.

## Examples

- "Get my car washed in Petaling Jaya on Saturday morning."
- "Take my car to Puspakom, then wash the car."
- "We're moving house in Kuala Lumpur on the 20th."
- "My aircon is not cold, can someone come tomorrow?"
- "Service the aircons in our office next week."

## What the plugin sends and fetches

The plugin runs no local program. It connects Claude to `https://oeru.com/api/mcp` only. When Claude calls an Oeru tool, it sends what the tool needs: your ask in your own words, your area and timing, and the ids of jobs, steps and Workers. Oeru never asks Claude for your exact address or photos; you add those on oeru.com. Nothing is read from Claude's memory, chat history or files.

## Privacy

Fortifi Sdn Bhd runs Oeru and is the data user under Malaysia's Personal Data Protection Act. The Privacy Notice at https://oeru.com/en/legal/privacy says what Oeru collects, why, how long it keeps it and who it shares it with. Terms: https://oeru.com/en/legal/terms.

## Support

Email support@oeru.com. To report a security concern, write to the same address with "Security" in the subject.

## Troubleshooting

- **Claude does not call Oeru:** ask "Ask Oeru to ..." or use `/oeru`, and check that the Oeru connector is on in this chat.
- **Sign-in loops or fails:** sign out of oeru.com, then call an Oeru tool again to start a fresh sign-in.
- **A part of your ask is left out:** Oeru says so when it does not offer that service yet. Tell support@oeru.com what you asked for.
