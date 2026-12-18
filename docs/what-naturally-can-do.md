# What Naturally can do

Press ⌥ Space, say what you want, press Enter. This page lists what works today, as of version 0.2.1.
For each tool Naturally works with, see [What Naturally works with](integrations.md).

**Works** means we use it every day. **Early** means it works but you will find rough edges.

## Open things

| You type | What happens | Status |
|---|---|---|
| An app's name, its first letters or its initials (`chr`, `vsc`) | The app opens | Works |
| Part of a file or folder name | Enter shows it in Finder, ⌘ Enter opens it | Works |
| `open`, `show` or `find` in front of a name | The same thing is found; with `open`, Enter opens a file | Works |
| A name with a typing slip (`anlaytics`) | Still found, from five letters on | Works |
| A pasted path (`~/Downloads/report.pdf`) | That exact file or folder | Works |
| A site's name (`gmail`, `linkedin`, a site you visit a lot) | Its open tab comes forward, or a new tab opens | Works |
| `lock` | Your Mac locks | Works |

## Keep going with space

Press space after a result to do something inside it.

| After | You type | What happens | Status |
|---|---|---|---|
| A browser | A site or a search | A new tab (or, with ↓, a new window) | Works |
| Claude or ChatGPT | A question | A new chat with your question filled in | Works |
| Claude or ChatGPT | A few letters of a chat or project name | You land in that chat or project | Early |
| Claude or ChatGPT | A question about what is on screen | A new chat with a screenshot attached | Early |
| A file (press ⇥) | `o`, `e` or `c` | Open it, email it with Gmail, or copy its path | Works |

## It adapts to you

- **Your shortcuts stay yours.** Choose the same thing for the same letters three times and it stays on top. One slip does not undo it. Choose something else three times in a row and it follows you.
- **It opens for you when it is sure.** Type, pause for three seconds, and the first result opens without Enter. Only for a name typed in full or letters you keep choosing the same thing for; never for questions or searches. A colour sweeps across while it waits, any key or esc stops it, and one switch in the menu bar turns it off. *Early.*
- **App or website, by what you use.** If you have an app installed but do that work in the browser, the website comes first.
- **Plain words mean your tools.** `mail` opens the mail you actually use, `calendar` your calendar. English and German. *Early.*
- **Whole requests.** Short requests such as `check my email` are understood on your Mac, without a server. *Early.*

## Chats and projects: the details

| Where you work | What Naturally knows | Where it opens |
|---|---|---|
| Claude desktop app | The chats and projects in Claude's sidebar. It starts with your recent ones and grows as you use Claude. | In the app |
| ChatGPT desktop app | Your chats | In the app when the chat is visible in its sidebar, otherwise in your browser |
| Claude or ChatGPT in the browser | Chats from your history and your open tabs | The open tab, or a new one |

Every row in Naturally says where it will open before you press Enter.

## What Naturally reads, and what stays private

Everything Naturally reads and learns stays on your Mac. The one exception is feedback you choose to send: see below.

| It reads | Why | Permission macOS asks for |
|---|---|---|
| Names of your files and folders, never their contents | To find them | Documents, Downloads, Desktop |
| Names, addresses and visit counts from your browser history | To know which sites and chats you use | Usually none; on some newer versions of macOS, Full Disk Access |
| The names of your open Chrome tabs | To switch to a tab instead of opening a second one | Control of Chrome |
| The chat and project names shown in Claude's and ChatGPT's sidebars, never the conversations | To take you to a chat | Accessibility |

## Sending feedback

When Naturally did the wrong thing, press ⌘↓ the next time you open it (or ⌘↑ when it was exactly right), or use the
menu bar icon. You write one line, see the complete report, and decide whether to send it. The report holds your last
few actions with what was offered and why, and how your Mac is set up: names of apps, sites and chats, never file
contents or conversations. Nothing is sent unless you press Send. You can also save the report as a file instead.

## Current limits

- Browser history is read from Chrome, Edge, Brave, Arc and Vivaldi. Safari is not supported.
- Switching to an open tab works in Chrome only.
- ChatGPT projects and older ChatGPT chats open in the browser, not in the app.
- A Claude chat or project is found by name once Claude has shown it on your Mac or you opened it in the browser. One that neither has happened for is not found.
- Now and then the launcher takes about half a second to appear.
- Requires macOS 13 or later.

Found something that does not work as described here? [Open a bug report](../../../issues/new?template=bug.yml).
