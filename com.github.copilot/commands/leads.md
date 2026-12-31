---
description: "Find local business leads for a niche and place (Google Maps, niche lists with emails, Yellow Pages, Gelbe Seiten, Yelp)"
argument-hint: "<niche> in <city or region> [count] [with emails]"
---

Build a lead list using the `find-business-leads` skill from this plugin for: $ARGUMENTS

Work out the niche, place, count (default 20) and whether emails are wanted, route to the right Apify Actor (the dentist, contractor, car dealer, law firm, real estate or restaurant Actor for its niche, Google Maps for everything else or when emails are not needed; Yellow Pages, Gelbe Seiten or Yelp as a second source), estimate the cost and ask first when it is above USD 0.50, run it as the skill's "How to start an Actor" section says, wait for every run to finish, read the dataset and the summary record, deduplicate, and present one table plus the Apify cost line. When every row must have a phone number or a website, order 5 more rows than asked from Google Maps or the restaurant Actor (a quarter more for lists over 20), because Google lists some places without one, and show only the rows that have it. If no niche or place was given, ask for them.
