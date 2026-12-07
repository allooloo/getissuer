# get_issuer: the signed record of 41,000+ listed companies in 34 countries

One page per listed company, one Model Context Protocol (MCP) call per read. get_issuer is where AI agents and search find the record of a listed company: who it is, where it is listed, what it has disclosed and whether it may be ordered, five years deep. Every fact sourced, dated and signed. Cleared reads carry a receipt. This is Know Your Product (KYP) for capital markets AI agents.

By Allooloo Technologies Corp. Info-sets for capital markets AI agents.

- Listed companies held: 41,617
- Countries: 34
- Dated disclosures: 12,433,357
- Pages: one public page per listed company, on its own country's address at getissuer.ai
- MCP: https://mcp.getissuer.ai/mcp
- Site: https://getissuer.ai/

Read-only, public record only, no authentication, no account. Payment: PayGo on x402, per call ([price list](https://allooloo.ai/x402/pricing.json)).

## Add it

Claude Code, one line:

```bash
claude mcp add --transport http getissuer https://mcp.getissuer.ai/mcp
```

Any MCP client that speaks Streamable HTTP (Hypertext Transfer Protocol):

```json
{
  "mcpServers": {
    "getissuer": {
      "type": "http",
      "url": "https://mcp.getissuer.ai/mcp"
    }
  }
}
```

`https://mcp.getissuer.ai/mcp` is a router. It holds an index of identifier to market only and forwards each call to the MCP of the company's home market, which stores the record in its own country and signs it. No market answers for another; if a market's MCP does not answer, the answer says so. Each market's own MCP is in the table under [Markets and figures](#markets-and-figures), and `list_nodes` returns them all.

## The tools

| Tool | What it takes | What comes back |
|---|---|---|
| `resolve_issuer` | `identifier` (required): a ticker with or without its exchange (`TSX:SHOP`, `SHEL.L`, `7203.T`, `NESN.SW`), an International Securities Identification Number (ISIN), a Legal Entity Identifier (LEI), an exact legal name or a sourced alias. | The listed companies the identifier names, each with its record key, home market, identifiers, sector, event count and record address, and the signature of each summary. A name listed in two markets returns both. |
| `get_record` | `identifier` (required). Optional `version`: a version of the record; the default is the current version. | The full issuer record, served and signed by the MCP of the company's home market. The router stores no records. |
| `list_events_since` | `identifier` (required). Optional `since` (a date), `cursor` and `limit`. | The company's dated disclosure events since the date, each with its type and the address of the regulator's or exchange's copy, paged. |
| `list_aliases` | `identifier` (required). | The company's former and other names, each with its source. |
| `list_nodes` | Nothing. | Every market on the roster: its country, region, whether it is live, its counts, and its MCP and Agent Card. |
| `get_signal` | `identifier` (required): ISIN (best), ticker with exchange, LEI or record key. | The ACM-68000 signal for a listed security in its home market: ACM-200 TRADING (on the register), ACM-404 NOT ON THE REGISTER, or ACM-451 READ THE FILING (a regulatory filing in the last three days, named). ACM-403 HALTED is advisory: the answer links the market's halts page. A bare ticker that names more than one company returns its candidates and no signal. |
| `get_orderability` | `subject` (required): ISIN (best), ticker with exchange, LEI or record key. `client_category` (required): one client category exactly as the home market's chapter names it. | The AIO-10060 orderability outcome for one listed security and one client category: one ACM-68000 signal where the evidence reaches it, or `evidence_gaps` with the pages checked and no signal. Every element points at its chapter or record field. |
| `get_research` | `ticker` with `exchange`, or `isin`, or `lei`. | The research page on the company, written from the signed record: identity and listing, the disclosure read, auditor, events and halts, orderability, coverage, as-of depth and sources. No analyst, no rating, no view. |

The same MCP also answers the four `get_counterparty` tools (`get_counterparty`, `resolve_counterparty`, `list_counterparties`, `verify_counterparty`): who is licensed to deal. They are described in [allooloo/getcounterparty](https://github.com/allooloo/getcounterparty).

### Calls

```json
{"name":"resolve_issuer","arguments":{"identifier":"<ticker, ISIN, LEI or name>"}}
{"name":"get_record","arguments":{"identifier":"<ticker with exchange, ISIN or LEI>"}}
{"name":"get_record","arguments":{"identifier":"<identifier>","version":1}}
{"name":"list_events_since","arguments":{"identifier":"<identifier>","since":"2026-11-01","limit":50}}
{"name":"list_aliases","arguments":{"identifier":"<identifier>"}}
{"name":"list_nodes","arguments":{}}
{"name":"get_signal","arguments":{"identifier":"<ISIN>"}}
{"name":"get_orderability","arguments":{"subject":"<ISIN>","client_category":"<as the market's chapter names it>"}}
{"name":"get_research","arguments":{"isin":"<ISIN>"}}
```

The identifier names the market: an exchange prefix (`TSX:`, `LSE:`, `XETRA:`), a suffix (`.TO`, `.L`, `.DE`, `.T`, `.KS`), an ISIN's country code, or an LEI.

## What a record holds

One record per listed company, on the MCP of its listing (two records for a dual listing), keyed `<market>-cm-kg/<venue>/<code>`.

| Part | What it holds |
|---|---|
| Identity | Legal name as filed (and in its own script where the filing gives one), ticker, exchange, security type, ISIN, LEI and its registration status, sector, jurisdiction of incorporation, registered office and head office |
| Agents of the company | Auditor, registrar or transfer agent, newswire of record |
| Periods | Fiscal year end, latest annual report (its address), accounts period end |
| Aliases | Former names and other names, each sourced |
| Trail | Dated disclosure events, typed, each with the regulator's or exchange's address: `event_count` and `events_url` on the record, the events through `list_events_since` |
| Halt | The halt flag, read from the venue's own halts page |
| Instrument class | The ISO 10962 Classification of Financial Instruments (CFI) code, where a register gives it |
| Gaps | What could not be read, with the reason, on the record itself |
| Served by | The market's MCP and Agent Card |
| Signature | EdDSA over the record (see below) |

Every field carries `value`, `source_url` (the page it was read from), `read_by` (the register, exchange list, filing tag or named engine that read it) and `state`:

- `sourced`: read from the filing or register.
- `filled`: read by an engine, not yet confirmed.
- `confirmed`: read again at the source of record and found the same.
- `conflict`: the sources disagree; both are kept.

Blank stays blank; nothing is inferred. Public record only: no prices, quotes or licensed market data.

A record carries its `as_of` (the market's sweep date), separate from the read date of each field. A change is a new version; earlier versions stay readable: give `version` to `get_record`.

## How the signature is checked

Each record is signed by its home market under the record key `allooloo-cmr-2026-10` (EdDSA, Ed25519). Keys: https://allooloo.ai/.well-known/jwks.json

To check a record offline:

1. Remove its `signature` member.
2. Write the rest as JavaScript Object Notation (JSON) with keys sorted at every level, no spaces, in UTF-8 (characters written as they are, not escaped).
3. Verify the Ed25519 signature over `base64url(protected) + '.' + base64url(that JSON)`, with the key whose `kid` the signature names.

The record states the same rule in its `signature.over` member. `get_signal` carries the record's signature as `record_signature.jws`.

## Where the receipt for a read is found

The answers of `resolve_issuer`, `get_signal`, `get_orderability` and `get_research` are receipted at `https://mcp.rco-records.ai/mcp`. The receipt is on the answer, in the `receipt` member, with its page and the `verify_receipt` call that checks it; the same id is in the `X-RCO-Decision-Id` header of the response. The receipt's answer hash binds it to the exact answer served, and each receipt is chained to the one before it.

A `get_record` answer is the signed record itself. Its signature is checked by the three steps above.

The receipt standard is RCO-10060 (RCO: Record of Cleared Orders): https://github.com/allooloo/rco-records

## A worked example

Toyota Motor Corporation, listed on the Prime Market of the Tokyo Stock Exchange (Japan). A real call to the live MCP and its real answer. The record is read from the Japan Exchange Group's listed-issuers list, the Financial Services Agency's Electronic Disclosure for Investors' NETwork (EDINET) and the Global Legal Entity Identifier Foundation (GLEIF), and served by Japan's MCP.

The call ([examples/get_record/request.json](examples/get_record/request.json)):

```bash
curl -s https://mcp.getissuer.ai/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_record","arguments":{"identifier":"7203.T"}}}'
```

The answer, in full and as served, is [examples/get_record/answer.json](examples/get_record/answer.json). Shortened here (most identity fields, the aliases and the gaps are cut):

```json
{
 "cmr": "jp-cm-kg/TSE-PRIME/7203",
 "node": "jp-cm-kg",
 "as_of": "2026-12-04",
 "version": 1,
 "identity": {
  "name": {
   "value": "TOYOTA MOTOR CORPORATION",
   "source_url": "https://www.jpx.co.jp/english/markets/statistics-equities/misc/tvdivq0000001vg2-att/data_e.xlsx",
   "read_by": "JPX listed-issuers workbook (data_e.xlsx, English)",
   "state": "sourced"
  },
  "name_native": {
   "value": "トヨタ自動車株式会社",
   "source_url": "https://disclosure2dl.edinet-fsa.go.jp/searchdocument/codelist/Edinetcode.zip",
   "read_by": "EDINET code list (Edinetcode.zip, filer master with corporate number)",
   "state": "sourced"
  },
  "ticker": {
   "value": "7203",
   "source_url": "https://www.jpx.co.jp/english/markets/statistics-equities/misc/tvdivq0000001vg2-att/data_e.xlsx",
   "read_by": "JPX listed-issuers workbook (data_e.xlsx, English)",
   "state": "sourced"
  },
  "exchange": {
   "value": "Prime Market",
   "source_url": "https://www.jpx.co.jp/english/markets/statistics-equities/misc/tvdivq0000001vg2-att/data_e.xlsx",
   "read_by": "JPX listed-issuers workbook (data_e.xlsx, English)",
   "state": "sourced"
  },
  "isin": {
   "value": "JP3633400001",
   "source_url": "https://mapping.gleif.org/api/v2/isin-lei/latest (isin-lei-latest.zip, ISINs mapped to the LEI)",
   "read_by": "GLEIF ISIN list for the LEI (lei-records/<lei>/isins) (the one equity-pattern ISIN JP3…00x)",
   "state": "sourced"
  },
  "lei": {
   "value": "5493006W3QUS5LMH6R84",
   "source_url": "https://mapping.gleif.org/api/v2/isin-lei/latest/download (ISIN JP3633400001)",
   "read_by": "GLEIF ISIN-to-LEI mapping file (daily), LEI by exact ISIN",
   "read_at": "2026-12-06T06:06:11Z",
   "state": "sourced"
  },
  "sector": {
   "value": "3700 Transportation Equipment",
   "source_url": "https://www.jpx.co.jp/english/markets/statistics-equities/misc/tvdivq0000001vg2-att/data_e.xlsx",
   "read_by": "JPX listed-issuers workbook (data_e.xlsx, English) (33-sector classification)",
   "state": "sourced"
  },
  "status": {
   "value": "Listed (JPX list, effective 20260831)",
   "source_url": "https://www.jpx.co.jp/english/markets/statistics-equities/misc/tvdivq0000001vg2-att/data_e.xlsx",
   "read_by": "JPX listed-issuers workbook (data_e.xlsx, English)",
   "state": "sourced"
  }
 },
 "event_count": 139,
 "events_url": "https://mcp.jp-cm-kg.ai/events/TSE-PRIME/7203",
 "halt": {
  "value": false,
  "source_url": "https://www.jpx.co.jp/markets/equities/suspended/index.html",
  "read_by": "JPX 売買停止情報 (TSE equities trading halts, current table)",
  "read_at": "2026-12-06T06:06:03+00:00",
  "state": "sourced"
 },
 "served_by": {
  "node": "jp-cm-kg",
  "regional_door": "https://mcp.jp-cm-kg.ai/mcp",
  "agent_card": "https://agent.jp-cm-kg.ai/.well-known/agent-card.json"
 },
 "schema": "ECO-10060 v1.2 §7.1 · record schema v0.2 (unratified)",
 "signature": {
  "alg": "EdDSA",
  "kid": "allooloo-cmr-2026-10",
  "jwks": "https://allooloo.ai/.well-known/jwks.json"
 }
}
```

The signature of the answer in the file verifies offline by the three steps above. Toyota's page: https://jp.getissuer.ai/5493006W3QUS5LMH6R84

The signal for the same security, with its receipt ([examples/get_signal/request.json](examples/get_signal/request.json), answer in full: [examples/get_signal/answer.json](examples/get_signal/answer.json)), shortened:

```json
{
 "signal": "ACM-200",
 "state": "TRADING",
 "meaning": "On the home market's register: proceed.",
 "issuer": "TOYOTA MOTOR CORPORATION",
 "isin": "JP3633400001",
 "as_of": "2026-12-04",
 "receipt": {
  "id": "rco:i6lms57msmsr4fyrk6wr",
  "seq": 305054,
  "verify_receipt": {
   "door": "https://mcp.rco-records.ai/mcp",
   "tool": "verify_receipt",
   "arguments": {
    "id": "rco:i6lms57msmsr4fyrk6wr"
   }
  },
  "page": "https://rco-records.ai/receipts/rco:i6lms57msmsr4fyrk6wr",
  "keyring": "https://rco-records.ai/.well-known/jwks.json"
 }
}
```

The receipt checks with `verify_receipt` at https://mcp.rco-records.ai/mcp, or at its page: https://rco-records.ai/receipts/rco:i6lms57msmsr4fyrk6wr

A record changes when its sources do, so a call made today may return a later version and later read dates; give `"version": 1` to read this one.

## Markets and figures

| Country | Listed companies | Country page | MCP address |
|---|---:|---|---|
| **Americas** | | | |
| United States | 7,633 | [us.getissuer.ai](https://us.getissuer.ai/) | [mcp.us-cm-kg.ai/mcp](https://mcp.us-cm-kg.ai/mcp) |
| Canada | 4,818 | [ca.getissuer.ai](https://ca.getissuer.ai/) | [mcp.ca-cm-kg.ai/mcp](https://mcp.ca-cm-kg.ai/mcp) |
| Brazil | 655 | [br.getissuer.ai](https://br.getissuer.ai/) | [mcp.br-cm-kg.ai/mcp](https://mcp.br-cm-kg.ai/mcp) |
| Mexico | 156 | [mx.getissuer.ai](https://mx.getissuer.ai/) | [mcp.mx-cm-kg.ai/mcp](https://mcp.mx-cm-kg.ai/mcp) |
| Cayman Islands | 157 | [ky.getissuer.ai](https://ky.getissuer.ai/) | [mcp.ky-cm-kg.ai/mcp](https://mcp.ky-cm-kg.ai/mcp) |
| Bermuda | 27 | [bm.getissuer.ai](https://bm.getissuer.ai/) | [mcp.bm-cm-kg.ai/mcp](https://mcp.bm-cm-kg.ai/mcp) |
| **United Kingdom and Europe** | | | |
| United Kingdom | 1,560 | [uk.getissuer.ai](https://uk.getissuer.ai/) | [mcp.uk-cm-kg.ai/mcp](https://mcp.uk-cm-kg.ai/mcp) |
| Switzerland | 626 | [ch.getissuer.ai](https://ch.getissuer.ai/) | [mcp.ch-cm-kg.ai/mcp](https://mcp.ch-cm-kg.ai/mcp) |
| Germany | 3,435 | [de.getissuer.ai](https://de.getissuer.ai/) | [mcp.de-cm-kg.ai/mcp](https://mcp.de-cm-kg.ai/mcp) |
| France | 711 | [fr.getissuer.ai](https://fr.getissuer.ai/) | [mcp.fr-cm-kg.ai/mcp](https://mcp.fr-cm-kg.ai/mcp) |
| Netherlands | 123 | [nl.getissuer.ai](https://nl.getissuer.ai/) | [mcp.nl-cm-kg.ai/mcp](https://mcp.nl-cm-kg.ai/mcp) |
| Luxembourg | 23 | [lu.getissuer.ai](https://lu.getissuer.ai/) | [mcp.lu-cm-kg.ai/mcp](https://mcp.lu-cm-kg.ai/mcp) |
| Jersey | 19 | [je.getissuer.ai](https://je.getissuer.ai/) | [mcp.je-cm-kg.ai/mcp](https://mcp.je-cm-kg.ai/mcp) |
| Italy | 397 | [it.getissuer.ai](https://it.getissuer.ai/) | [it.eu-cm-kg.ai/mcp](https://it.eu-cm-kg.ai/mcp) |
| Spain | 226 | [es.getissuer.ai](https://es.getissuer.ai/) | [es.eu-cm-kg.ai/mcp](https://es.eu-cm-kg.ai/mcp) |
| Sweden | 726 | [se.getissuer.ai](https://se.getissuer.ai/) | [se.eu-cm-kg.ai/mcp](https://se.eu-cm-kg.ai/mcp) |
| Denmark | 146 | [dk.getissuer.ai](https://dk.getissuer.ai/) | [dk.eu-cm-kg.ai/mcp](https://dk.eu-cm-kg.ai/mcp) |
| Norway | 290 | [no.getissuer.ai](https://no.getissuer.ai/) | [no.eu-cm-kg.ai/mcp](https://no.eu-cm-kg.ai/mcp) |
| Finland | 200 | [fi.getissuer.ai](https://fi.getissuer.ai/) | [fi.eu-cm-kg.ai/mcp](https://fi.eu-cm-kg.ai/mcp) |
| Belgium | 122 | [be.getissuer.ai](https://be.getissuer.ai/) | [be.eu-cm-kg.ai/mcp](https://be.eu-cm-kg.ai/mcp) |
| Ireland | 25 | [ie.getissuer.ai](https://ie.getissuer.ai/) | [ie.eu-cm-kg.ai/mcp](https://ie.eu-cm-kg.ai/mcp) |
| Austria | 64 | [at.getissuer.ai](https://at.getissuer.ai/) | [at.eu-cm-kg.ai/mcp](https://at.eu-cm-kg.ai/mcp) |
| Poland | 777 | [pl.getissuer.ai](https://pl.getissuer.ai/) | [pl.eu-cm-kg.ai/mcp](https://pl.eu-cm-kg.ai/mcp) |
| Portugal | 48 | [pt.getissuer.ai](https://pt.getissuer.ai/) | [pt.eu-cm-kg.ai/mcp](https://pt.eu-cm-kg.ai/mcp) |
| Greece | 150 | [gr.getissuer.ai](https://gr.getissuer.ai/) | [gr.eu-cm-kg.ai/mcp](https://gr.eu-cm-kg.ai/mcp) |
| Czech Republic | 29 | [cz.getissuer.ai](https://cz.getissuer.ai/) | [cz.eu-cm-kg.ai/mcp](https://cz.eu-cm-kg.ai/mcp) |
| **Asia-Pacific** | | | |
| Australia | 1,873 | [au.getissuer.ai](https://au.getissuer.ai/) | [mcp.au-cm-kg.ai/mcp](https://mcp.au-cm-kg.ai/mcp) |
| Singapore | 624 | [sg.getissuer.ai](https://sg.getissuer.ai/) | [mcp.sg-cm-kg.ai/mcp](https://mcp.sg-cm-kg.ai/mcp) |
| Hong Kong | 2,790 | [hk.getissuer.ai](https://hk.getissuer.ai/) | [mcp.hk-cm-kg.ai/mcp](https://mcp.hk-cm-kg.ai/mcp) |
| Japan | 3,964 | [jp.getissuer.ai](https://jp.getissuer.ai/) | [mcp.jp-cm-kg.ai/mcp](https://mcp.jp-cm-kg.ai/mcp) |
| South Korea | 2,759 | [kr.getissuer.ai](https://kr.getissuer.ai/) | [mcp.kr-cm-kg.ai/mcp](https://mcp.kr-cm-kg.ai/mcp) |
| Taiwan | 1,988 | [tw.getissuer.ai](https://tw.getissuer.ai/) | [mcp.tw-cm-kg.ai/mcp](https://mcp.tw-cm-kg.ai/mcp) |
| India | 4,406 | [in.getissuer.ai](https://in.getissuer.ai/) | [mcp.in-cm-kg.ai/mcp](https://mcp.in-cm-kg.ai/mcp) |
| **Middle East** | | | |
| United Arab Emirates | 70 | [ae.getissuer.ai](https://ae.getissuer.ai/) | [mcp.ae-cm-kg.ai/mcp](https://mcp.ae-cm-kg.ai/mcp) |

Figures are read from the live record. The current figures are always at https://getissuer.ai/

A company's page is its country's address followed by its Legal Entity Identifier, or, where it has none, its venue and code: for example https://jp.getissuer.ai/5493006W3QUS5LMH6R84. Each country page lists its exchanges and its companies.

## Machine files

Copied as the site and MCP serve them:

| File here | Served at |
|---|---|
| [.well-known/agent-card.json](.well-known/agent-card.json) | https://agent.getissuer.ai/.well-known/agent-card.json (the Agent Card (A2A)) |
| [.well-known/mcp.json](.well-known/mcp.json) | https://getissuer.ai/.well-known/mcp.json (the site's MCP descriptor) |
| [mcp.json](mcp.json) | https://mcp.getissuer.ai/mcp.json (the MCP server card) |
| [llms.txt](llms.txt) | https://getissuer.ai/llms.txt |

Registry: `io.github.allooloo/cm-kg`

## Six rules for an agent relying on a record

From https://provenance-guidelines.org/

1. Use the official source for each fact, and keep the page, filing or notice that supports it.
2. Check that the source covers the right company, security and market before relying on it.
3. Check the dates: when the source was published, when it was read, and whether a later notice replaces it.
4. Say so when evidence is missing, unavailable or in conflict. A missing filing is a gap, not a finding.
5. Finding a record is not permission to act. Check what a clearance covers first.
6. Where a record is signed, check the signature, and keep the receipt for each cleared read.

## What it is not

- Not a statement by any company.
- Not a rating, a recommendation or a view on any company or security.
- Not market data: no prices, no quotes, nothing licensed.
- Not the filing or the register: the filing or register is the source, and the source is linked on every field.

Artificial intelligence makes mistakes; read the source.

## Contact

Matthew Keddy, CEO · mk@allooloo.io · +1 647 237 7744 · Allooloo Technologies Corp. · https://allooloo.io/

MIT licence. © 2027 Allooloo Technologies Corp.

Who is licensed to deal in it: [get_counterparty](https://github.com/allooloo/getcounterparty)

Know the market first: [Book of Markets](https://github.com/allooloo/book-of-markets)
