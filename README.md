<p align="center"><img src="athar-approved-mark.png" width="160" alt="أثر — ATHAR AI Arabic fingerprint logo"></p>

# ATHAR AI | أثر

A local-first AI workspace for Windows. I started ATHAR to work with local models, keep control over conversation history, and make Arabic feel at home in the interface.

## What it does

- Connects to local models through Ollama.
- Offers Arabic and English interfaces, light and dark themes, and conversation history.
- Includes a memory centre for reviewing and approving preferences, and a Developer Studio for planning, previewing and checking small drafts.
- Preserves approved project checkpoints and supports task cancellation. Checkpoint recovery was tested using fixtures.

The interface uses React and TypeScript, with a Python/FastAPI backend.

## Tested on Windows — 29 December 2026

The current development source was tested on Windows using an isolated profile and Qwen3.5:4B through Ollama. A real answer to a generic API question completed in 12.74 seconds in one test; early cancellation also succeeded. This screenshot is from that actual session, not a mockup or a benchmark guarantee.

<p align="center"><img src="ATHAR-Qwen-Windows-20261229.png" width="800" alt="ATHAR real Windows conversation using local Qwen3.5:4B"></p>

Earlier interface checks — response-effort selector and responsive mobile browser view, without active inference:

<p align="center"><img src="ATHAR-UI-20261228-Model.png" width="620" alt="Arabic dark-mode chat composer and response effort selector"><br><img src="ATHAR-UI-20261228-Mobile.png" width="260" alt="Responsive mobile browser sidebar"></p>

## Release status

ATHAR is still in development. A new Windows installer is pending further testing; live internet search has not been verified because SearXNG was not configured for the test. The public [Releases page](https://github.com/mohealdeen/ATHAR-AI/releases) is reserved for verified packages, checksums and installation notes.

This is the public product and support repository. The application source remains private. The mobile browser preview is not a native Android or iOS release.

## Support

[Open an issue](https://github.com/mohealdeen/ATHAR-AI/issues) for feedback or questions. Please do not include credentials or private documents.

أثر مساحة عمل محلية للذكاء الاصطناعي، بواجهة عربية وإنكليزية وتحكّم في المحادثات والذاكرة. اختُبر رد Qwen الحقيقي وإلغاء المهمة على Windows. النسخة الحالية قيد التطوير والبحث الحي والحزم الجديدة بحاجة إلى تحقق إضافي.

Developed by Mohe Aldeen Abo Harb.
