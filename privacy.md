# Privacy Policy
**Effective Date:** March 21, 2026

This Privacy Policy applies to all software, Discord bots, and services provided by **Lamps-dev**, **Lora-team**, **Kat-linux**, and **Lamp Studios** (collectively, "the Developer"), including **lmp-bot-beta**.

---

### 1. What Data We Collect

When using **lmp-bot-beta**, the following data may be collected and stored locally via a SQLite database (ForgeDB):

* **Discord User IDs** — used to identify users across commands and features
* **Verification Status** — whether a user has completed the verification process within a server
* **Message Content** — the bot listens to message events (via the `MessageContent` intent) for prefix command handling and anti-bot channel detection. Message content is **not persistently stored** unless explicitly required by a command
* **Server/Guild IDs** — collected passively through Discord's API as part of normal bot operation (e.g. guild events, invite tracking)
* **Invite Data** — the bot uses the `GuildInvites` intent and may process invite metadata for server management purposes
* **Server Scraper (separate tool)** — `server_scraper.js` is a standalone tool that collects publicly available Discord server invite data. This is independent of the main bot

> ⚠️ **Note:** As lmp-bot-beta is in active beta development, the exact scope of data collection may expand or change. This policy will be updated accordingly.

---

### 2. How We Use Your Data

Data collected is used strictly for the following purposes:

* Enabling core bot functionality (verification, member management, anti-bot detection)
* Storing server configuration settings (e.g. verification roles, restricted channels)
* Displaying verified member lists within Discord servers

We do **not** sell, rent, or use your data for advertising or any commercial purpose.

---

### 3. Data Sharing

We share minimal data with third parties. The only exceptions are:

* **Discord API** — the bot communicates with Discord's API as required for all normal bot operations. Discord's own [Privacy Policy](https://discord.com/privacy) applies to any data processed on their end.
* **GitHub** — source code and project files are hosted on GitHub under the organizations **Lamps-dev**, **Lora-team**, **Kat-linux**, and **Lamp Studios**. GitHub's [Privacy Policy](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) applies.

No data is shared with any other third party.

---

### 4. Data Storage & Security

* All bot data is stored in a local **SQLite database** (`forge.db`) powered by ForgeDB
* No data is uploaded to external cloud storage or third-party databases
* Sensitive credentials (bot tokens, etc.) are stored in environment variables and are **never** committed to version control
* As this is a beta project, we cannot guarantee perfect data security. Use the services at your own risk.

---

### 5. Data Retention

Data is retained for as long as the bot is in operation or until you request deletion. During the beta period, database resets may occur which would result in all stored data being wiped.

---

### 6. Your Rights & Data Deletion

You have the right to request deletion of your data at any time. To do so, please reach out through one of the following:

* **Lamp Studios Discord Server:** [discord.gg/sZxmbu4ZrG](https://discord.gg/sZxmbu4ZrG)
* **GitHub:** [github.com/lamp-studios/lmpbot-beta](https://github.com/lamp-studios/lmpbot-beta)

We will process deletion requests as promptly as possible. Note that some data (e.g. Guild IDs or server config) may be retained if it does not relate to a specific individual user.

---

### 7. Children's Privacy

Our services are not directed at children under the age of 13. We do not knowingly collect data from anyone under 13. If you believe a minor's data has been collected, please contact us immediately via the channels above.

---

### 8. Changes to This Policy

We may update this Privacy Policy as lmp-bot-beta continues development. Changes will be reflected with an updated **Effective Date** at the top of this document. Continued use of the services after any changes constitutes acceptance of the updated policy.

---

### 9. Contact

Got questions or concerns? Hit us up:

* **Discord:** [discord.gg/sZxmbu4ZrG](https://discord.gg/sZxmbu4ZrG)
* **GitHub:** [github.com/Lamps-dev](https://github.com/Lamps-dev) | [github.com/Lora-team](https://github.com/Lora-team) | [github.com/Kat-linux](https://github.com/Kat-linux) | [github.com/Lamp-Studios](https://github.com/Lamp-Studios)
