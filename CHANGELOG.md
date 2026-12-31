# Changelog

## 1.3.7 (2026-12-31)

- Works with one shared Apify connector. In the Claude app (chat and Cowork) you add the FuelMyAgent connector once, `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`, and sign in to Apify; on a Team or Enterprise plan an owner adds it once for the organization and each member presses Connect. That one connector serves every FuelMyAgent plugin, and Apify's own connector can stay on beside it. The README's set-up step says how. In Claude Code and the other apps nothing changes: the plugin brings its Apify server as before.
- Every skill has a new section, "How to start an Actor": it starts each Actor with the Actor's own tool where the plugin's server is connected, and otherwise with `call-actor` on any connected Apify connector. The texts no longer depend on one named server or on the plugin's Connectors tab.
- The skills tell your AI to use only this plugin's Actors: never to search the Apify Store for another Actor and never to run another publisher's Actor, even when a connector's own instructions say to search the Store first. When no connected tool can start an Actor, they give you the FuelMyAgent connector link.
- A run started with `call-actor` gets a spending limit (`maxTotalChargeUsd`): its estimate plus the price of two more results. With an Actor's own tool, the input fields that cap the work are always sent.
- When Apify refuses a spending limit below an Actor's lowest allowed one, the skill starts the run once more at that limit. A run that returned everything asked for is complete, even when it says it stopped at the maximum charge limit. The reason why a run's own usage figures are never quoted as its cost now holds for every account.
- Each run is started once. A skill reads a run that has started with `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, and never starts the Actor again to read, wait for or check it. Several inputs still mean several runs, and a failed run may be tried once more.
- Skill descriptions also match "use Apify" and "with Apify".

## 1.3.6 (2026-12-29)

- Car dealer leads: the start fee fell from about USD 0.013 to USD 0.006 per run, because the Actor needs less memory since 2026-12-28. The price table and the README use the new fee. A list of 25 dealers still costs about USD 1.26.
- Every other price was read again on Apify on 2026-12-29 and has not changed.

## 1.3.5 (2026-12-29)

- Lists where every business must have a phone number or a website now come back complete more often. Google Maps lists some places without one, so the plugin orders 5 places more than you asked for (a quarter more for lists over 20), shows only the ones that have it, and says how many had none. Before, "5 coffee shops with phone numbers" could end with 3.
- This holds for Google Maps and the restaurant Actor. The lead Actors with emails, which cost more per row, get no extra rows. A cost estimate asked for in advance counts the extra rows.
- The README shows the full demo video at the top.

## 1.3.4 (2026-12-28)

- The README and every skill now say who is paid: the author of this plugin publishes the paid Actors on Apify and is paid for every run.
- Hermes Agent: the README installs the plugin by its catalog name, which gives you the version reviewed for the Hermes catalog.

## 1.3.3 (2026-12-25)

- Contractor leads: small lists can now run on a small budget. The Actor's smallest accepted charge limit fell from USD 1.00 to USD 0.05005, and the plugin sets the limit from the size of the list. Before, a list of 20 or more leads could stop one lead short, because the limit left no room for the start fee.
- Contractor leads: the emails are found on the contractor's website, and only their domain is checked. The earlier text promised a mailbox check, but Apify's servers cannot connect to mail servers, so no mailbox was ever confirmed. The new status `mx_only` means that the domain has a mail server. An email whose domain cannot receive mail is now marked as such.
- Contractor leads: the default run limit is 5 minutes, not 20. The plugin asks for more time above about 100 leads.

## 1.3.2 (2026-12-23)

- Every FuelMyAgent plugin now installs from one marketplace, `FuelMyAgent/fuelmyagent`. In Claude Code it takes one command: `claude plugin install local-business-leads --marketplace FuelMyAgent/fuelmyagent`. The README has the new steps for the Claude app (a link opens it with the marketplace filled in), Codex, GitHub Copilot CLI, Factory Droid and Augment too. A plugin installed as `local-business-leads@imzlab-local-leads` keeps working and updating. To switch, first run `claude plugin marketplace remove imzlab-local-leads`, which removes that copy, and then the new command. The server may ask you to sign in to Apify again.
- The skills, the agent and the manifests now name FuelMyAgent as the publisher everywhere.
- Corrected install commands in the README: Grok Build needs `--trust` and installs nothing without it, Qwen Code no longer asks you to pick the plugin from a list, and Factory Droid gets the marketplace name it knows. Hermes Agent now installs and enables the plugin with one command.

## 1.3.1 (2026-12-17)

- The repository moved to the FuelMyAgent organization: https://github.com/FuelMyAgent/local-business-leads. GitHub redirects the old afzalbuilds address, so existing installs and clones keep working. The install commands in the README now use `FuelMyAgent/local-business-leads`. The marketplace name is unchanged, so the install id is still `local-business-leads@imzlab-local-leads`.
- The author and contact in every manifest are now FuelMyAgent, info@fuelmyagent.com and https://fuelmyagent.com, and the privacy, terms and support links point to fuelmyagent.com.

## 1.3.0 (2026-12-11)

- Added six sources: Yellow Pages Australia, Gelbe Seiten (Germany), Yelp, and niche lead lists with emails for car dealerships, law firms and real estate agents and brokers.
- The trust check adds the Yelp rating, review count and claimed flag where BBB has no profile or does not cover the country.
- Checked every Actor's inputs, limits and prices against its live Apify listing. Google Maps no longer has a 20-place cap on free plans and takes several cities per run; the contractor Actor takes up to 50 cities per run and reports four email statuses; the BBB start fee is USD 0.005 and name lookups send an empty `location`; Yellow Pages Canada returns no emails.
- Routing shows what each niche source costs against a plain Google Maps list and what the difference buys.
- Skills now point at shared reference files with explicit relative paths.
- If the plugin was connected before this version, disconnect and reconnect the `business-leads` server once so the new tools appear.

## 1.2.0 (2026-11-16)

- Packaged for OpenAI Codex, Gemini CLI, GitHub Copilot and OpenCode.
- Added n8n workflow templates for lead generation.

## 1.1.0 (2026-11-13)

- Packaged for Grok and Hermes Agent.

## 1.0.0 (2026-11-04)

- First release: Google Maps, contractor, dentist and restaurant lead lists, Yellow Pages USA and Canada, BBB profiles and email validation.
