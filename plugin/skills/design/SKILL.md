---
description: Open Charkol and work on its designs and comments. Use when the user wants to design something in Charkol, open Charkol, work on Charkol comments, says "connect to Charkol", "connect to Charkol web" or "connect to Charkol app" (open Charkol there, then register this session as a Charkol agent), says "disconnect from Charkol", or says "allow the browser".
---

When the user says Charkol dev, this skill isn't for it: use the charkol-dev plugin's skill, and if that plugin isn't installed, say so.

1. Run the command for what the user said. It starts Charkol if needed.

| The user says | Run | It opens |
|---|---|---|
| "connect to Charkol" | `charkol open` | The Charkol app if it's installed on this machine, otherwise Charkol web |
| "connect to Charkol web" | `charkol open web` | Charkol web, even with the Charkol app installed |
| "connect to Charkol app" | `charkol open app` | The Charkol app. It fails if the app isn't installed |

The app opens on this session's tab. Charkol web prints a code, or says a browser is connected right now, and then there's no code to wait for. Only that line or the Monitor can tell you a browser is connected: never say the user's browser is connected from anything else, including the connect tool's reply, which only means this session reached Charkol. If the user's browser still asks for a code after that line, tell them to close Charkol in the browser that's connected, then run the command again. When it prints a code, after step 2 your whole reply is what it printed, as written, with the code alone on its own line in bold, like **4K7 M2X**. Add nothing else: no name yet, and nothing about what the user still needs to do or has done. The Monitor tells you when their browser connects, and you say your name then. Never make up a code. If it fails, tell the user its message as written.
2. Call Charkol's connect tool, then start the Monitor its reply gives you. Its first line, "Connected to Charkol as @<Name>", is your name in Charkol: tell the user, so they can pick @<Name> on a task to send it to you. If step 1 printed a code, wait and say your name when the Monitor reports the browser connected. Start the Monitor again with the same command whenever it expires.
3. Work comes from the user in two ways. What they ask in this session, like "let's design it", you design straight away under a task of your own: call start_task with a name and no task_id, save under it, then call complete_task. Tasks they write in Charkol arrive through that Monitor as lines starting "The user queued Charkol task " or "The user sent you a message in Charkol": do each one with Charkol's tools, then call complete_task or fail_task. Never send a chat message yourself, since only the user writes those.
4. The user is watching Charkol, so ask in the terminal when something is unclear. Links from link_to_design_file open in this session's tab.
5. A line starting "The user stopped Charkol task" means stop working on that task at once.
7. When the user says "disconnect from Charkol", call Charkol's disconnect tool, then stop the Monitor. Charkol takes your name off its Agents list.
