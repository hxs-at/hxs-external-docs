# AI platform (Open WebUI): user guide

This guide explains the main features of the AI platform that HXS runs for your company. It is based on [Open WebUI](https://openwebui.com) and works much like ChatGPT, with a few extra options.

Your company decides which models and features are enabled. Some parts of this guide may therefore be missing or named differently for you. Features that are not enabled everywhere are marked as such.

*As of Open WebUI 0.14.3, December 2026. The screenshots come from a demo environment with sample data; your models and menu entries may look slightly different.*

*Deutsche Fassung: [Anleitung](anleitung.md).* The screenshots show the German interface; the buttons are in the same places in English.

## Contents

1. [Signing in and getting started](#1-signing-in-and-getting-started)
2. [Choosing the right model](#2-choosing-the-right-model)
3. [Searching the web](#3-searching-the-web)
4. [Working with files](#4-working-with-files)
5. [Microsoft 365: mail, calendar and files](#5-microsoft-365-mail-calendar-and-files)
6. [Knowledge bases](#6-knowledge-bases)
7. [Your own assistants and prompt templates](#7-your-own-assistants-and-prompt-templates)
8. [Automations and calendar](#8-automations-and-calendar)
9. [Creating and editing images](#9-creating-and-editing-images)
10. [PowerPoint presentations](#10-powerpoint-presentations)
11. [Word documents and e-mails](#11-word-documents-and-e-mails)
12. [Diagrams and analyses](#12-diagrams-and-analyses)
13. [Programming and creating files: Files & Tools](#13-programming-and-creating-files-files--tools)
14. [Voice: dictation and read-aloud](#14-voice-dictation-and-read-aloud)
15. [Masking personal data](#15-masking-personal-data)
16. [More features](#16-more-features)
17. [HXS add-on features at a glance](#17-hxs-add-on-features-at-a-glance)
18. [Writing good prompts](#18-writing-good-prompts)
19. [Data protection and confidentiality](#19-data-protection-and-confidentiality)
20. [Frequently asked questions](#20-frequently-asked-questions)

---

## 1. Signing in and getting started

- Open the address you received from your IT department.
- Sign in with your **Microsoft work account** (the same one you use for Outlook or Teams). There is no separate password for the platform.
- Type your question or task at the bottom of the window and send it with **Enter**. **Shift + Enter** starts a new line.
- Your previous chats are listed on the left. Each chat gets a title automatically.
- Your **profile picture at the bottom left** gives you **Library** (notes and saved content), **Calendar**, **Automations** (section 8) and **Settings**. These pages open as a tab next to the current chat. To pin one you use often to the sidebar on the left, click the pin icon that appears next to it when you point at it.
- To change the interface language: click your profile picture at the bottom left → **Settings → General → Language**.

![Menu behind the profile picture at the bottom left: library, calendar, automations, settings](images/benutzermenue.png)

### Extra functions at the input field

The **+** on the left of the input field gives you everything else for the current chat:

- **Upload Files**
- **Capture**: photo with the camera, record or upload audio, screenshot
- **Attachments**: attach a web page, attach from the library (e.g. notes), files uploaded earlier, attach knowledge, reference earlier chats, **Microsoft OneDrive** (section 4)
- **Tools**: the model's extra tools (e.g. PowerPoint, e-mail; they are already selected) and, if enabled, **Connectors** such as Microsoft 365 or Jira & Confluence (section 5)
- **Image** (image generation) and **Web Search**: switches for this chat
- **Unmasked**: switch for the masking of personal data, only for models with masking (section 15)

![The plus menu at the input field: upload, capture, attachments, tools, Unmasked, image, web search](images/schalter-eingabefeld.png)

### Files & Tools (important for files)

**Files & Tools** is your personal folder on the server where the AI works: it can create and edit files there (Excel, Word, CSV …), run programs and give you the result to download. Nobody else can see your files.

**Files & Tools** is usually already switched on for the models. The **cloud icon** at the input field shows whether it is active. If it does not say *Files & Tools*, click the cloud icon and select it; you can also switch it off there for a chat. In a narrow window you find this choice in the **+** menu under **Machine**.

![Files & Tools: choice at the cloud icon in the input field](images/terminal-auswahl.png)

### Difference from ChatGPT

You can choose between models from different providers (e.g. OpenAI, Google, Anthropic). Your chats, files and settings are stored by the platform that HXS runs for your company. To answer, however, your request is sent to the provider of the model you chose (more on this in sections 15 and 19).

## 2. Choosing the right model

You choose the model **on the right of the input field** (it shows the name of the current model). One model is preset (usually GPT-6.1 Terra), and the most important ones are also pinned in the sidebar on the left. The exact choice changes all the time as providers release new models. As a rule of thumb:

| Kind of model | Recognisable by | Good for |
|---|---|---|
| **Fast and low-cost** | names like *Flash-Lite*, *Luna*, *Haiku* | everyday questions, short texts, summaries, translations |
| **Strong / all-round** | names like *Terra*, *Hydrogen*, *Sonnet* | longer texts, analyses, demanding wording, code, work with tools |
| **Most capable** | names like *Sol*, *Argon*, *Opus* | difficult tasks, long documents, multi-step reasoning. Slower and more expensive |

The most capable models are usually enabled only for **power users**. Your company decides who they are.

**Order:** in the model selection and in the sidebar, the models are grouped by provider (Claude, Gemini, GPT) and, within a provider, run from **low-cost and fast** to **expensive and most capable**, e.g. Claude Haiku → Sonnet → Opus or GPT-6 Luna → GPT-6.1 Terra → GPT-6.2 Sol. The further down a model is within its provider, the stronger and more expensive it is. Your company's own assistants come at the end of the list.

Models with **(EU)** in their name are processed only in data centres in the EU (if your company has such models). A chat started with an EU model can only be continued with EU models (see section 19).

![Model selection in the input field](images/modellauswahl.png)

The short description of each model (info icon) helps you choose. Start with the preset model and only switch if the result does not fit. You can also switch models in the middle of a chat.

### What a request costs

Providers charge by **tokens**. A token is part of a word; a page of text is roughly 500 to 800 tokens. You pay for everything sent to the model (your question, the chat so far, attached files, search results from the web, tool results) and for everything that comes back (the answer and, for "thinking" models, the thinking as well). Answers cost much more per token than input. Below every answer the platform shows how many tokens it used (section 16).

Prices vary widely between models. Examples (list prices in US dollars per **1 million tokens**, as of 22 December 2026, without guarantee):

| Model | Input | Answer |
|---|---|---|
| Claude Haiku 5.5 | $0.10 | $0.50 |
| GPT-6 Luna | $0.10 | $0.50 |
| Gemini 3.5 Flash-Lite | $0.30 | $2.50 |
| GPT-6.1 Terra | $1.00 | $5.00 |
| Gemini 4 Hydrogen | $1.50 | $7.50 |
| Claude Sonnet 5.5 | $2.00 | $10.00 |
| GPT-6.2 Sol | $2.00 | $10.00 |
| Gemini 4 Argon | $4.00 | $20.00 |
| Claude Opus 5.5 | $4.00 | $20.00 |


So an answer from Claude Opus costs about 40 times as much as the same answer from Claude Haiku. Current prices: [Anthropic](https://www.anthropic.com/pricing), [OpenAI](https://openai.com/api/pricing/), [Google](https://ai.google.dev/gemini-api/docs/pricing).

How to keep costs down:

- Use the fast models for everyday work and the large ones only for difficult tasks.
- Start a **new chat** for a new topic. In a long chat, the whole conversation so far is sent again with every question.
- Only attach the files the question needs.
- Switch off web search when you do not need current information.
- With tools such as Microsoft 365, ask for few, targeted results ("the 5 newest mails", not "all mails").

## 3. Searching the web

Web search is already switched on for most models. The model searches by itself when a question needs current information and gives the sources as links.

- To switch it on or off: the **Web Search** switch in the **+** menu (see section 1).
- Tip: write "Research on the web …" explicitly if you want to be sure it searches for current information.

> Example: *Research on the web the most important changes to the commuter allowance in 2026 and name the sources.*

## 4. Working with files

Drag a file into the chat window or attach it with the **plus icon**. PDF, Word, Excel, PowerPoint, text, images, Outlook messages (.msg), OpenDocument text (.odt) and e-books (.epub) all work, for example.

- The model reads the file itself when needed, long documents completely, and names the **file name as the source** in its answer. Click the source number to see the passage in the document (section 16).
- You can attach several files at once: up to 10 files per message, each up to 50 MB (your company may set other limits).
- The model can "see" images and screenshots: e.g. an error message, a chart or a handwritten note.
- The model can also read scanned PDFs (paper pages with no text in them): the platform recognises the text automatically.
- Save old Office formats (.doc, .ppt) as .docx or .pptx in Word or PowerPoint first.
- If the AI is to change a file (e.g. add a column to your Excel file), it makes a copy in **Files & Tools** (section 1), edits it there and gives you the changed version to download.

> Example: *Summarise the attached contract in 10 points and highlight all deadlines.*

### Files from OneDrive and SharePoint

*Only if your company has enabled it.* You can bring files from OneDrive or SharePoint straight into the chat without downloading them first.

1. Click the **+** in the chat → **Attachments** → **Microsoft OneDrive** → **Microsoft OneDrive (work/school)**.
2. A separate window (pop-up) opens with your OneDrive and the SharePoint sites. The first time, sign in with your work account if asked.
3. Select one or more files and confirm. They appear in the chat like attached files.

![Plus menu → Attachments: Microsoft OneDrive is here](images/anhaenge-onedrive.png)

Good to know:

- You only see files that you are allowed to open in OneDrive or SharePoint.
- The file is taken into the chat as a **copy**. If someone changes the file in SharePoint later, the chat does not see the change: select the file again for the new version.
- The platform reads the file, not the model. So this works with every model that accepts files.
- If no window opens, the browser is blocking the pop-up. In Edge an icon then appears on the right of the address bar: click it, choose **Always allow pop-ups and redirects** and open the selection again (see frequently asked questions).

## 5. Microsoft 365: mail, calendar and files

*Only if your company has enabled it; often only for some users at first.*

With the **Microsoft 365** connector the AI looks up your own mail, your calendar and your files in OneDrive and SharePoint. It works with **your** rights: it sees only what you yourself see in Outlook, OneDrive or SharePoint.

**Connect once:**

1. Click the **+** in the chat → **Tools**. **Microsoft 365** is listed under **Connectors**.
2. The first time, clicking it takes you to the Microsoft sign-in (in a new tab or window). Sign in with your work account and confirm.
3. After that you can select Microsoft 365 in the **Tools** menu. Switch it on there for each chat that needs it.

![Plus menu → Tools: Microsoft 365 under Connectors](images/werkzeuge-konnektoren.png)

The platform renews the sign-in by itself. If you are asked again (e.g. after a long break or a password change), simply sign in again.

> Examples:
> *Which mails have I received since 5 pm yesterday? Sender, subject and one line of content.*
> *What is in my calendar tomorrow, and when do I have an hour free?*
> *Search OneDrive and SharePoint for the quotation for the warehouse project.*

Good to know:

- **Usually read-only:** the AI reads mail, appointments and files, but does not send mail, create appointments or change files. Some companies also enable writing on request; then say exactly what the AI should send or create, and check the draft first.
- **Only your own mailbox**, calendar and files. It cannot reach shared mailboxes or colleagues' calendars.
- **Finds files, does not read them:** the search returns names and locations. To bring a file's content into the chat, use the OneDrive selection (section 4).
- **Ask for few results:** mail lists and file searches are large. A broad file search can take a minute and cost much more than a normal question.
- Mails and file names are sent to the provider of the chosen model to answer. With models that use masking they are masked (section 15), but masking does not always recognise names in mail lists.

### Jira and Confluence

*Only for companies with Atlassian Cloud, if enabled.* The **Jira & Confluence** connector in the **Tools** menu works like Microsoft 365: the first time you sign in with your Atlassian account, after that the AI works with your Atlassian rights. It can also **write**, i.e. create tickets or change Confluence pages. So say exactly what it should create or change, and check the result in Jira or Confluence.

> Example: *Show me my open Jira tickets with priority High.*

## 6. Knowledge bases

A knowledge base is a collection of documents the model can use again and again, e.g. manuals, policies or product documentation.

- **Using one:** in the chat, type **#** and select the knowledge base, or **+ → Attachments → Attach Knowledge**. Many knowledge bases are also attached permanently to an assistant (see next section).
- **Creating and sharing** is usually reserved for **power users**: **Workspace → Knowledge → New**, give it a name and upload files. They can share the knowledge base with colleagues or groups. Everyone else uses the knowledge bases shared with them.

## 7. Your own assistants and prompt templates

Everyone can **use** assistants and templates; **creating and sharing** them is usually reserved for power users. Your company decides who is a power user.

**Assistants** (Workspace → Models → New): an assistant is a base model plus a fixed instruction ("You are our assistant for quotation texts, always answer in our company style …"), optionally with a knowledge base and tools. It then appears in the model selection and can be shared with groups. An assistant is masked like its base model (section 15). For an assistant to use Microsoft 365 in automations too, the connector must be added to the assistant (section 8).

**Prompt templates** (Workspace → Prompts): instructions used often are saved as a template. In the chat, call them with **/** and the name.

**Skills** (Workspace → Skills): written instructions the model adds for matching tasks, e.g. "How we write quotations". You select them in the **+** menu under **Skills**.

> Example of a template `/minutes`: *Turn the following notes into meeting minutes with participants, decisions and open items (who, what, by when):*

## 8. Automations and calendar

### Automations: prompts on a schedule

An automation sends a prompt to a model at fixed times, for example every Monday at 8 am. The answer lands in a chat that you read whenever it suits you. This gives you recurring research, summaries or reminders without having to think of them each time.

**Creating one:**

1. Click your profile picture at the bottom left, open **Automations** and click **+** at the top right.
2. **Create with chat**: you describe in a chat what should happen and how often ("Send me a weekly review every Monday at 8 am about …"), and the AI sets up the automation for you.
   **Create manually**: you fill in the form yourself.
3. Check the details and save.

![Automations: overview with three examples and the menu "Create with chat" / "Create manually"](images/automatisierungen.png)

**The fields in the form:**

| Field | Meaning |
|---|---|
| **Schedule** | From when, how often (daily, weekly, monthly …), on which days and at what time. Weekdays and weekends can have different times. |
| **Expires** | Optional: the date from which the automation stops running, e.g. at the end of a project. |
| **Prompt** | The instruction sent to the model each time. Write it as you would type it in the chat. |
| **Model** | Which model answers. For research with web search the fast models are usually enough. |
| **Destination** | **New chat** (each run in a chat of its own) or **Ongoing chat** (all runs one below the other in one chat, good for tracking changes). |
| **Status** | Switch it on and off without deleting it, e.g. during your holiday. |

The **▷** button (*Run now*) at the top right tries an automation straight away. **Run history** shows when it ran and whether it worked.

![An automation in detail: schedule, prompt, model and destination](images/automatisierung-editor.png)

**Ideas for automations:**

> **Weekly review** (Mondays, 8 am): *Research on the web the most important news about electric mobility in Austria from the last week and summarise it in 5 points with sources.*

> **Industry news in the morning** (Monday to Friday, 7:30 am): *Find the three most important news items from yesterday in the Austrian construction industry and summarise each in two sentences with the source.*

> **Daily summary** (weekdays, 4 pm): *Summarise today's press releases from [company/authority] and highlight everything that concerns our industry.*

> **Monthly reminder** (on the 1st of the month, 9 am): *Remind me in a friendly way to submit my travel expense report for last month, and give me a short checklist of the receipts I need.*

> **Law and standards monitor** (weekly): *Have there been any changes to [law/standard] since last week? If not, only answer "No changes".*

**Good to know:**

- Each person can have up to **5 automations**, running at most **once an hour**.
- Each run costs about as much as a normal question with tools. An automation that runs every working day is about 20 questions a month.
- The automation runs on the server, even when your computer is off. You find the result in your chats.
- An automation uses the tools of the **model** it runs on, not the switches from a chat. A morning briefing from mail and calendar therefore needs an assistant with Microsoft 365 added (ask your power users or your IT department).
- Say in the prompt what the result is for and how long it should be. A prompt that works well in a single chat also works well in an automation.

### Calendar

Under **Calendar** (profile picture at the bottom left) you enter your own appointments and reminders and can subscribe to public calendars through an iCal link (read-only). This calendar is **not** connected to your Outlook calendar; you look up your Outlook appointments through Microsoft 365 (section 5).

## 9. Creating and editing images

1. Switch on **Image** with the **+** at the input field. Without the switch, some models only describe the image or draw a simple graphic as code.
2. Describe the image you want as precisely as possible: subject, style, colours, format.
- Editing: attach an image and describe what should change ("white background", "remove the logo").

> Example: *Create an image: a modern, bright office with a view of Vienna's city centre, a laptop on the desk, a friendly atmosphere.*

![Generated image in the chat](images/bild-erstellen.png)

Note: providers restrict images of people, brands and logos. Check image rights before you use images externally.

## 10. PowerPoint presentations

The platform creates real PowerPoint files (.pptx) to download.

**New presentation:**

> *Create a PowerPoint presentation with 8 slides on "Introducing AI in customer service": title, starting point, 3 use cases, benefits in numbers, roadmap, next steps.*

![PowerPoint file to download in the chat](images/powerpoint.png)

**In your company design:** the platform creates presentations in its own neutral design. Apply your company template (slide master, fonts, colours) afterwards in PowerPoint:

1. Have the platform create the presentation and download it.
2. In PowerPoint, open a new presentation from your company template and take over the slides: **Home → New Slide → Reuse Slides**, with "Keep source formatting" switched off.

Tips: agree on content and outline in the chat first, then have the presentation created. Do the fine-tuning (images, exact positions) in PowerPoint afterwards.

## 11. Word documents and e-mails

**Word:** below every answer there is an **"Export to Word"** button. You get the answer as a formatted .docx file with headings, lists and tables.

- Your own Word templates (.dotx) are not used. For letters in your company layout, export the text and paste it into your template.

**E-mails:** if you ask for an e-mail, it appears as a card that you can edit, copy or download as an .eml file and open in Outlook.

> Example: *Write a friendly e-mail to a customer saying the delivery is delayed by one week, with an apology and the new date 14 November.*

## 12. Diagrams and analyses

**Flowcharts, org charts, timelines:** ask for a **Mermaid diagram**. It is drawn directly in the chat.

> Example: *Draw a Mermaid diagram of our holiday request process: request, check by the team lead, approval or query, entry in the calendar.*

![Mermaid diagram in the chat](images/mermaid-diagramm.png)

**Interactive graphics in the chat:** many models draw small charts, overviews or calculators right into the answer ("Show me that as a chart").

**Charts from numbers (bar, line, pie) as a file:** paste data or attach an Excel file and ask for an analysis with a chart. With **Files & Tools** the model calculates in Python and gives you the chart as an image or in an Excel file to download.

> Example: *Analyse the attached Excel table: revenue per month as a line chart and the three strongest products as a bar chart.*

## 13. Programming and creating files: Files & Tools

**Files & Tools** is a Linux environment of your own on the server. There the AI creates and edits files (Excel, Word, CSV …), runs analyses, draws charts and also runs larger scripts.

- The model writes the code, runs it and explains the result.
- **Files & Tools must be switched on for files to download** (it usually is, see section 1). If it is switched off, the AI cannot create a file.
- The AI shows the finished file directly in the chat, with a preview and a download button. You also find all your files in the **Files** side panel.
- Your files stay in your folder; nobody else can see them.
- Choose the strong models for programming and calculation tasks (see section 2). Fast models tend to sidestep and only give you code to run yourself.

> Example (Files & Tools): *Use Python to create an Excel file with sample revenue for 12 months and 3 products, including a chart, and give me the file to download.*

![Files & Tools: created Excel file with preview and download in the chat](images/terminal-excel.png)

## 14. Voice: dictation and read-aloud

- **Dictation:** microphone icon in the input field. What you say is turned into text.
- **Read aloud:** speaker icon below an answer.
- **Voice conversation:** with the call icon you talk to the model directly.

## 15. Masking personal data

*Only for models where your company has agreed masking with HXS. You recognise them by the line with the lock 🔒 below the answer.*

With these models the platform replaces personal data with placeholders **before** your request goes to the model's provider. In the answer it puts the real values back. So the provider does not see the data, and you still read the answer with the right names.

```
You write:            Write a mail to Anna Bauer, anna.bauer@example.com
The provider sees:    Write a mail to <PERSON_1>, <EMAIL_ADDRESS_1>
You read:             Hello Anna Bauer, …
```

What is masked: names, e-mail addresses, phone numbers, IBANs, credit card numbers, IP addresses, social security numbers, addresses, and passwords and keys. This applies to your messages, attached files and tool results (e.g. mails from Microsoft 365). Assistants built on a masked model are masked in the same way.

**The status line below the answer:**

- 🔒 **Masked: 2 names, 1 e-mail address**: this was replaced in your last message. The token figures follow on the same line (section 16).
- 🔒 **Masking on, nothing found**: there was nothing to mask in your last message. Names from earlier messages stay masked; they are just no longer counted.
- 🔓 **Masking off for this chat**: you have switched on *Unmasked* (see below).
- Click the line to expand it: it lists every masked value with the reason, e.g. *name "Anna Bauer": detected, confidence 85 %, German*. This shows you what was replaced and what was not.

![Answer with the status line: masked 1 name, 1 e-mail address](images/maskierung-statuszeile.png)

![Expanded status line with every masked value](images/maskierung-details.png)

**Switching masking off for one chat: the "Unmasked" switch**

Sometimes masking gets in the way, for example when researching a well-known person: the name becomes `<PERSON_1>` and the model cannot use what it knows about the person. Then switch on **Unmasked** (open lock) in the **+** menu.

- It applies only to **this chat** and only in this browser. Every new chat starts with masking again.
- Only switch it on if the chat contains no confidential personal data: with the switch on, the earlier messages also go to the provider unmasked.
- Assistants sometimes do not show the switch; then choose the base model for this question.

**Reporting errors: "Masking Wrong?"**

Below a masked answer there is a button with a closed lock: **Masking Wrong?**. With one or two clicks you report that

- something was masked that was not a name (e.g. "Outlook" was not a name),
- a name or something else (e-mail, phone, IBAN …) was not masked, or
- the answer was worse because of the masking.

Only **where** the spot is in your chat is stored, never the value itself. HXS uses this to improve recognition. After you report, a 💬 appears in the status line.

![The "Masking Wrong?" dialog](images/maskierung-feedback.png)

**Limits:**

- Recognition is automatic and not perfect. Rare names and names in tables or lists can slip through; ordinary words are sometimes taken for names.
- Masking does not replace the rules in section 19: still do not enter passwords, credentials or particularly sensitive data.
- Because the model only sees placeholders, it cannot tell, for example, whether a person is male or female. Check forms of address.

## 16. More features

- **Token display:** below every answer a line shows the tokens of the request (⬆︎) and the answer (⬇︎), how full the chat is and how long it took. So you can see when a chat is getting expensive.
- **Sources:** answers from files, knowledge bases and web pages read by the model carry source numbers in square brackets. Hover over one to see an excerpt; click to open the source next to the chat, for PDFs at the right page.
- **Long chats:** when a chat gets very long, the model summarises the older messages; the chat then shows **Context compacted**. Type **/status** to see how full the chat is. For a new topic a new chat is still better.
- **Follow-up on a passage:** select text in an answer and choose **Ask**.
- **Memory:** the AI can remember things about you (e.g. "I work in sales, keep answers short"). Manage it under **Settings → Personalization**, where you can view and delete entries. Note: memories created in a shared **folder** belong to the folder and are visible to all its members.
- **Temporary chat:** is not saved and leaves no memories. Switch it on in the model selection at the top. If you want to keep it after all, you can save it afterwards.
- **Folders:** sort chats into folders (sidebar on the left).
- **Notes:** write your own notes in the **Library** and revise them with the AI. In a chat you add them with **+ → Attachments → Attach from Library**.
- **Share a chat:** create a link from a chat's menu that signed-in colleagues can open.
- **Compare several models:** add a second model in the model selection. Both then answer the same question.
- **Rate answers:** thumbs up/down below an answer helps to improve the platform.
- **Sub-agents** (power users only): for large tasks the model can hand parts to further model runs and have them done in parallel.

## 17. HXS add-on features at a glance

Besides the features of Open WebUI, HXS sets up add-on features (plugins) of its own on the platform. Some are available everywhere, others only if your company has enabled them.

| Feature | Where you see it | Available |
|---|---|---|
| **Export to Word** | button below every answer (section 11) | everywhere |
| **E-mail card** | when you ask for an e-mail (section 11) | everywhere |
| **PowerPoint** | when you ask for a presentation (section 10) | everywhere |
| **Copy file to Files & Tools** | in the background, when the AI is to change an attached file (section 4) | everywhere |
| **Token display** | line below every answer (section 16) | everywhere |
| **Markdown repair** | in the background: fixes broken tables and lists in answers | everywhere |
| **Model switch after tools** | in the background: you can switch models even after another model has used tools | everywhere |
| **Masking**: status line, *Unmasked* switch, *Masking Wrong?* | below the answer and in the **+** menu (section 15) | models with masking |
| **Data zone guard** | message when an EU chat is to continue with a model outside the EU (section 19) | companies with EU models |
| **OneDrive and SharePoint selection** | **+ → Attachments** (section 4) | once enabled |
| **Microsoft 365** (mail, calendar, file search) | **+ → Tools** (section 5) | once enabled |
| **Jira & Confluence** | **+ → Tools** (section 5) | once enabled, Atlassian Cloud only |

## 18. Writing good prompts

1. **State the goal:** what should come out at the end? ("an e-mail", "a table", "5 ideas")
2. **Give context:** for whom, what for, what background? Rather too much than too little.
3. **Set the form:** length, tone, structure ("max. 150 words", "informal", "as a table").
4. **Show examples:** one example of the style you want works better than any description.
5. **Refine:** the first answer is a draft. Say exactly what should be different.

AI can be wrong and make up facts. Check important statements, figures and quotes, especially before you pass them on.

## 19. Data protection and confidentiality

- HXS runs the platform for your company. Other users cannot see your chats unless you share them yourself.
- To answer, your input is sent to the provider of the model you chose (e.g. OpenAI, Google, Anthropic). According to their terms for business customers, the providers do not use this data to train their models.
- With models that use **masking**, names, e-mail addresses and similar data reach the provider only as placeholders (section 15).
- Models with **(EU)** in their name are processed only in the EU. So that a chat does not leave the EU by mistake, a chat that used an EU model can only continue with EU models. If you choose another model, the message *"This chat used … Please start a new chat …"* appears: start a new chat for that model.
- **Connectors** (Microsoft 365, Jira & Confluence) work with your own rights. What they find goes to the model's provider like your messages.
- **Do not enter:** passwords, credentials, credit card and bank details, or special categories of personal data (e.g. health data), unless your company explicitly allows it. This also applies when masking is on.
- Personal data of customers or colleagues only as far as the task needs it. Often it is enough to replace names ("Customer A").
- Your company's internal policies on using AI apply. If in doubt, ask your IT department or your data protection officer.
- AI results are suggestions: you are responsible for how you use them.

## 20. Frequently asked questions

**I cannot see a model or feature from this guide.**
Your company enables models and features. Contact your IT department.

**I cannot create an assistant, knowledge base or template.**
That is usually reserved for power users. Your company decides who they are.

**The answer is cut off or stops.**
Write "continue", or regenerate the answer with the arrow icon. In very long chats, a new chat helps.

**The AI says it has created a file, but I cannot download it.**
Check at the cloud icon that **Files & Tools** is switched on, and have the file created again. If the file only appears as text or a link without a download: write "Show me the file".

**The model does not know about current events.**
Switch on web search or write "Research on the web …".

**The answer shows `<PERSON_1>` instead of a name, or the model does not know a well-known person.**
That is masking (section 15). Normally the platform puts the names back into the answer. If the model needs the real person (e.g. for research), switch on **Unmasked** in the **+** menu. Report recognition errors with **Masking Wrong?**.

**When I switch models, "This chat used … Please start a new chat" appears.**
The chat ran on an EU model and must not continue with a model outside the EU. Start a new chat for the other model.

**Nothing happens when I click OneDrive.**
The browser has blocked the pop-up window. In Edge (and Chrome) an icon on the right of the address bar shows this: click it, always allow pop-ups for the platform's address and open the selection again.

**Microsoft 365 or Jira & Confluence asks me to sign in again.**
The sign-in has expired. In the **+** menu under **Tools**, click the connector and sign in again.

**I cannot get in any more.**
Sign-in uses your Microsoft work account. After an update of the platform you sometimes have to sign in again. Contact your IT department if sign-in does not work there or you have no access to the platform.
