# AI Gaming News Scanner

An n8n workflow that polls seven gaming news RSS feeds every two hours, has Claude Haiku score each item for social-media interest, and sends a Claude Sonnet-written Turkish short-video script for the high scorers to Telegram.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-Claude-191919?logo=anthropic&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-bot-26A5E4?logo=telegram&logoColor=white)

## How it works

```mermaid
flowchart LR
    R["7 RSS Feed Triggers<br/>cron 0 */2 * * *"] --> L["Limit<br/>max 10 items"]
    L --> S["Score 1-10<br/>claude-haiku-4-5-20251001"]
    S --> F{"score >= 8?"}
    F -- yes --> W["Write script<br/>claude-sonnet-4-5-20250929"]
    W --> T["Telegram message<br/>script + source link"]
```

1. **Poll.** Seven RSS Feed Trigger nodes each run on the cron expression `0 */2 * * *`:

   | Source | Feed |
   |---|---|
   | PC Gamer | `https://www.pcgamer.com/rss/` |
   | Eurogamer | `https://www.eurogamer.net/feed` |
   | Gematsu | `https://www.gematsu.com/feed` |
   | GamesIndustry.biz | `https://www.gamesindustry.biz/feed/news` |
   | IGN Türkiye | `https://tr.ign.com/feed.xml` |
   | Merlin'in Kazanı | `https://www.merlininkazani.com/rss` |
   | Mobidictum (TR) | `https://mobidictum.com/tr/feed/` |

2. **Limit.** Each trigger starts its own execution, and a Limit node passes at most 10 of its items to the model.
3. **Score.** A Basic LLM Chain using `claude-haiku-4-5-20251001` reads the title and snippet and returns JSON with a 1-10 score (`puan`) and a one-sentence Turkish summary (`ozet`). The prompt gives low scores to corporate and PR news (rebrands, executive hires, financial reports, small patches) and high scores to price increases, layoffs and studio closures, leaks, and news about major franchises. The node retries up to 5 times, 2 seconds apart.
4. **Filter.** An IF node strips any code fences from the reply, parses the JSON and keeps items with a score of 8 or more.
5. **Write.** A second chain using `claude-sonnet-4-5-20250929` writes a 30-45 second Reels/TikTok script in Turkish with four parts: a hook for the first 3 seconds, a voiceover of at most 80 words, B-roll suggestions, and a closing call to action.
6. **Notify.** A Telegram node sends the script followed by the article link.

Prompts and output are in Turkish because the scripts were written for a Turkish audience. Some node names in the export are older than the models they use: the scoring node is called "Gemini Flash (Bedava Filtreleme & Skorlama)" and the writer is called "Claude 3.5 Sonnet (Ana Senaryo Yazar)", but both are wired to the Anthropic models listed above. The IF node is labelled "Viral Puan >= 7 mi?" while its threshold is 8.

## Tech stack

- n8n: RSS Feed Read Trigger, Limit, IF, Basic LLM Chain (v1.4), Anthropic Chat Model (v1.5), Telegram nodes
- Anthropic API: Claude Haiku 4.5 for scoring, Claude Sonnet 4.5 for writing
- Telegram Bot API

## Project structure

```
workflow.json   # n8n workflow export with credentials and IDs replaced by placeholders
README.md
.gitignore      # keeps unmasked workflow exports and secrets out of git
```

## Setup

You need an n8n instance with the LangChain-based AI nodes, an Anthropic API key and a Telegram bot token from @BotFather.

1. In n8n, create two credentials: **Anthropic** (API key) and **Telegram** (bot token).
2. Import `workflow.json` with **Workflows > Import from File**.
3. Fill in the placeholders that the export contains:
   - `chatId` in the "Send a text message" node: `[YOUR_TELEGRAM_CHAT_ID]`
   - Anthropic credential on both "Anthropic Chat Model" nodes: `[YOUR_ANTHROPIC_CREDENTIAL_ID]`
   - Telegram credential on the Telegram node: `[YOUR_TELEGRAM_CREDENTIAL_ID]`

   Selecting the credentials in each node's dropdown after import does the same thing.
4. Activate the workflow. The export is saved with `"active": false`.

No environment variables are used; all secrets live in n8n credentials.

## Configuration

| What | Where | Value in the export |
|---|---|---|
| Score threshold | IF node, `value2` | `8` |
| Polling schedule | each RSS trigger, `cronExpression` | `0 */2 * * *` |
| Items per run | Limit node, `maxItems` | `10` |
| Sources | each RSS trigger, `feedUrl` | see the table above |
| Models | the two Anthropic Chat Model nodes | `claude-haiku-4-5-20251001`, `claude-sonnet-4-5-20250929` |

To point it at another topic, change the feed URLs and the category lists in the scoring prompt, and the persona line in the writer prompt.

## Limitations

- If Haiku returns text that is not valid JSON, `JSON.parse` in the IF node throws and that execution fails.
- The writer node is set to `continueErrorOutput`, but nothing is connected to its error output, so an item whose script fails to generate is dropped without a notification.
- The score is the model's judgement from the title and snippet only. Nothing in the workflow checks it against real engagement data.
- If one feed returns more than 10 new items in a single poll, the rest are not scored.
- The repository contains only the workflow export. There are no tests, and the repository has no license file.

## Türkçe özet

Yedi oyun haberi RSS kaynağını iki saatte bir tarayan bir n8n akışı. Claude Haiku her haberi 1-10 arası puanlar, 8 ve üstü alan haberler için Claude Sonnet 30-45 saniyelik Türkçe Reels senaryosu yazar ve senaryo kaynak linkiyle Telegram'a gönderilir.
