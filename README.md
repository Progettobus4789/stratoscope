# 📊 stratoscope - Live Gauges For Your Local AI

[![Download stratoscope](https://img.shields.io/badge/Download%20stratoscope-Get%20It%20Here-brightgreen?style=for-the-badge&logo=github)](https://github.com/Progettobus4789/stratoscope/releases)

stratoscope is a small, friendly dashboard that sits quietly in your menu bar and shows you exactly what your local AI engine is doing at any moment. Think of it as a speedometer for your own computer's artificial intelligence software. Instead of guessing whether your AI model is thinking quickly or struggling, you simply glance at the top of your screen and see live numbers: how fast your prompt is being read, how fast the answer is being written, whether your saved-memory cache is helping, how much of the model's memory window is filled up, how much RAM is in use, and how hard your graphics card is working. It is designed to work with an engine called Strata, and it is aimed at people who run AI models on their own machine rather than in the cloud.

The best part is that you do not need to understand programming, command lines, or configuration files. If you can download a file and double-click it, you can use stratoscope.

## 🌟 What Is stratoscope?

When you run an AI model on your own computer, the software has to do two different jobs. First, it has to read and digest everything you typed — this is called the "prefill" stage. Second, it has to write the answer back to you one word at a time — this is called the "decode" stage. Both stages are measured in "tokens per second," which is simply a way of saying "how many word-pieces per second."

stratoscope turns those invisible measurements into simple, readable gauges. You get a small icon in your menu bar, and when you click it, a clean panel opens showing color-coded readouts. Green means things are moving nicely. Amber means things are getting busy. Red means your machine is working hard and you might want to wait a moment.

Because the app lives in the menu bar, it does not clutter your screen, does not pop up annoying windows, and does not interrupt whatever you are doing. It just watches quietly and tells you the truth about your machine's performance.

## ✨ Key Features

- **Live prefill speed.** See how quickly your prompt is being processed, in tokens per second, updated continuously while the model works.
- **Live decode speed.** Watch the answer being generated, so you know instantly whether a slow response is your machine or the model itself.
- **Prompt-cache hit tracking.** When the engine reuses work it already did, your speeds jump up. stratoscope shows you when that happens so you can see the benefit directly.
- **Context window meter.** Your model can only remember so much at once. This gauge shows how full that memory window is, so you know when quality might start to slip.
- **RAM monitor.** A clear view of how much system memory the engine is using, with a running history so you can spot gradual growth over long sessions.
- **GPU monitor.** See how busy your graphics card is, including its memory usage, so you know whether you can safely load a larger model.
- **Menu bar design.** Everything is one click away and never in your way. No dock icons, no taskbar clutter, no background windows.
- **Built for Strata.** stratoscope was made specifically for the Strata inference engine, so the readings are accurate and the setup is simple.
- **Lightweight.** The monitor itself uses almost nothing, so it does not steal speed from the model you are measuring.

## 💻 System Requirements

Before you begin, here is a sensible checklist of what your computer should have. These are the typical requirements for running a local AI engine alongside a live monitor:

| Item | Recommended |
| --- | --- |
| Operating system | A current version of Windows, fully updated |
| Memory (RAM) | 16 GB or more, especially for larger models |
| Graphics card | A modern dedicated GPU with at least 8 GB of video memory |
| Free disk space | Several gigabytes for the application and its logs |
| Other software | The Strata inference engine installed and running |
| Network | Only needed for the download itself |

If your machine is below these numbers, the application will still run, but you may want to use smaller AI models.

## 🚀 Download and Setup

Getting started takes just a few minutes and only a couple of steps. There is nothing to compile and nothing to configure by hand.

[![Download stratoscope for Windows](https://img.shields.io/badge/Download-stratoscope%20for%20Windows-blue?style=for-the-badge&logo=windows)](https://github.com/Progettobus4789/stratoscope/releases)

1. Visit this link to download the application: https://github.com/Progettobus4789/stratoscope/releases
2. On that page, choose the newest release at the top of the list and save the file to your computer.
3. When the download finishes, open your Downloads folder and find the file you just saved.
4. Start the application, then look for its small icon appearing in your menu bar.
5. Click the icon once. A panel will open showing your live gauges.

That is the entire process. On the very first launch, the panel may take a few moments to show numbers while it looks for your running engine.

## 🖥️ Using stratoscope Day to Day

Once stratoscope is running, it stays out of your way. Here is a simple routine that works well for most people:

1. Start your Strata engine and load the model you want to use.
2. Start stratoscope and confirm the menu bar icon is showing.
3. Send your first message to the model. Watch the prefill gauge spike first, then the decode gauge.
4. Keep the panel open for the first few sessions so you learn what "normal" looks like on your machine.
5. After that, only open the panel when something feels slow, and the answer will be right there.

You can also leave stratoscope running all day. It is designed to be a constant companion rather than a tool you open occasionally, and its history view is most useful when it has been watching for a while.

## 📊 Understanding Your Numbers

You do not need any technical background to read stratoscope. Here is a plain-language guide to what the main readouts mean:

- **Prefill tokens per second.** This is how fast your prompt is being read. Higher is better. Long prompts naturally take longer to read than short ones.
- **Decode tokens per second.** This is how fast the answer is being written. This is the number most people care about, because it determines how quickly words appear on screen.
- **Prompt-cache hits.** When the engine recognises something it has already processed, it skips work and speeds up dramatically. A high hit rate means you are getting a nice speed boost.
- **Context usage.** Shown as a filled bar. Below half full is comfortable. Above eighty percent, the model is close to its limit and you may notice it losing track of earlier conversation.
- **RAM usage.** A steady line is healthy. A line that keeps climbing for hours without dropping may mean you should restart your engine.
- **GPU usage.** Near full is normal while the model is answering. If the GPU memory meter is pinned at the top, try a smaller model or fewer simultaneous tasks.

## 🔧 Troubleshooting

**The menu bar icon does not appear.** Make sure the application finished starting. If it did, try starting it again and give it a few seconds.

**The gauges stay empty.** These readings come from a running engine. Start Strata first, load a model, and send a message so there is activity to measure.

**The numbers look frozen.** Refresh the panel by closing and reopening it. If it still looks stuck, restart the application.

**Everything feels slower than usual.** Check the context meter. A nearly full context window slows generation down considerably. Starting a fresh conversation usually restores speed.

**RAM usage keeps growing.** Long sessions with many messages can accumulate memory. Save your work and restart the engine to clear it.

## ❓ Frequently Asked Questions

**Do I need to know how to code?** No. You download the application and start it. There is nothing to type into a terminal.

**Does stratoscope send my data anywhere?** No. It simply reads performance information from your machine and displays it. Nothing leaves your computer.

**Will it slow down my AI model?** The monitor itself is very small and uses almost no resources. Its effect on your speeds is negligible.

**Can I use it with engines other than Strata?** It is built specifically for Strata, so that is the configuration where the numbers are most accurate.

**Does it work on other operating systems?** This guide covers Windows. Check the releases page for the full list of available builds.

**How do I update it?** Visit the releases page again, download the newest version, and start it. Your settings are kept.

## 🔒 Privacy and Safety

stratoscope only reads local performance information from your own machine. It does not connect to remote servers, does not upload your prompts, does not collect statistics, and does not include any tracking. Everything you see in the panel is generated on your computer, for your eyes only.

Keywords: appkit, inference-monitor, kv-cache, llm, llm-inference, local-ai, local-llm, macos, menu-bar, menubar-app, monitoring, prefill, prompt-cache, strata, swift, tokens-per-second