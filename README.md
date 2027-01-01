# AI Agent Library

![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white) ![25 workflows](https://img.shields.io/badge/25%20workflows-257de0) ![MIT License](https://img.shields.io/badge/MIT%20License-green)

A collection of **n8n** workflows for email, leads, social media, voice calls and daily tasks. Import one, connect your accounts, and try it.

![Gmail auto responder](images/gmail-auto-responder.png)

*Gmail auto responder: AI decides if an email needs a reply, writes one, and saves it as a draft for you to check.*

**Jump to:** [The agents](#the-agents) · [See inside](#see-inside) · [Try one](#try-one)

## The agents

| Agent | What it does |
|---|---|
| 📧 [Gmail Auto Responder](Agents/Gmail%20Auto%20Responder) | Drafts replies to emails that need one |
| ✉️ [Cold Email](Agents/Cold%20Email) | Sends a series of emails from a Google Sheet |
| 👥 [HR AI Agent](Agents/HR%20AI%20Agent.json) | Reads CVs and scores them against a job ([full project](https://github.com/Deepak420-GrandMaster/HR-AI-Agent)) |
| ✅ [To-Do App](Agents/To%20do%20App) | Turns Telegram voice notes into Todoist tasks |
| 🎙️ [Voice Agent](Agents/Voice%20Agent) | Makes calls, checks the calendar and books a slot |
| 📱 [Social Media Manager](Agents/Social%20Media%20) | Posts videos to several platforms |
| 🗂️ [Social Media Agents](Agents/Social%20Media%20Agents) | A main agent that hands work to a CRM agent and a calendar agent |
| 🕵️ [Lead Scraper](Agents/Lead%20scrapper) | Finds leads, checks their emails and writes a first message |
| 🔎 [LinkedIn Leads](Agents/Linkedin%20Scrape) | Collects leads into a sheet and checks their emails |
| ⚠️ [Error Handler](Agents/Error%20Handler) | Emails you when a workflow fails |
| 💾 [Auto Backup](Agents/Autowork%20flow) | Saves all your workflows to Google Drive |

`Agents/Current Tester` holds my experiments.

## See inside

These pictures are drawn from the workflow files.

<details>
<summary><b>To-do app on Telegram</b></summary>

<br>

![To-do app](images/to-do-app.png)

</details>

<details>
<summary><b>Cold email</b></summary>

<br>

![Cold email](images/cold-email.png)

</details>

## Try one

1. Download the agent's `.json` file
2. In n8n, choose *Workflows > Import from File*
3. Connect your own accounts in each step that needs one
4. Replace any names, email addresses and phone numbers with your own
5. Test it with your own data before you switch it on

> **Before you use the lead and email agents:** follow the rules on personal data (such as GDPR), and the terms of each website.

## Credits

Some of these workflows started from templates by other n8n creators, and a few still carry their names. I collected, tested and adapted them here to learn how agents are built.

## License

MIT. See [LICENSE](LICENSE). Workflows that started from other creators' templates stay under their own terms.

---

<p align="center">
  👨‍💻 <b>Prepared by Deepak Prajapati</b><br>
  <a href="https://deepak420-grandmaster.github.io/Deepak_Prajapati_portfolio.github.io/">Portfolio</a> · <a href="https://www.linkedin.com/in/deepak-prajapati-695963204">LinkedIn</a> · <a href="https://github.com/Deepak420-GrandMaster">GitHub</a>
</p>
