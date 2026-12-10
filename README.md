<h1 align="center">
  <img src="./docs/zetta-banner.gif" width="960" alt="Zetta &amp;&amp; Hikka AI">
</h1>

<p align="center">
  <strong>A multi-model AI toolkit for Telegram and Hikka</strong>
</p>

<p align="center">
  <strong>English</strong> · <a href="./README.ru.md">Русский</a> · <a href="https://t.me/hikkagpt">Telegram project channel</a>
</p>

Zetta started as a Telegram bot that put many language models behind one chat interface. It grew into a collection of Python modules for [Hikka](https://github.com/hikariatama/Hikka), a Telegram userbot. The modules let people call an assistant by name, send it a voice message, ask how Hikka worked, or request a small Python module directly from a conversation.

> [!NOTE]
> **Historical project.** Development has ended. The source is available under the [MIT license](./LICENSE). Features that depend on external model APIs may no longer work.

## From a Telegram bot to a Hikka toolkit

The original bot supported conversation history and saved personas. Each persona combined a name with a system prompt, so a user could switch to a role such as a math tutor. Its catalog grew from **20–40 models** to **70 at its peak** and later settled at **just over 50**. The bot eventually supported incoming files and photo albums and could produce Excel spreadsheets, Word documents, and presentations.

The project channel passed **200 subscribers**. As people in the Hikka community began using Zetta, I built a version that could work inside the conversations they already had on Telegram. This repository preserves those Hikka modules and the reference material that powered them.

## Teaching models about Hikka

The models I had access to struggled to write modules using the Hikka library. I gathered and maintained the reference material myself, split it into sections, and gave each model pass a different part of the documentation. Each pass could build on the previous answer without having to fit the entire reference into a single prompt.

- **`.aisup`** used up to four passes to answer questions about Hikka.
- **`.aicreate`** drafted a module, ran two model review passes, and returned the extracted Python code as a `.py` file in Telegram. The workflow could produce small modules such as a calculator or a message animation.

## Modules

| Module | What it did |
| --- | --- |
| [Zetta · AI Models](./Zetta%20-%20AI%20models.py) | The main module. Model selection, saved personas, voice transcription, call-by-name in chats, and the Hikka help and code-generation commands. |
| [Zetta · AI Assistant](./Zetta%20-%20AI%20Assistant.py) | A private-message assistant with separate conversation history per chat and controls for who could receive replies. |
| [AnonGPT](./AnonGPT.py) | A conversation experiment that grouped short messages into one turn, waited for pauses, and could split a reply across several messages. |
| [AI-support-Hikka](./AI-support-Hikka.py) | The original Hikka help module. Its core workflows later became part of AI Models. |

## Historical module command

For an existing Hikka setup:

```text
.dlmod https://raw.githubusercontent.com/Chaek1403/Zetta-Hikka-AI/refs/heads/main/Zetta%20-%20AI%20models.py
```
