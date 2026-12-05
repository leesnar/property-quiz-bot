# Property Quiz Bot

An AI-assisted property industry quiz prototype for **Section 2, Option C: Employee Quiz Builder**. A user enters a property topic in Telegram; the workflow searches for source material, generates five multiple-choice questions, scores the answers, and returns explanations and source links.

## Submission links

- Telegram bot: **https://t.me/quiz_properti_99_bot**
- Repository: **https://github.com/leesnar/property-quiz-bot**
- Full real quiz output: [`examples/quiz-transkrip.md`](examples/quiz_transcript.md).
- Exact generation prompt: [`prompts/quiz_generations.txt`](prompts/quiz_generation.txt).

## Tools and why

- **Telegram** provides the chat interface for topic input, answers, feedback, and help.
- **n8n Cloud** orchestrates routing, external requests, storage and error handling.
- **Tavily Search and Extract** find candidate pages and retrieve available page text.
- **Google Gemini 3 Flash Preview** generates the questions, answer keys, explanations and evidence identifiers from supplied text.
- **n8n Data Tables** retain the user's current session and a history of completed quizzes.

## How it works

```text
Workflow 1 — Property Quiz Bot
Telegram Trigger → Get session → Route message
  ├─ new quiz → send loading message → call Workflow 2
  │                 ├─ success → save quiz → send questions
  │                 └─ error   → send error message
  ├─ answers  → score quiz → send result → send sources
  │                             → update session → save history
  │            └─ error → send error message
  ├─ help    → send instructions
  └─ stop    → cancel active session → send confirmation

Workflow 2 — Quiz Generator - Research
Input topic + chat ID → Tavily Search → Tavily Extract
  → prepare source excerpts and evidence IDs → Gemini generates JSON
  → validate JSON, choices and evidence → return quiz to Workflow 1
```

The validator checks that Gemini returns five questions, nonempty A–D options, no duplicate options within a question, a valid answer letter and an existing evidence ID. The source quote is taken from the prepared evidence by code rather than copied by the model. Only source pages with HTTPS URLs matched between Search and successful Extract responses and nonempty extracted content are retained. If no suitable extracted content is available, or validation fails, the bot uses its error path. The user receives questions without answer keys; the result and references are sent after answers are graded.

**Important:** checking an evidence ID and the presence of text in the source does not prove the source is accurate or that it supports the answer. This prototype has no independent factual verifier; a human should inspect questions, answer keys and links before relying on them, especially for regulations, mortgages and current market updates.

## User guide

1. Open the bot and send `/start` or `/help` for instructions.
2. Send a property topic, e.g. `/kuis Tugas agen properti di Indonesia`, or send the topic directly. The bot sends a loading message while preparing the quiz.
3. Answer all five questions in one message, e.g. `A,B,C,D,A`, `A B C D A`, or `ABCDA`.
4. The bot returns a score, explanations, and source links in a separate message.
5. Send `Lagi` to request a new topic prompt, or `Sudah cukup`, `/stop` or `/batal` to stop. An active unanswered quiz must be answered or cancelled before starting a new one.

Questions are currently generated in **Bahasa Indonesia**, including for an English topic. Sources and search results can change between runs.

## Repository structure

```text
property-quiz-bot/
├── README.md
├── workflows/
│   ├── Property_Quiz_Bot.json
│   └── Quiz_Generator_Research.json
├── prompts/
│   └── quiz_generations.txt
└── examples/
    └── quiz-transkrip.md
```

Both workflow exports are necessary: Workflow 1 calls Workflow 2; the latter contains source retrieval, the Gemini prompt and validation. Add the actual sanitized exports under the filenames above.

## Setup / reproducibility

1. Prepare an n8n instance, a Telegram bot token, a Gemini API key and a Tavily API key. Keep keys in n8n credentials; do not commit tokens or keys.
2. Import both JSON workflow files into n8n. Create and connect your own Telegram, Google Gemini and Tavily credentials to the corresponding nodes. Ensure access to the selected Gemini model and available API quota.
3. Create the following n8n Data Tables, then reselect them in the relevant nodes. Built-in ID and timestamp columns may also exist.

   | Table           | Custom columns                     | Type        |
   | --------------- | ---------------------------------- | ----------- |
   | `quiz_sessions` | `chat_id`, `quiz_json`, `state`    | String/text |
   | `quiz_history`  | `chat_id`, `topic`, `completed_at` | String/text |
   | `quiz_history`  | `score`                            | Number      |

4. In `Jalankan Generator`, reselect the imported `Quiz Generator - Research` sub-workflow. Map `topic` and `chat_id` from `Tentukan Rute`. Recheck Data Table filters and mappings, especially that cancellation targets both the current chat ID **and** the waiting state.
5. Publish the generator and then the bot. Test `/start`, a topic, all five answers, the result and source links, and cancellation. Test with more than one chat if possible. An imported workflow's internal references and settings are instance-specific; an export alone does not guarantee a working deployment.
6. Before publishing this repo, inspect **both** JSON exports for API keys, bot tokens, personal chat IDs, pinned test data and other sensitive information. Remove secrets and user data, without breaking workflow structure. Internal credential, table and workflow references are not secrets but are instance-specific and must be reselected; remove or replace sensitive metadata where appropriate.

A trial instance and API quotas may expire or become unavailable. Telegram bots use one webhook per bot; manual tests and production can interfere, so check production after testing.

## What went wrong and what changed

- During testing, a generated evidence quote did not exactly match its source snippet. The revised workflow assigns IDs to extracted evidence and has the model select an ID; the code attaches the quote from that evidence instead of relying on the model to reproduce it exactly.
- Some search result URLs were malformed or inaccessible, including one ending in `-xxx`. The workflow was revised to use Search and Extract together and keep matching URLs with extracted content; the builder reported that links opened in a subsequent test. This is a filter, not a guarantee that every future link will work for every user.
- The bot was initially tested by manually executing the workflow for incoming messages. Production use requires the Telegram workflow to be published and its webhook available.

## Limitations and next steps

- Search and extraction do not establish source authority, freshness, or factual accuracy; links can still break. Consider an allowlist of authoritative sources, date checks and human review for time-sensitive topics.
- Add an independent verifier for whether the selected evidence actually supports each answer, and test for ambiguous or repeated questions. The current structural validator does not perform these checks.
- Improve reliability with bounded retries, clearer error categories, rate limiting, and duplicate-message/concurrency handling. A send failure can leave session state or history inconsistent because messaging and table updates are separate steps.
- Publish real, anonymized run transcripts and test results, including failures; do not present planned improvements or untested metrics as completed.

## AI usage and disclosure

Gemini generates structured quiz content from the topic and prepared source excerpts. n8n Code nodes perform deterministic validation, routing and scoring; Tavily provides retrieval, not the answer key. This is a prototype, not a validated training or legal-advice system. The actual prompt is in `prompts/quiz_generations.txt` and should be pasted into the assessment's **Key prompts and descriptions on AI usage** field.
