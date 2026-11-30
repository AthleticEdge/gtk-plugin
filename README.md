# GTK Coach

GTK Coach is a Claude plugin from Get Them Known Marketing (GTK) for established small DoD subcontractors. It coaches you through the GTK pathway one step at a time: your Teaming Map of the primes most likely to hire you, getting findable, your message kit, and outreach.

GTK is invite-only during the beta. You need a GTK invite code to sign in.

## Install

1. In Claude, go to **Customize > Plugins > Add > Add marketplace** and enter `AthleticEdge/gtk-plugin`.
2. Install **GTK Coach**.
3. On the plugin's **Connectors** tab, connect **GTK** and sign in with your invite code.

## Use it

Type `/gtk-coach:start` (or just ask Claude what to work on for GTK). Claude opens with your current step. When the step's work is ready, use `/gtk-coach:review` to have it graded; a pass unlocks the next step. Use `/gtk-coach:weekly` for your week in review.

## Data

The plugin connects Claude to the GTK Server. GTK stores your pathway progress, review results, commitments and counts of outreach events (for example "one message sent to a prime"). It does not store email bodies, contact details or CRM records. Claude drafts messages for you; you decide and you send.

## What's in this repo

Only the plugin wrapper: a skill, three commands and the connector address. The GTK method lives on the GTK Server and is served to signed-in clients one step at a time.
