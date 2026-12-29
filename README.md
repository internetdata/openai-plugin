# [<img src="https://s3.internetdata.io/internetdata-public/brand/mark.svg" alt="InternetData" height="28"/>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin) InternetData Plugin for ChatGPT and Codex

[![version](https://img.shields.io/github/package-json/v/internetdata/openai-plugin?filename=plugin.json)](CHANGELOG.md)
[![license](https://img.shields.io/github/license/internetdata/openai-plugin)](LICENSE)

The official [InternetData](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin) plugin for [ChatGPT](https://chatgpt.com) and [Codex](https://developers.openai.com/codex).

Ask about an IP address, a list of them, a domain or an AS: where an address is, whose network it's on, whether it's a VPN, a proxy, Tor or a hosting provider, whether a bot uses it and whose, a domain's DNS records, or an AS's prefixes. You can also ask about InternetData's databases: which ones your organization holds, what's inside each, whether a copy you downloaded is intact, and what happened to a download that failed.

## Getting Started

InternetData is in the plugin directory ChatGPT and Codex share: [add it from its listing](https://chatgpt.com/plugins/plugin_asdk_app_6acf4061581c8191a113796b35d99bae) and sign in when it asks. Codex also installs it from the command line:

```console
codex plugin marketplace add internetdata/openai-plugin
codex plugin add internetdata@internetdata
codex mcp login internetdata
```

The last line signs you in with your InternetData account, where you pick the API key Codex should use. Codex never sees the key: our MCP server uses it on your behalf. A key needs the `ip.lookup` scope, shown as Lookups in the console, to look anything up, and the database tools need the `db.download` scope, which your organization's `Default` key has.

A free key answers the basics on its organization's quota: where an address is, its network and reverse DNS name, and whether it's Tor, a privacy relay or anycast. A [paid plan](https://internetdata.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin), at the volume you need, answers more.

One install covers the Codex CLI and Codex in the ChatGPT desktop app. Codex's IDE extension takes no plugins: for our tools there, without the skills, run `codex mcp add internetdata --url https://mcp.internetdata.io/mcp`.

Any account can look into every database. The Open ones, such as Tor IP and ASN, are licensed to every organization from the start and are free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). A checksum or a download of the rest needs a license, so [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=Evaluation+license&utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin) if your organization doesn't have one yet.

To disconnect Codex, run `codex mcp logout internetdata`, or remove it under Connected applications at [app.internetdata.io/settings/account/sessions](https://app.internetdata.io/settings/account/sessions?utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin). Access ends within about a minute.

## What's in it

- The InternetData MCP server at `https://mcp.internetdata.io/mcp`, with thirteen tools that only read: `lookup_ip`, `lookup_ips`, `lookup_asn`, `lookup_asns`, `lookup_domain`, `lookup_domains`, `lookup_provider`, `check_file` and `my_entitlement` for lookups, and `list_databases`, `database_metadata`, `database_checksum` and `list_downloads` for the databases. ChatGPT opens a checked list beside the chat, where you can filter it and save it as a CSV. One more tool, `list_rows`, turns its pages.
- Five skills that say how to use them well:
  - `check-ips` looks up one address or a list: where each is, whose network, and whether it's a VPN, a proxy, Tor or a hosting provider.
  - `review-traffic` screens an export or a log for anonymized traffic, keeping each answer next to its record.
  - `investigate-domain-or-as` looks into a domain's DNS, ranges and disposable flag, or an AS's operator and prefixes.
  - `database-files` answers which databases you hold, how big they are, whether your copy is intact and why a download failed.
  - `analyze-database` explains a database's columns and sample rows, and in Codex analyzes a downloaded copy.

## Try it

- "Where is 8.8.8.8, and whose network is it on?"
- "Check these addresses for VPNs, proxies and Tor: 45.83.91.1, 185.220.101.1, 8.8.8.8"
- "Does example.com have a mail server, and is it a disposable email domain?"
- "Who operates AS15169?"
- "What columns does tor_ip_v1 have? Show me a few sample rows."
- "Our download failed last night. What happened?"

## What it sends

The plugin runs nothing on your machine. ChatGPT or Codex sends the addresses, domains, AS numbers and database IDs you ask about, the names of VPN services, and the user agent beside an address in what you share, to `https://mcp.internetdata.io/mcp`, which calls the InternetData API with the key you picked and returns the answer.

If you have it check a file, the whole file goes there, with whatever else is in it, and ChatGPT asks you first. We delete the file once it's read. The checked copy is kept for up to two days, and so is a list of addresses you check in ChatGPT, so that it can open the list beside the chat and you can save it.

Each request is logged against that key as any API call is. Our privacy policy is at [internetdata.io/privacy](https://internetdata.io/privacy?utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin), and questions go to support@internetdata.io.

## Other Libraries

There are official InternetData client libraries available for many languages including PHP, Python, Go, Java, and Ruby. See our GitHub at https://github.com/internetdata for more.

## About InternetData

Geolocation, anonymity, ownership, network, service and domain data for any IP address, AS or domain, by API or as databases you download.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.internetdata.io/internetdata-public/brand/logo-dark.svg"><img src="https://s3.internetdata.io/internetdata-public/brand/logo.svg" alt="InternetData" height="40"/></picture>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=openai-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
