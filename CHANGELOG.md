# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.7.8 - 2027-01-02

### Fixes

- `database-files`: say that whatever you publish that builds on an Open database's data, such as your own database with it merged in, keeps its license and says what you changed ([`9ba2775`](https://github.com/internetdata/openai-plugin/commit/9ba2775151cac954c0886f8fbc7aa52f1ebcc1b3))

## 1.7.7 - 2026-12-31

### Fixes

- Skills: call a count of privacy relays partial only where flagged addresses were left out of the answer ([`67b7a07`](https://github.com/internetdata/openai-plugin/commit/67b7a07625457db9fe392d625c867582daf31f0c))
- Skills: count relays from the rows of the first call, since asking again can count against your quota again ([`67b7a07`](https://github.com/internetdata/openai-plugin/commit/67b7a07625457db9fe392d625c867582daf31f0c))
- Skills: say where to read whether a DNS server looks names up for anybody ([`67b7a07`](https://github.com/internetdata/openai-plugin/commit/67b7a07625457db9fe392d625c867582daf31f0c))

## 1.7.6 - 2026-12-31

### Fixes

- `database-files`: say what the Open databases' license asks, which is only of people who share the data itself or publish a changed copy of it ([`4e5c06f`](https://github.com/internetdata/openai-plugin/commit/4e5c06f709841386cca6eca31bc0b9a81bf49866))
- Skills: call a server that answers DNS a DNS server, and an open one only where it looks names up for anybody ([`4e5c06f`](https://github.com/internetdata/openai-plugin/commit/4e5c06f709841386cca6eca31bc0b9a81bf49866))
- Skills: say that a privacy relay can be a company's web gateway, and that a count of relays is partial where the list was cut short ([`4e5c06f`](https://github.com/internetdata/openai-plugin/commit/4e5c06f709841386cca6eca31bc0b9a81bf49866))
- Skills: ask for every row on the first call, since asking again can count against your quota again ([`4e5c06f`](https://github.com/internetdata/openai-plugin/commit/4e5c06f709841386cca6eca31bc0b9a81bf49866))

## 1.7.5 - 2026-12-30

### Fixes

- Skills: say how many addresses of a hosting or proxy count are privacy relays, whose people only have a privacy setting on ([`e054f5c`](https://github.com/internetdata/openai-plugin/commit/e054f5cf829d882232d0bee37f6ce90ab59af3cf))
- Skills: say that lookups past the quota are billed without end where your organization has no hard limit ([`e054f5c`](https://github.com/internetdata/openai-plugin/commit/e054f5cf829d882232d0bee37f6ce90ab59af3cf))
- `database-files`: say how to have each new build of a database sent to your own storage or a webhook ([`e054f5c`](https://github.com/internetdata/openai-plugin/commit/e054f5cf829d882232d0bee37f6ce90ab59af3cf))

## 1.7.4 - 2026-12-29

### Fixes

- Skills: count an address under every kind it is, not its first alone ([`fe190a3`](https://github.com/internetdata/openai-plugin/commit/fe190a38554f18af68423b884205746ed514d393))
- Skills: say before a file goes that a free key has only 10 of its addresses checked ([`fe190a3`](https://github.com/internetdata/openai-plugin/commit/fe190a38554f18af68423b884205746ed514d393))

## 1.7.3 - 2026-12-29

### Fixes

- Skills: ask before more than 50 lookups go past the quota, domains and ASNs too, and tell a bot that only claims its name ([`0ead033`](https://github.com/internetdata/openai-plugin/commit/0ead0338ee415e9bf3525f837fe92353960a7d55))

## 1.7.2 - 2026-12-29

### Fixes

- Skills: ask before a long list goes past the quota, since that can be billed ([`0545672`](https://github.com/internetdata/openai-plugin/commit/05456726d6bfd8088bb5c93b4b6d4f2fa0ee7efd))

## 1.7.1 - 2026-12-29

### Fixes

- Skills: say what going past the quota costs before asking, and look up a long list of domains in hundreds ([`f357826`](https://github.com/internetdata/openai-plugin/commit/f3578265179b7a10193dbd04d025e2b43bfa2433))

## 1.7.0 - 2026-12-29

### Features

- Skills: read a list answered short, look up several domains or ASNs at once, and hand a file over whole ([`712200f`](https://github.com/internetdata/openai-plugin/commit/712200f9386f02f52fdfe8b93c43e758d23e0929))

## 1.6.3 - 2026-12-29

### Fixes

- review-traffic: say plainly that a low ISP proxy match is the least sure one ([`f5175da`](https://github.com/internetdata/openai-plugin/commit/f5175da5c9cf4cab9927d7ea598b4dc6536e30c6))

## 1.6.2 - 2026-12-22

### Fixes

- review-traffic: say what each ISP proxy confidence means ([`5d7ea61`](https://github.com/internetdata/openai-plugin/commit/5d7ea61227cf3df3ebe5ba064edcb5b7b95291d8))

## 1.6.1 - 2026-12-16

### Fixes

- README: a paid plan answers more, at the volume you need ([`aa15ea6`](https://github.com/internetdata/openai-plugin/commit/aa15ea6d3d148181ab0e18ec98e1c6a6e822d9bd))

## 1.6.0 - 2026-12-16

### Features

- Skills: name IP Place, and review-traffic reads is_place ([`de82a16`](https://github.com/internetdata/openai-plugin/commit/de82a168b9bbd0c6b20eb6fee2bef593143fe497))

## 1.5.2 - 2026-12-05

### Fixes

- check-ips: names ISP proxies among what it answers ([`f3f6da8`](https://github.com/internetdata/openai-plugin/commit/f3f6da89ac8c5ce47584a13521aade587086728e))

## 1.5.1 - 2026-12-04

### Fixes

- review-traffic: an ISP proxy is a datacenter server on ISP address space ([`b8cff91`](https://github.com/internetdata/openai-plugin/commit/b8cff916a2081cda475e9e70484c7a194ed78bc9))

## 1.5.0 - 2026-12-04

### Features

- Skills: a spent quota is quota_exceeded, and review-traffic reads ISP proxies ([`b4536b4`](https://github.com/internetdata/openai-plugin/commit/b4536b45d8edb364c3fa12dc3fee8132964ac6e1))

## 1.4.4 - 2026-12-03

### Fixes

- Skills and README: a free key answers the basics on its quota ([`a5ab272`](https://github.com/internetdata/openai-plugin/commit/a5ab272eb1ddf8a41ab0e2e6b16a8e222b454d7c))

## 1.4.3 - 2026-12-03

### Fixes

- investigate-domain-or-as: the company behind a domain, and its Reverse counts ([`76305f5`](https://github.com/internetdata/openai-plugin/commit/76305f5f1297cae9aae534208eb04ee459a54db9))

## 1.4.2 - 2026-11-29

### Fixes

- Skills: a capped answer's lookups come back with the day or a raised cap ([`2f9eeff`](https://github.com/internetdata/openai-plugin/commit/2f9eeff02ffac5d79a2413459c67723f3c6e12be))

## 1.4.1 - 2026-11-28

### Fixes

- review-traffic: the company comes with a paid plan or a free key's first lookups each day ([`37328b0`](https://github.com/internetdata/openai-plugin/commit/37328b022cc13f00239c043e056419f06dfdf45f))
- README: a key answers every field on a paid plan or a free key's first lookups each day ([`5c85944`](https://github.com/internetdata/openai-plugin/commit/5c859443167f37630b3eca211185ebc42f17bd0b))

## 1.4.0 - 2026-11-25

### Features

- check-ips and review-traffic check the user agent an address sent ([`5ba5dec`](https://github.com/internetdata/openai-plugin/commit/5ba5dec3bdf8a0d079a57ca7e1b0c385a23a1890))

## 1.3.0 - 2026-11-24

### Features

- check-ips and review-traffic read is_bot and whose bot it is ([`5cafab2`](https://github.com/internetdata/openai-plugin/commit/5cafab2fd203172d43e9067820a9b945c71ada3d))

## 1.2.3 - 2026-11-21

### Fixes

- Read the service, anycast, carrier and satellite flags ([`499c8f3`](https://github.com/internetdata/openai-plugin/commit/499c8f32b37c1c257be1586e838f0abc62b0fd8a))
- README: a key needs the ip.lookup scope to look anything up ([`c4efa68`](https://github.com/internetdata/openai-plugin/commit/c4efa68ed59a075fb7ecc6139ae081c3b5b472f9))

## 1.2.2 - 2026-11-19

### Fixes

- Say ASNs, not ASes, in the listing ([`12eb218`](https://github.com/internetdata/openai-plugin/commit/12eb218ec7e771cd43944895da5a6fa9cf56d64a))
- README: close on the line the SDKs and the MCP server close on ([`9da1d10`](https://github.com/internetdata/openai-plugin/commit/9da1d10131a2cb714af821fad0e1ab685a0f2707))

## 1.2.1 - 2026-11-17

### Fixes

- Say when an overage cap, not the plan, held fields back ([`87383c9`](https://github.com/internetdata/openai-plugin/commit/87383c973e9107daf2be0b0d11a69124eadd4e41))
- Read each list of an AS's neighbors as its first 100 ([`c413ded`](https://github.com/internetdata/openai-plugin/commit/c413deda43228306fdf888a2d0e1b9f1f27e93bc))

## 1.2.0 - 2026-11-16

### Features

- Report an AS's rank, neighbors and hosted domains ([`9340895`](https://github.com/internetdata/openai-plugin/commit/93408953ff4f08a1251e55e4b63d6f87413d67b4))

## 1.1.2 - 2026-11-14

### Fixes

- Point at the lookups for single addresses, as the database skill now can ([`807deb1`](https://github.com/internetdata/openai-plugin/commit/807deb107dba1e95e1b75d75ea442d1a40014ed8))

## 1.1.1 - 2026-11-14

### Fixes

- Count an AS's prefixes from its totals: a big AS's answer lists 100 ([`768f654`](https://github.com/internetdata/openai-plugin/commit/768f654081dff9b2e967dbe5b1ef6023d7c8fdff))

## 1.1.0 - 2026-11-13

### Features

- Look up IP addresses, ASes and domains ([`9e2034f`](https://github.com/internetdata/openai-plugin/commit/9e2034fe7c573b04519ff00e9c723673faed4d69))

## 1.0.6 - 2026-11-12

### Fixes

- The listing reads in sections, each under a heading, with bullets ([`0f15ce1`](https://github.com/internetdata/openai-plugin/commit/0f15ce1ef50d965f9e51c43b109671d957a1b20d))

## 1.0.5 - 2026-11-02

### Fixes

- Say that ChatGPT sends the database IDs too ([`d0dbe4b`](https://github.com/internetdata/openai-plugin/commit/d0dbe4bcff29814b6f9955e4fb47a98e1b94c03d))
- Write ID, not id, in the skills and review cases ([`49a3be4`](https://github.com/internetdata/openai-plugin/commit/49a3be45f74f231ffbe23f384a5029f2bc3e6fe6))

## 1.0.4 - 2026-10-31

### Fixes

- Link the listing in the plugin directory ChatGPT and Codex share ([`7f6c96b`](https://github.com/internetdata/openai-plugin/commit/7f6c96b660f9e379b7d8de2c5c723e9fa7eeed6b))

## 1.0.3 - 2026-10-17

### Fixes

- Name the key's scope, and where to ask for a license ([`14fdab2`](https://github.com/internetdata/openai-plugin/commit/14fdab23d203552c2d29416684777a43802e62a2))

## 1.0.2 - 2026-10-14

### Fixes

- Link the walkthrough video OpenAI's review asks for ([`a1a63ad`](https://github.com/internetdata/openai-plugin/commit/a1a63ad804d82af67a3665917bffd6a8732d2646))

## 1.0.1 - 2026-10-13

### Fixes

- Say that every organization holds a license to the Open databases ([`1dc20ec`](https://github.com/internetdata/openai-plugin/commit/1dc20ec042546414100c18ad8930f18fc69a7167))

## 1.0.0 - 2026-10-10

### Features

- Look into the InternetData databases from ChatGPT and Codex ([`936df26`](https://github.com/internetdata/openai-plugin/commit/936df26669301319ba1e8a4f29bbf8fbedee105e))
