# Manifold

Search and competitor research for your agent, on live data. Manifold looks up keyword volumes, rankings, backlinks and site health, reads your own Google Search Console and Google Analytics, checks what ChatGPT, Claude, Gemini, Perplexity and Google AI Overviews say about your brand, and shows the ads your competitors run. The skills tell your agent what changed in search, AI answers and ads since it was trained, with dates and sources.

It is free every month: signing in creates a workspace with credits that come back, with no card.

## Ask it like this

- "Which of our pages rank 4 to 15 and what would move them up?"
- "Does ChatGPT recommend us when people ask for a CRM?"
- "Run a technical SEO audit of our site and rank the fixes."
- "Why does the dentist across town beat us in the map pack?"
- "What is our main competitor running on Meta right now?"

## Install

In Claude, open Customize, then Plugins, find Manifold and install it. In Claude Code, `/plugin marketplace add manifoldmcp/marketing-skills` then `/plugin install manifold@manifold` installs the full library instead.

Then sign in to Manifold: on the plugin's Connectors tab in Claude, or with `/mcp` in Claude Code. Connect Search Console and Google Analytics from the Manifold app when you want your own numbers.

Then run `/manifold-get-started`. It writes down what your business sells and to whom, so every answer fits, and picks the skills for your goal.

## What is inside

- `manifold-get-started`: your business in one file that every other skill reads first.
- `seo`: keyword research, content plans, quick wins and what the latest Google updates rewarded.
- `technical-seo`: crawling, indexing, traffic drops and site moves.
- `local-seo`: Google Maps, the local pack and Business Profiles.
- `ai-search`: how each AI engine picks its sources, and how to get named and cited.
- `link-building`: backlinks, sites worth a link and lost links to reclaim.
- `competitor-intel`: who the real competitors are, teardowns, messaging and battlecards.
- `paid-ads`: competitors' ads, keywords for Google Ads and ad briefs.

This plugin holds eight of Manifold's marketing skills. The rest, for social platforms, creators, outreach and more, are in the [public repository](https://github.com/manifoldmcp/marketing-skills).

## What the plugin runs and sends

The plugin is Markdown skills, a manifest and one connector entry. It runs no code on your machine, installs no packages and has no hooks.

- **Where calls go.** To the Manifold MCP server at `https://mcp.manifoldmcp.com/mcp`, the only server the plugin adds. You sign in to it with your Manifold account.
- **What the server offers.** Every Manifold tool, including some these skills do not use: public posts and profiles on Reddit, TikTok, Instagram, YouTube, Facebook, LinkedIn and X, the app stores, Amazon, Google Shopping, and company and contact lookups. You can switch groups of tools off in the Manifold app.
- **What a call sends.** Only the parameters the call needs, such as a domain, a keyword, a URL or a prompt. The data providers never receive your name, email address or account.
- **Where the data comes from.** [DataForSEO](https://dataforseo.com) for search, keyword, backlink, site audit and AI answer data. It runs each AI prompt on its own systems and returns the answer and its sources; Manifold is not affiliated with the AI companies. Your own Search Console and Analytics data comes from Google, through the account you connect. Public social and ad library data comes from a social data provider and from Manifold reading public pages.
- **What it never does.** Send email, post, comment, buy or edit your site. When you ask, it can submit a sitemap or a URL to your own Search Console or Bing account.
- **What the server keeps.** Your credit balance, the charge for each call, task results for 30 days, cached results, and copies of the data providers' responses.

The privacy policy is at https://www.manifoldmcp.com/privacy.

## Monitors

A monitor repeats a lookup on a schedule and reports what changed, such as rankings, AI answers, a competitor's ads or new posts on public accounts. Your agent creates one only after you agree to it. A monitor reads only what is already public. Manifold does not notify the owner of a page or an account that a monitor reads, so use monitors for businesses and brands, not to follow private individuals.

## Contact data: sources, legal basis and opt-out

The `leads_*` tools return business contact details for named people: name, job title, employer and work email.

- **Sources.** Two business contact data providers: [Icypeas](https://www.icypeas.com) and [Anymail Finder](https://anymailfinder.com). They collect from public professional sources such as company websites and professional profiles, and verify addresses against mail servers. We say which one a record came from on request.
- **Legal basis.** Legitimate interests (UK GDPR Article 6(1)(f)) for business-to-business contact. You need your own lawful basis to use them.
- **Storage.** Cached results last up to 90 days. We also keep copies of the providers' responses for analysis, with no fixed period yet.
- **Opt-out.** If you are listed, email support@manifoldmcp.com. We remove your data from everything we hold within 30 days and tell you which provider it came from, so you can ask them to remove it too.

## Credits

Tool calls cost Manifold credits, and the skills tell your agent what a call costs so it can say before the first paid one. Prices are at https://www.manifoldmcp.com/pricing.

Questions and bugs go to [issues](https://github.com/manifoldmcp/marketing-skills/issues). MIT licensed; see [LICENSE](LICENSE).
