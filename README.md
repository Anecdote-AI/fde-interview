# Case: Kerege Bank

You're a Forward Deployed Engineer at OnClarity. Kerege Bank, a mobile-first bank with about 2 million users, has just signed with us. Aigerim, their Head of Customer Experience, has asked for a call.

## How the case runs

| Part | Time | What happens |
|---|---|---|
| **1. The call** | 10 minutes | Aigerim tells you her problem. Ask whatever you need to understand it. Finish by telling her what you'll do and when she'll see something. |
| **2. Find it in the data** | 15 minutes | Aigerim sends you a sample of the bank's customer messages from the last 12 weeks: [`kerege_messages.csv`](kerege_messages.csv). Use any tool you like: a spreadsheet, Python, ChatGPT, Claude or anything else. Work out what you'd tell her, and think out loud while you work. |
| **3. Tell Aigerim** | 8 minutes | Explain what you found in about two minutes, as you would to her. Then answer her questions, and maybe a colleague's. |

## The data

[`kerege_messages.csv`](kerege_messages.csv) holds 855 customer messages from 28 September to 20 December 2026: app reviews from Google Play and the App Store, support chats and Instagram comments. They're in Russian, Kazakh and English, as customers wrote them.

| Column | What it holds |
|---|---|
| `id` | Message id |
| `date` | The day the message was written |
| `channel` | Google Play, App Store, Support chat or Instagram |
| `platform` | Android or iOS, when known (Instagram doesn't tell us) |
| `app_version` | The app version the customer had, when known |
| `rating` | Star rating from 1 to 5 (app reviews only) |
| `agent_tag` | The tag a support agent chose for the chat (support chats only) |
| `text` | What the customer wrote |

There's no single right answer: we care about how you get to yours.

*The bank, the people and the messages are made up for this exercise.*
