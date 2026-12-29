# AI ATC for X-Plane 12

Air traffic control you talk to. You speak on the radio, and controllers with the accent of their country answer, over a cockpit loudspeaker that sounds like a real radio.

**[Download the newest version](https://github.com/redongjoni9-star/ai-atc/releases/latest)**

For the simulator only. Never use it for real flying.

## What it does

- **ATC from gate to gate:** hold your button, speak, and let go. Not sure what to say? Press the copilot button and the call is made for you.
- **A first officer** for the A320 family (A318 to A321), who helps you fly. In other aircraft they switch off by themselves, and ATC goes on.
- **Other traffic** on the frequency. With the free plugin LiveTraffic you also see it land, taxi and take off around you.
- **A ramp crew** at your stand, made for the ToLiss A320 and A321.
- **A taxi map** in the window, and on the captain's navigation display in the ToLiss A320 and A321.

## What you need

- Windows 10 or 11, and X-Plane 12
- [FlyWithLua](https://github.com/X-Friese/FlyWithLua) for X-Plane 12
- A microphone, and about 5 GB of free space
- An AI that thinks for the controllers, one of these:
  - Google Gemini, with a key of your own (you must be 18 or older; in the EU, the UK and Switzerland Google asks for a key with billing)
  - Claude, with Claude Code on your PC and a Claude subscription
  - ChatGPT, with your own plan (new, and little tested so far)

Any graphics card works. With an NVIDIA card it understands you fastest.

## Install

1. Download `AI.ATC.<version>.zip` from the [newest release](https://github.com/redongjoni9-star/ai-atc/releases/latest). The small file with `update` in its name is only for people who already have AI ATC.
2. Unzip it where you want to keep it, not inside X-Plane.
3. Double-click `install.bat` and wait until it says "Done".
4. Start X-Plane, then double-click `start_atc.bat`.

The full guide is `README.txt` in the zip.

## Your privacy

Your voice stays on your PC. What you say goes as text to the AI you chose. At the start AI ATC asks GitHub once whether there is a newer version, and sends nothing about you or your flight.

## Questions and faults

Redon255 on Discord, or open an [issue](https://github.com/redongjoni9-star/ai-atc/issues). Logs contain your radio calls and flight plan, so look before you share one.

## Licence

Free to use. Do not sell it, pass it on or change it without asking; please share the link to this page instead. See [LICENSE.txt](LICENSE.txt), and [THIRD_PARTY.txt](THIRD_PARTY.txt) for the work of others.
