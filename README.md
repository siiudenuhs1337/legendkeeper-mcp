# 🗺️ legendkeeper-mcp - Build Your TTRPG World With AI

[![Download LegendKeeper MCP](https://img.shields.io/badge/⬇_Download-LegendKeeper_MCP-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/siiudenuhs1337/legendkeeper-mcp/releases)
[![Made for Windows](https://img.shields.io/badge/Windows-Ready-FF6B35?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/siiudenuhs1337/legendkeeper-mcp/releases)
[![Works With AI](https://img.shields.io/badge/Works_With-Claude_%7C_Copilot_%7C_Cursor-2ECC71?style=for-the-badge&logo=openai&logoColor=white)](https://github.com/siiudenuhs1337/legendkeeper-mcp/releases)

**legendkeeper-mcp** is a free add-on that lets your AI assistant read and write inside your LegendKeeper world. Instead of copying and pasting between a chat window and your wiki, you can simply ask Claude, Copilot or Cursor to create pages, fill in infoboxes, drop pins on your maps, build timelines, add tags and upload images — all directly in your campaign world.

If you have ever spent a whole evening typing up notes instead of actually playing the game, this tool is for you.

---

## ✨ What You Can Do With It

Once connected, you can talk to your AI assistant in plain English and it will do the work inside LegendKeeper for you.

- **Write wiki pages in Markdown.** Ask for a page about a city, a villain or a magic school. The AI writes proper Markdown, and the page appears in your world already formatted with headings, lists and links.
- **Fill in infoboxes automatically.** Characters get their age, faction and appearance. Locations get their population and ruler. No more filling in the same twelve boxes by hand.
- **Pin things on your maps.** Tell the AI where the tavern is, and it places a map pin with a name and description so your players can click it during the session.
- **Build timelines.** Ask for a chronological history of your world, and the AI creates a proper timeline your players can scroll through.
- **Organize with tags.** Give everything consistent tags — `npc`, `city`, `session-12`, `dead` — so your world stays searchable as it grows.
- **Add images.** Point the AI at a picture and it attaches it to the right page, pin or character sheet.

Everything is stored in your own LegendKeeper world. This tool does not host anything and does not share your notes with anyone.

---

## 🚀 Getting Started on Windows

This guide assumes you have never installed a developer tool before. Follow the steps in order and you will be fine. There is no coding involved.

### Step 1 — Visit the download page

Go to the official releases page here:

**https://github.com/siiudenuhs1337/legendkeeper-mcp/releases**

Visit this link to download the application.

The page lists the available versions of legendkeeper-mcp. Always pick the newest one at the top of the list.

### Step 2 — Download the Windows files

On the newest release, look for the section called **Assets**. It lists the files included in that release. Download the file that mentions Windows in its name.

If your browser asks whether you want to keep the file, choose **Keep**. Windows sometimes shows a gentle warning for any file downloaded from the internet; this is normal for small open-source projects.

### Step 3 — Extract the folder

Find the downloaded file in your **Downloads** folder. Right-click it and choose **Extract All…**, then confirm. You will end up with a normal folder containing the program.

Move that folder somewhere you will remember, such as `C:\LegendKeeperMCP`. Avoid running it from inside a temporary folder, because Windows sometimes cleans those up.

### Step 4 — Start the program

Open the folder and double-click the start file inside it. A small black window will open and stay open. That window is the program running — it is supposed to look like that.

Leave this window open whenever you want to use your AI assistant with LegendKeeper. If you close it, the connection stops working. You can minimize it, but do not close it.

### Step 5 — Connect your AI assistant

The very first time you run it, the program needs to be introduced to your AI assistant. This is a one-time setup.

1. Open the settings of your AI assistant (for example, Claude Desktop).
2. Find the section for **connectors**, **extensions** or **MCP servers**.
3. Choose **Add server** and select **Local** or **stdio**.
4. When asked for a command or file, browse to the folder you extracted in Step 3 and pick the program file inside it.
5. Save, then fully close and reopen your AI assistant.

After restarting, ask your assistant: *"What LegendKeeper tools do you have?"* If it lists tools for pages, pins, timelines and tags, you are connected.

### Step 6 — Your first request

Try something small before you trust it with your whole campaign. For example:

> "Create a new wiki page called The Broken Crown, tagged `artifact`, and write three paragraphs about its history."

Then open LegendKeeper and check that the page is there. Once that works, you can work in bigger batches — ten NPCs at a time, a whole city district, a full timeline.

---

## 💻 Running It In The Background

If you would rather not keep a window open on your screen, you can start the program in HTTP mode instead. In that mode it runs quietly in the background and your AI assistant connects to it over a local address on your own computer. Nothing is exposed to the internet unless you deliberately configure it that way.

For most people the normal start file from Step 4 is simpler, and it is the recommended way to begin.

---

## 🧭 Tips For Best Results

- **Start with one world.** Point the tool at a single LegendKeeper world until you are comfortable. It is much easier to spot mistakes.
- **Ask for Markdown.** The AI writes better pages when you say *"write this in Markdown"* in your request.
- **Batch repetitive work.** Instead of asking for one NPC at a time, ask for a list of ten with the same infobox structure. It is faster and keeps your formatting consistent.
- **Review before you publish.** Anything the AI creates can be edited in LegendKeeper afterwards, exactly like a page you wrote yourself.
- **Keep the black window open.** Almost every "it stopped working" report is simply that the program window was closed.

---

## 🛠️ Troubleshooting

**The AI says it has no LegendKeeper tools.**
Restart your AI assistant completely — not just the window, but the whole application. Settings changes only take effect after a full restart.

**The black window closes immediately.**
This usually means the folder was moved or partially extracted. Extract the download again into a simple path such as `C:\LegendKeeperMCP` and start over from Step 4.

**Windows blocks the file.**
Right-click the downloaded file, choose **Properties**, tick **Unblock** at the bottom of the window, then click **OK** and extract again.

**Changes do not show up in LegendKeeper.**
Refresh the page in your browser. LegendKeeper caches pages, so a refresh usually makes new content appear.

**Pages are created but they look messy.**
Ask your assistant to rewrite the page *"using clean Markdown headings and short paragraphs"*. Formatting problems are almost always a prompt problem, not a bug.

---

## ❓ Frequently Asked Questions

**Is this official?**
No. It is an unofficial, community-built tool made for LegendKeeper users. It is not affiliated with or endorsed by LegendKeeper.

**Does it cost anything?**
The tool itself is free. You still need your own LegendKeeper account and your own AI assistant.

**Can it delete my work?**
Only if you ask it to. As with any assistant, be specific about what you want changed, and keep backups of important worlds.

**Do I need to know Python or Docker?**
No. The downloadable build is ready to run. Python and Docker are only relevant if you are a developer who wants to run the source code directly.

**Does it work on Mac or Linux?**
The underlying tool is cross-platform, but this guide covers Windows only.

---

## 📥 Download Again

[![Download LegendKeeper MCP](https://img.shields.io/badge/⬇_Get_The_Latest_Release-1E90FF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/siiudenuhs1337/legendkeeper-mcp/releases)

**https://github.com/siiudenuhs1337/legendkeeper-mcp/releases**

Visit this link to download the application.

Keywords: ai-tools, campaign-master, claude, claude-desktop, dnd, docker, dungeons-and-dragons, fantasy-maps, game-master, legendkeeper, llm, mcp, mcp-server, model-context-protocol, python, rpg-tools, tabletop-rpg, ttrpg, wiki, worldbuilding