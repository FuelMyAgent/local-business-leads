# Changelog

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
