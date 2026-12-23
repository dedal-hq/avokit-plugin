# Avokit plugin for Claude and Codex

[Avokit](https://avokit.ai/) is an MCP server, developed by Dedal SHPK, that connects ChatGPT, Claude and other AI
assistants to the official texts of Albanian law. This plugin adds two things to Claude (web, desktop, mobile and Claude Code) or Codex:

- **The connection to the Avokit server** (`https://mcp.avokit.ai/mcp`). You sign in with your Avokit account.
- **The research skill** (`/avokit:research` in Claude Code). It covers how to:
  - search in legal language;
  - open and check what it cites;
  - find the version that applied on a date;
  - follow implementing bylaws and amendments;
  - read court decisions;
  - cite by article and id.

  Claude uses it by itself when a question is about the law.

## What Avokit holds

Today, Albanian law and EU law:

- laws and codes from the Official Journal (qbz.gov.al), with their consolidated versions;
- bylaws: decisions of the Council of Ministers (VKM) and other institutions, instructions, orders and regulations;
- decisions of the Constitutional Court and the High Court, cut into sections (facts, arguments, reasoning, ruling);
- ECHR judgments against Albania, in Albanian translation;
- vetting decisions of the Independent Qualification Commission (KPK) and the Special Appeal Chamber (KPA);
- decisions of the Public Procurement Commission (KPP) on procurement complaints;
- EU law, in English.

We update the content regularly from official sources, usually every day. The texts are unofficial copies: check
them in the relevant official source. Avokit holds no commentary and does not give legal advice.

## Access

Using Avokit is subject to the Avokit Terms of Use (avokit.ai/terms/).

The first time your app connects, a browser window opens on account.avokit.ai. Enter your email address and type
the code we send you. The first time, you also accept the [Terms of Use](https://avokit.ai/terms/) and confirm you
have read the [Privacy Policy](https://avokit.ai/privacy/).

## Getting started

The steps for each app, Claude Code and Codex included, are at [avokit.ai/connect](https://avokit.ai/connect/).

## Ask it

- Sipas Kodit Civil, sa është afati i parashkrimit për detyrimet kontraktore?
- Cilat VKM zbatojnë ligjin për mbrojtjen e të dhënave personale?
- What did the Constitutional Court decide on the vetting law?
- Which version of the Labour Code article on annual leave applied in 2019?
- What changed in the Labour Code since January?

## Updates

Claude Code and Codex get new versions of the plugin from this repository.

## Privacy

**What Avokit receives.** Your assistant sends Avokit only what it puts in a request: the words to search for, or
the reference of a law or an article. Avokit never sees the rest of your conversation.

**Ranking.** To rank results, Avokit sends the search text and candidate passages to MongoDB, which ranks them in
the European Economic Area. MongoDB's option to train on this data is turned off.

**The search log.** Avokit keeps each search for 90 days to improve results, without your account ID or IP address.
Leave client names out of what you ask it to look up.

The [Privacy Policy](https://avokit.ai/privacy/) has the details.

## Support

hello@avokit.ai

## License

The plugin's files are licensed under the [PolyForm Internal Use License 1.0.0](LICENSE), with an added permission
for personal use. Individuals and companies may use and adapt the plugin for their own needs. They may not
distribute it, or works based on it, to others.

Using the Avokit service needs an Avokit account and is governed by the [Terms of Use](https://avokit.ai/terms/).
