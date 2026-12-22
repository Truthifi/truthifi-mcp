<p align="center"><img src="assets/truthifi-logo-256.png" width="96" alt="Truthifi logo"></p>

<p align="center"><sub><b>THE COLLABORATION HUB FOR AGENTIC FINANCE</b></sub></p>

<h1 align="center">Truthifi MCP server</h1>

<p align="center"><b>One verified household record in your AI assistant: accounts, activity, holdings, fees, performance, cash flow, the advisors on your accounts, financial diagnostics, and your Truthifi Score with the findings behind it.</b><br>
It can't move money or place trades at your bank or brokerage.</p>

<p align="center">
<a href="https://cursor.com/install-mcp?name=truthifi&config=eyJ1cmwiOiJodHRwczovL2FwaS50cnV0aGlmaS5jb20vbWNwIn0%3D"><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add Truthifi to Cursor" height="32"></a>
<a href="https://insiders.vscode.dev/redirect/mcp/install?name=truthifi&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.truthifi.com%2Fmcp%22%7D"><img src="https://img.shields.io/badge/VS_Code-Install_Truthifi-0098FF?logo=visualstudiocode&logoColor=white" alt="Install in VS Code" height="32"></a>
</p>
<p align="center">
<img src="https://img.shields.io/badge/transport-streamable_http-555" alt="Streamable HTTP">
<img src="https://img.shields.io/badge/auth-OAuth_%2B_DCR-555" alt="OAuth with Dynamic Client Registration">
<img src="https://img.shields.io/badge/registry-com.truthifi%2Fmcp-555" alt="Official MCP Registry name">
<a href="https://mcpservers.org/servers/truthifi/truthifi-mcp"><img src="https://mcpservers.org/badge.svg" alt="Listed on mcpservers.org"></a>
</p>

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-truthifi-truthifi-mcp-4eb045f7/badge.svg)](https://www.tensorblock.co/mcp/servers/github-truthifi-truthifi-mcp-4eb045f7)

Truthifi is the financial hub for families, advisors and AI agents: one verified household record they work on together, shared only on the household's terms. This MCP server brings that record into your AI assistant: accounts, activity, holdings, fees, performance, cash flow, the advisors on your accounts, financial diagnostics, and your **Truthifi Score** with the findings behind it, from 18,000+ supported institutions (through data partners; available data varies by institution). So your AI acts on what's real, not what's reported.

This repository holds **documentation, client configuration and agent skills only**. The server is hosted by Truthifi at `https://api.truthifi.com/mcp`; there is nothing to build or run.

## Quick start

| | |
|---|---|
| **Server URL** | `https://api.truthifi.com/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth with Dynamic Client Registration. You sign in to Truthifi in your browser; no bank or brokerage credentials pass through the assistant |
| **Registry name** | `com.truthifi/mcp` (official MCP Registry) |
| **Account** | A Truthifi account (see the [Terms](https://truthifi.com/terms) for eligibility). Start free (limits apply); [plans](https://truthifi.com/pricing) |

**Claude** (web or desktop; then available on mobile): Customize → Connectors → **+** → *Add custom connector* → paste `https://api.truthifi.com/mcp` and leave Advanced settings empty. On Team or Enterprise, an Owner adds it first under Organization settings → Connectors.

**ChatGPT** (web): add Truthifi at <https://chatgpt.com/plugins>, click **Add**, then *Add custom MCP server*; paste `https://api.truthifi.com/mcp` and choose OAuth. ChatGPT Pro can add Truthifi's read-only connector, as can Business, Enterprise and Edu workspaces; Plus, Go and Free cannot add custom connectors. Current steps: <https://truthifi.com/connect>.

**Claude Code**

```bash
claude mcp add --transport http truthifi https://api.truthifi.com/mcp
# or install the plugin (connector plus skills):
/plugin marketplace add truthifi/truthifi-mcp
/plugin install truthifi@truthifi
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/truthifi/truthifi-mcp
```

**OpenAI Codex**

```bash
codex mcp add truthifi --url https://api.truthifi.com/mcp
# if the browser sign-in was skipped or expired: codex mcp login truthifi
```

**Agent skills** (skills-aware agents)

```bash
npx skills add truthifi/truthifi-mcp
```

Configs for Cursor, VS Code, GitHub Copilot CLI, Windsurf/Devin, Antigravity, Kiro, Zed, JetBrains, Cline, Goose, Continue, OpenCode, LM Studio and more are in [`configs/`](configs/), with which ones we've tested.

**Cursor:** use the **Add to Cursor** button above to add the Truthifi MCP server. **Kiro power:** Powers → Import power from GitHub → `https://github.com/truthifi/truthifi-mcp`. Step-by-step guides: <https://truthifi.com/connect>.

## What you can ask

- What am I paying in fees across all my accounts, and which account costs the most?
- How is my portfolio split by asset class, and where am I most concentrated?
- How has my portfolio performed this year compared with its benchmark?
- Which individual stocks am I most exposed to, counting what I hold through funds?
- What are the findings behind my Truthifi Score?
- Run a full fee audit of my household.
- Build my household balance sheet.
- Give me a tax preview for this year.

## Tools

34 tools. Truthifi's access to your bank and brokerage accounts is read-only: nothing your AI assistant does through Truthifi can move money, place trades or change settings there. Three tools change data inside Truthifi only, marked below.

| Tool | What it does | Credits | Changes data? |
|---|---|---|---|
| `get_accounts` | Lists your linked accounts, and how far back each one's data goes | 1 | No |
| `get_groups` | Your account groups, goals and wealth buckets | 1 | No |
| `get_advisors` | Financial advisors linked to your accounts, with details from public regulatory records | 1 | No |
| `get_dated_holdings` | Your positions in each account on one day (the latest by default) | 2 | No |
| `get_composition` | How your portfolio splits by asset class, sector, industry or country (top 10 of each) | 1 | No |
| `get_equity_concentrations` | Your exposure to individual stocks, including what you hold through funds | 1 | No |
| `get_market_cap_allocation` | How your portfolio splits across market-cap sizes, for stocks and funds separately | 1 | No |
| `get_balance_history` | Opening and closing balance for each account over a date range | 1 | No |
| `get_performance_history` | Return, income and gain or loss over a date range, compared with a similar benchmark | 1 | No |
| `get_fees` | Fees per account, by type: maintenance, margin interest, advisory, commissions, fund fees | 1 | No |
| `get_transactions` | Individual transactions, filterable and paged | 1 | No |
| `get_budget_flow_summary` | Spending and income by period and category (excludes card payments and investment income) | 1 | No |
| `get_investment_transactions_summary` | Buys, sells, dividends and other investment activity, totalled by period | 1 | No |
| `get_asset_liabilities` | Assets and liabilities you track by hand, such as a home, a car or a mortgage | 1 | No |
| `create_asset_liability` | Adds one asset or liability you track by hand. Shows a preview first, and saves only after you confirm | 0 | **Yes**, inside Truthifi |
| `delete_asset_liability` | Permanently deletes one asset or liability you track by hand | 1 | **Yes**, inside Truthifi (permanent) |
| `get_findings` | The financial health findings behind your Truthifi Score | 1 | No |
| `get_finding_definitions` | What each Truthifi Score finding means and how significant it is. Definitions only, never account data | 0 | No |
| `get_truthifi_score_history` | Your Truthifi Score over time | 1 | No |
| `get_security_info` | Reference details for up to 15 securities per call (fewer on some plans) | 1 | No |
| `get_security_distributions` | Dividend and capital-gain history for up to 15 securities per call (fewer on some plans), up to 2 years back | 1 | No |
| `get_security_fees` | How a fund's net expense ratio has changed over time, with cost rankings against similar funds | 1 | No |
| `get_security_daily_prices` | One security's daily open, close, adjusted close and volume over a date range (stocks, ETFs and mutual funds; not bonds) | 1 | No |
| `get_exchange_rates` | The daily rate Truthifi uses to convert a non-US-dollar account to US dollars | 1 | No |
| `get_security_news` | Recent news by stock ticker or by topic (stock tickers only, not funds) | 1 | No |
| `get_truthifi_info` | Answers questions about Truthifi, linking accounts and US personal-finance benchmarks | 0 | No |
| `run_scan` | Refreshes one connection's data right now, instead of waiting for the automatic refresh | 3 | **Yes**, inside Truthifi |
| `get_scan_status` | Checks how a refresh is going | 0 | No |
| `get_subscription_info` | Your plan, credits used, and which tools you can use | 0 | No |
| `get_subscription_catalog` | Every Truthifi plan, with its price, connection limit, features and MCP credits, so you can compare plans | 0 | No |
| `connect_account` | Gives you a secure link to connect a new bank or brokerage account | 0 | No (returns a link) |
| `fix_connections` | Gives you a link to fix bank or brokerage connections that aren't refreshing (only when one needs fixing) | 0 | No (returns a link) |
| `upgrade` | Gives you a link to the plan picker, when a higher plan exists | 0 | No (returns a link) |
| `get_prompt_catalog` | Ready-made step-by-step prompts, such as a fee audit, a spending review or a tax preview. Instructions only, never account data | 0 | No |

Some tools need a higher plan, and some have per-plan limits; `get_subscription_info` (free) tells your assistant what yours includes. Full reference: [docs/tools.md](docs/tools.md) · machine-readable: [docs/tools.json](docs/tools.json) · live page: <https://truthifi.com/mcp-tools>.

## Skills included

| Skill | What it does |
|---|---|
| [`truthifi-portfolio-review`](skills/truthifi-portfolio-review/SKILL.md) | Allocation, concentration, performance and Score findings in one summary |
| [`truthifi-fee-review`](skills/truthifi-fee-review/SKILL.md) | Fees reported across your accounts, by account and type |
| [`truthifi-setup`](skills/truthifi-setup/SKILL.md) | Connecting Truthifi and linking a first account |

## About Truthifi

Truthifi is unlocking agentic finance for everyone. We believe a household should own the record of its financial life: everything comes in, and nothing goes out unless the household says so.

- **The Vault.** What people own finally counts: investments, bank and credit accounts, insurance policies, property, private holdings and the documents behind them, in one verified record.
- **The Decoder.** 18,000 dialects of finance, translated into one. Every holding identified, sells and splits handled correctly, and the record kept whole when a connection breaks.
- **The Score.** A complete picture, turned into a next action. Truthifi reviews the whole record every night and shows where to focus.
- **The Feed.** News that actually knows what you own.
- **The Dashboard.** Insight no single statement can give you: every fee in Fee X-Ray, look-through to your true exposure, benchmarked performance, cash flow and the Wealth Map.
- **Sharing.** Families decide what their team sees, and can revoke access at any time.
- **Families, agents and advisors.** Finally working from one verified truth.

Truthifi doesn't sell investments, so it can stay independent. Learn more at [truthifi.com](https://truthifi.com).

## Plans, credits, access and your data

**Plans and credits.** Each tool call uses the credits shown in the Tools table above; tools marked 0 are free. Each Truthifi plan that includes MCP access has a daily and a monthly allowance of AI tool credits, and a free plan is enough to try the server. Your assistant can call `get_subscription_info` (free) to see your plan, credits used and which tools you can use, and `get_subscription_catalog` (free) to compare plans. Prices and allowances: <https://truthifi.com/pricing>.

**What your assistant receives.** Tool results contain your financial data, such as accounts, balances, holdings, transactions, fees and advisor details. They are sent to the AI assistant you connected and are then handled under that provider's terms and privacy policy, not Truthifi's.

**Approving access.** When you connect an assistant, Truthifi asks you to sign in and then shows a consent screen naming the application and listing what it can read and the two things it can change, with Authorize and Cancel buttons. Nothing is shared until you choose Authorize.

**The three tools that change data.** They change data inside Truthifi only. None of them can move money, place trades or change anything at your bank or brokerage.

- `create_asset_liability` adds one asset or liability you track by hand. It shows a preview first and saves only after you confirm.
- `delete_asset_liability` permanently deletes one asset or liability you track by hand. It applies only to items you added by hand, never to linked accounts.
- `run_scan` refreshes one connection's data now instead of waiting for the automatic refresh. It uses 3 credits, re-reads data and never changes anything at the institution.

Most assistants also ask for your approval before they call a tool, depending on their settings.

**Revoking access.** In the Truthifi app, open **Settings** to see the AI assistants you've connected, choose which accounts each one can see, and revoke an assistant's access. Revoking stops that assistant's access from Truthifi's side. You can also remove the connector in the assistant itself. To request access to or deletion of your data, email support@truthifi.com.

## Security and privacy

- Your assistant can't move money, place trades or change anything at your bank or brokerage. Three tools change data inside Truthifi only.
- Data the tools return goes to the AI assistant you chose and is handled under that provider's terms.
- OAuth sign-in; credentials never pass through the chat.
- Details: [docs/security-and-privacy.md](docs/security-and-privacy.md) · [Privacy](https://truthifi.com/privacy) · [Terms](https://truthifi.com/terms) · [Security](https://truthifi.com/security) · report a vulnerability: [SECURITY.md](SECURITY.md)

## Important information

Truthifi is not a registered investment adviser or broker-dealer. Truthifi provides data and analysis, not investment, tax or legal advice, and nothing here is a recommendation to buy or sell any security. The Truthifi Score and findings reflect Truthifi's own methodology. Past performance does not guarantee future results; benchmark comparisons are for context. Account data comes from your institutions through aggregation partners and may be delayed or incomplete; check important figures against your statements. Answers are written by the AI assistant you use, not by Truthifi, and may contain mistakes. Use of Truthifi is governed by the [Truthifi terms](https://truthifi.com/terms).

## Support

[Help center](https://truthifi.com/help) · support@truthifi.com · [FAQ](docs/faq.md)

## License and trademarks

Text, configuration and skill files are MIT licensed (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). The Truthifi name, logo and Truthifi Score are trademarks of Truthifi, Inc. and are not licensed under MIT; see [TRADEMARKS.md](TRADEMARKS.md). Claude, ChatGPT, Gemini, Copilot, Cursor and other product names are trademarks of their owners and are used only to describe compatibility.
