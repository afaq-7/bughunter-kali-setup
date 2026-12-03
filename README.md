# BugHunter Setup on Kali Linux ($0)

A step-by-step guide to running an AI-assisted bug bounty workflow on Kali Linux with only 4 GB of RAM and no paid services. It uses the open-source [Agentic-Bug-Hunter](https://github.com/Awarexone/Agentic-Bug-Hunter) tool with a free [Groq](https://console.groq.com) API key as the AI brain.

## What this repo contains
- [`setup.md`](setup.md): the full install and configuration guide, 9 steps plus troubleshooting

## Quick overview
1. Get a free Groq API key
2. Install recon tools (subfinder, nuclei, katana, ffuf, nmap, dalfox, dnsx, httpx)
3. Install BugHunter and its Python dependency
4. Add your API key and run `bughunter setup`
5. Test with `bughunter chat`, then use `recon`, `hunt` and `validate`

## Credits
The BugHunter tool itself is by its original author at [Awarexone/Agentic-Bug-Hunter](https://github.com/Awarexone/Agentic-Bug-Hunter). This repo is only a setup guide for running it on a low-resource Kali machine.

## Responsible use
Only scan targets you own or have explicit written permission to test, such as programs in a bug bounty scope. Unauthorized scanning is illegal in many places.

## Security note
Never commit your API key. Keep `GROQ_API_KEY` in your `~/.bashrc` only, not in this repo.
