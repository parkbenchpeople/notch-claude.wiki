# Why I built Notch Claude

I spend a lot of my day with Claude Code running in the background. I'd give it a task, switch to email or a document, and then forget to check back. Sometimes it had been waiting ten minutes for me to say "yes, you can run that". Sometimes it had finished long ago.

Then I came across [Touchbar Claude](https://github.com/nokzon/touchbar-claude) by Janelle Tan. It puts a tiny pixel Claude on the MacBook Touch Bar that shows what Claude Code is doing: hammering away while it works, shrugging when it needs you, celebrating when it's done. I loved it immediately. Only problem: my MacBook doesn't have a Touch Bar. It has a notch.

So I thought: what if that little guy lived next to the notch instead? It's right where your eyes go anyway, and it's mostly just sitting there doing nothing.

## What it does


<img width="640" height="360" alt="Notch Claude (minimal)" src="https://github.com/user-attachments/assets/a6bd91e1-e04a-45ee-9694-1971f6166953" />

Notch Claude puts the same pixel Claude next to your notch, and it follows along with whatever Claude Code is doing:

- **Ready:** it breathes and blinks, quietly waiting for your next prompt.
- **Building:** it hammers. On the right you see how long it's been working, or how far it is through its task list ("3/7").
- **Needs you:** it shrugs with a little question mark, and the notch pops open so you actually notice.
- **Done:** a happy stomp and a check mark, with how long it took.
- **Error:** it shakes, slumps and tells you in plain words what went wrong.
- **Out of tokens:** it falls asleep and counts down to when your limit resets.

When Claude starts subagents, small coloured helpers join in and hammer along next to it. When your context or usage runs low, it starts to sweat. Hover over the notch and it opens up with the details: the model, how much context is used, your usage, and which session it's about. Click it and you're back in that session.

My favourite part is that when Claude asks permission to run something, you can answer **Allow** or **Deny** right in the notch. No more hunting for the right terminal window.

## How it came together

I'm not a Swift developer. I built this in a single evening together with Claude: I described what I wanted, looked at what other notch apps do well (especially [Atoll](https://github.com/Ebullioscopic/Atoll)), and we went back and forth until it worked on my Mac.

It keeps Touchbar Claude's original hooks and pixel drawing almost untouched, so all the credit for the character and its animations goes to Janelle. The notch window comes from [DynamicNotchKit](https://github.com/MrKai77/DynamicNotchKit) by Kai Azim. What I added is the move to the notch, the extra states, Allow/Deny, the helpers and a settings window to turn it all on or off.

## Good to know

- It works with Claude Code in Terminal and in the Claude desktop app. Usage limits only show up for Terminal sessions, because that's the only place Claude Code shares them.
- It doesn't react to regular Claude chats, only to Claude Code sessions.
- It only shows while a Claude Code session is open, so your notch stays clean the rest of the time.
- The Claude Code docs don't say whether the terminal shows its own permission prompt while the notch is waiting for your answer. If yours sits there quietly, click "Answer in Terminal" or set a shorter wait in Settings.

This is a side project, built for my own workflow. If it's useful to you too, great. Issues and ideas are welcome.

*Sander, Parkbench People*


