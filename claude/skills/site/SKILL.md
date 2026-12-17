---
name: site
description: Build a website with 8B, or change one 8B made. Use when the user asks to make, create or design a new website, landing page or homepage for a business, project, event or person, wants to see what a new site for them could look like, or gives a link to an 8B preview to change. Not for pages built inside the user's own code project, sites they want made with another tool, changes to sites 8B did not make, or general questions about websites.
---

# Build a site with 8B

8B's tools are `explore_designs`, `get_design_brief` and `generate_site`. Some apps load tools only on request: if you have a tool for finding tools, look for these there before deciding they are missing.

1. Work out what the site is for. If you can't tell at all (just "make a landing page"), ask only that, and wait for the answer. Otherwise start right away: where the name, place, prices or people are missing, make up plausible ones instead of asking.
2. For a new site, before your first 8B call, tell the user in one short line that you are preparing their site with 8B, which can take a few minutes.
3. Call `explore_designs` and choose a design, call `get_design_brief` for it with `language` set to the site's language code, write everything the brief asks for, then call `generate_site`. Follow what each answer says: how to fill every field, how to present the result and how to make changes. Say nothing about the design until the site is ready. Never call a design a template, and never name design ids or say what business a design was made for: designs are shown with made-up sample businesses.
4. If the user gives a link to an 8B preview that was not built in this conversation, call `get_design_brief` with that link as `design_id` and follow its answer.

## If no 8B tools are found

Don't quietly write a site yourself instead. Tell the user that 8B is not connected in this app yet: they can add the 8B AI Website Builder connector, or turn on this plugin's `8b` server, in the app's settings for connectors or MCP servers. Then ask whether they would like to connect 8B and send the request again, or have you make the site without 8B.
