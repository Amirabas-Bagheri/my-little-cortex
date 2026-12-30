<div align="center">

# My Little Cortex

**An AI agent for Windows. It writes code, finds files and works inside your apps.**

[**⬇ Download for Windows**](https://github.com/Amirabas-Bagheri/my-little-cortex/releases/latest) · [راهنمای فارسی](README.fa.md) · [How to install](HOW-TO-INSTALL.en.txt)

![My Little Cortex](images/banner-en.png)

</div>

Tell it what you need in plain words, in Persian or English, and it does the work on your own computer. The program is free. The AI itself runs at a service of your choice and needs **your own API key**: OpenAI (GPT), Anthropic (Claude), Groq (with a free plan), AvalAI or Hormoz. [How to connect](#connect-your-ai).

## Beside your code in VS Code

It sees the open file and the lines you selected, reads errors, and works with Git and GitHub.

![Inside VS Code](images/vscode-en-light.png)

## A small bar above everything

![Floating bar](images/floating-bar-en.png)

## Plans, runs, checks

It shows its steps, and by default it asks before it changes files or runs commands.

![A task from plan to result](images/chat-en-light.png)

## What it can do

| Area | Abilities |
|---|---|
| **Files** | Finds files and folders on all drives, even with spelling mistakes or English names typed in Persian letters. Reads, creates, edits, moves and deletes files. |
| **Code** | Writes programs, runs and tests them, finds bugs and fixes them. Keeps a backup before each edit, so a change can be undone. |
| **VS Code, Git and GitHub** | Opens beside your code, sees the open file and the selected lines, reads errors, shows differences, commits, pushes, and works with issues and pull requests. |
| **Web** | Searches, reads pages and datasheets, downloads files. |
| **Word, Excel, PowerPoint** | Creates and edits documents, tables and slides in the open file. |
| **KiCad** | Draws schematics, places parts, routes the PCB, runs ERC/DRC and exports Gerber files. |
| **Blender** | Modelling, materials, lighting, animation and rendering. |
| **SolidWorks** | Parts, assemblies and drawings in the open window. |
| **Python** | Calculations, data and charts. |
| **PDF and pictures** | Reads the text and pages of PDF files and looks at pictures. |
| **Screen and programs** | Looks at the screen and runs programs in the background. |
| **Skills and memory** | You can teach it your own way of working, and it remembers what you ask it to remember. |

Office, KiCad, Blender, SolidWorks and VS Code are not included. Each ability works when that program is installed on your computer. The **Tools** page shows what was found. The installer installs only My Little Cortex; Python is not needed.

Automatic PCB routing uses the free program [Freerouting](https://github.com/freerouting/freerouting) (GPL-3.0). The first time you route a board, My Little Cortex asks for your permission and downloads it from its official page (22 MB). Without it, the board is made without routing.

**My Little Cortex is free.** All parts are open, without a limit. Only the AI service needs your own API key ([how to connect](#connect-your-ai)).

## Connect your AI

My Little Cortex works with the AI service you choose. Create an API key there, then open **Settings**, press **Add** next to the service, paste the key and save it. **Test** shows whether it works. You can add several services and switch between them at any time.

| Service | Models | Cost | Create a key |
|---|---|---|---|
| **OpenAI** | GPT | Paid by usage | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| **Anthropic** | Claude | Paid by usage | [platform.claude.com/keys/api-keys](https://platform.claude.com/keys/api-keys) |
| **Groq** | Open models such as gpt-oss and Qwen | Free plan with limits per minute and per day | [console.groq.com/keys](https://console.groq.com/keys) |
| **AvalAI** | GPT, Claude, DeepSeek | Paid by usage, in Iranian rials | [chat.avalai.ir](https://chat.avalai.ir/platform/api-keys) |
| **Hormoz** | GPT, Claude, DeepSeek | Paid by usage, in Iranian rials | [app.hormouz.net](https://app.hormouz.net/keys) |

**Do ChatGPT and Claude subscriptions work?** Not by themselves: you always need an API key, and the API is billed separately.

- **ChatGPT Plus and Claude Pro** do not include API credits.
- Some larger plans include monthly API credits that you have to claim first: [ChatGPT Pro and Business](https://help.openai.com/en/articles/20001626-api-credits-benefit-for-eligible-chatgpt-subscriptions), [Claude Max, Ultra and Team](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans). Their terms can change.

OpenAI and Anthropic do not offer their services in every country. **Just want to try it?** Start with Groq's free plan; for longer tasks the paid models are stronger.

Treat an API key like a password: never share it or post it in a screenshot.

![Night and day, Persian and English](images/night-and-day.png)

## How to use it

1. **Add an API key**, as described in [Connect your AI](#connect-your-ai).
2. **Choose a model** from the model menu.
3. **Choose a project folder** if you want to work on a project.
4. **Write your request** and press `Enter`. `Shift + Enter` starts a new line.
5. **Answer its questions.** Before sensitive work it shows what it is about to do and waits for your permission.

### Examples

- "Find the invoice I downloaded last week."
- "Write a Python program that renames these photos by date, then test it."
- "Make a 6-slide presentation about solar energy in PowerPoint."
- "Draw the schematic and PCB of a 5 V to 3.3 V supply in KiCad."
- "Read the errors in this project and fix them."

### Access levels

| Level | Meaning |
|---|---|
| **Always ask** | Asks before everything. Best for getting started. |
| **Free reading** | Reads files and the web freely; asks before changes and commands. |
| **Free project edits** | Edits freely inside the project folder only; asks before commands. |
| **Full access** | Asks only before deleting and other sensitive work. |

### Good to know

- **Edit** and **Try again** below a message change it or ask once more. What came after it is removed from the chat.
- `Esc` shrinks the window to a small bar. Write in the bar and a small chat opens right above it; `Esc` closes it again.
- Language (Persian/English), dark or light theme, animation, sounds and notifications are in **Settings**.
- To use it in VS Code, open the **VS Code** page and press **Add to VS Code**.

## Privacy

- API keys and chats stay on your computer. Keys added in Settings are encrypted by Windows.
- Once a day the program looks at its download page on GitHub for a newer version. It sends nothing about you, installs nothing by itself, and can be switched off in **Settings**.
- Your messages, and the contents of files the assistant reads, are sent to the AI service you chose. Do not give it files that must not leave your computer.
- AI can make mistakes. Check important results yourself, especially circuits, calculations and files you will publish.

## Support the maker

If the program is useful to you, you can support its maker with any amount. It is entirely optional.

Card number: **6104 3386 7260 5660** · Bank Mellat · in the name of Amirabbas Bagheri

## Licence

Copyright (c) 2026 Amirabbas Bagheri. All rights reserved. See `LICENSE.txt`.

---

<p align="center"><b>Design by Amirabbas</b></p>
