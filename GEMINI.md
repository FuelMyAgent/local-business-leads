# Local Business Leads: Google Maps, Yellow Pages & BBB

This extension builds local business lead lists from Google Maps, Yellow Pages (USA, Canada, Australia), Gelbe Seiten, Yelp, BBB and niche sources for dentists, contractors, car dealers, law firms, real estate and restaurants with FuelMyAgent's Actors on Apify. The full instructions live in the extension's skills. The extension brings the `business-leads` MCP server, which gives each Actor its own tool; another connected Apify server that offers `call-actor` works too, as each skill's "How to start an Actor" section says. Activate the matching skill before you start any Actor:

- `find-business-leads`: any niche and place, routed to the right source for the niche and country.
- `lead-list-cleanup`: merging, deduplicating, email validation and CSV export.
- `business-trust-check`: BBB rating, accreditation and complaints for a shortlist, with Yelp ratings where BBB has no profile.
- `leads-cost-estimate`: the Apify cost of a list before running it.

Every Actor run, through its own tool or `call-actor`, is a paid run on the user's own Apify account. Follow the skill's cost rules: estimate from the price table in its references, ask before large batches, and never quote a cost from a run's usage figures. Wait for each run to finish, account for every requested item, and never invent a result.

If the listing tools are missing, the server is not signed in yet: ask the user to run `/mcp auth business-leads` and approve Apify's sign-in page in the browser.

Commands: `/bbb-check`, `/leads-report`, `/leads`. Subagent for unattended runs that leave a report on disk: `lead-list-builder`.
