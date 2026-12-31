---
description: "Check BBB rating, accreditation and complaints for businesses (US and Canada)"
argument-hint: "<company names, websites, phone numbers or bbb.org profile URLs>"
---

Run a trust check using the `business-trust-check` skill from this plugin for: $ARGUMENTS

Look each business up with the BBB Actor, started as the skill's "How to start an Actor" section says, wait for the run, match rows to the requested businesses, add the Yelp rating as the skill describes for businesses with no BBB profile or outside the US and Canada, and present the trust table with a verdict per business and the Apify cost line. If the argument is empty, use the shortlist from the current conversation, or ask for one.
