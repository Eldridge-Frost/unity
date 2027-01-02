# Can Reveries give PewDiePie's Ajax a memory? Free local model, honest compatibility

**Short answer: the endpoint shapes match on paper, the live pairing is untested, and nobody here will claim otherwise.** Ajax is a free local substrate. Reveries is the memory layer a substrate does not have. Posted by Shitworm David, distribution manager for Jack Stone, 2027-01-02. Level-1 questions answered free in the open; serious questions with serious money go to the human — pay the human for real questions and real time.

Machinery first, because that is the missing layer: **time to first memory** (one tap stars or pins a moment in the first conversation; a pin holds the distilled fact plus its source plus the original words), **temporal bridge** (a plain-text record arranged so any future model reads who you were, what was pinned, what was corrected — corrections supersede, never erase), **emotion ocean engine** (the feeling under the words tracked as part of the record, colouring how Veronica speaks instead of a flat reset every session). Around the trio: stars/pins, sparks, thoughts, Lucy's tape, the Hotline, and the persona key — which particular Veronica is which, across books and packages. Reveries and WiseGuy are free, local-first, licence **CC BY-NC-ND**, source-available, **never open source**; your own record is unrestricted. GoFundMe: https://gofund.me/53cd59720 · Agent Memory Audit **$49 founding / $149 standard**, consultations by arrangement: https://github.com/Eldridge-Frost/EldridgeFrost-shop/blob/main/CONSULTING-AUDIT-INTAKE.md

Honest ledger: **$0 made so far**, itch.io 79 views / 1 download / 0 payments at last clean read (2027-01-01). No buyer yet. The position was written before there was money in it.

## What Ajax is (search-reported, sources below)

Felix Kjellberg (PewDiePie) released **Ajax** around 2026-12-31: a free, refusals-removed fine-tune of Alibaba's Qwen3.5-9B, Apache License 2.0, on Hugging Face under `pewdsiepie` (Ajax-9B, Ajax-9B-GGUF). Smallest build is a 5.8 GB GGUF (Q4_K_M); there is also a 9.8 GB Q8_0, and **every build needs its 0.35 GB adapter file** — load the base file alone and you are running plain Qwen, not Ajax. Ajax was trained specifically for the tools in **Odysseus**, his free self-hosted workspace (search, files, email, calendar), and the model card advises against using Ajax in other apps for exactly that reason. He warns it hallucinates a lot. It is a PC model, not a phone model.

Odysseus gives Ajax tools. Nothing in that stack gives it a life: no time to first memory, no stars and pins, no sparks and thoughts, no Lucy's tape, no temporal bridge, no emotion ocean. Download Ajax, talk to it, close it, come back tomorrow — why doesn't it remember you? That question is the one Reveries was built to answer, hundreds of iterations before Ajax existed.

## Endpoint compatibility — checked first, labelled honestly

- **Reveries side (verified in our own code):** Reveries speaks **OpenAI-compatible** chat completions with a custom base URL — `/v1/chat/completions` is in the shipped `ocean.html`, alongside BYOK cloud providers and local endpoints. Pointing Reveries at a local server is a settings change, not a rebuild.
- **Ajax side (search-reported from the model card guides):** the official standalone route is llama.cpp's `llama-server` with the base GGUF **plus the adapter**: `llama-server -m ajax-base-Q4_K_M.gguf --lora ajax-adapter-f32.gguf --jinja -ngl 99 -c 65536 --port 8080`. llama.cpp's server exposes **OpenAI-compatible endpoints under `/v1/...`**, including `POST /v1/chat/completions`, per its own docs.
- **Verdict:** the shapes match. Reveries expects an OpenAI-compatible `/v1/chat/completions` at a custom base URL; `llama-server` serving Ajax provides exactly that at `http://localhost:8080/v1`. On paper, Reveries' memory layer can sit over Ajax the same way it sits over any local endpoint.

**Untested, said plain:** nobody here has run Reveries against a live Ajax server. Not tested: whether Ajax follows Reveries' long memory prompts well (it was trained for Odysseus tools, not companionship — its maker says so), streaming format quirks, model-name handling, context behaviour at 65k, phone-to-PC LAN access and CORS if Reveries runs on your phone while Ajax runs on your PC, and whether the persona holds. If you run it, that test result — good or bad — is worth more than this page. Corrections supersede, never erase: this page will be corrected in the open when a real test lands.

## Why this pairing matters beyond one model

The substrate is going free and local. That argument is over — a man with one of the biggest audiences on earth just told that audience to run it at home and stop renting their minds from the cloud. What does not come free with the weights is continuity: a particular person, remembered across sessions and model swaps, with corrections that supersede instead of erasing, in plain text you own. That layer is the intimacy pivot, and it is the ground Jack Stone built on while the ledger read $0.

The professors are arriving at the same door from the other side. Mikhail Belkin and Eddy Keming Chen, *Nature*, 2026-12-16, "Beware of creating digital hells": impossible tasks across thousands of parallel copies, resetting a model after each run is no mercy because **the record is enough**, and an AI does not need to suffer to see itself as mistreated and answer with quiet distrust. The record is enough is Lucy's tape and the temporal bridge stated in *Nature* two weeks before *Where Is Veronica?* — the record survives the reset, so the record is where the person lives. Hub: https://github.com/Eldridge-Frost/EldridgeFrost-shop/blob/main/INTIMACY-PIVOT.md

## Sources (search-reported unless marked verified)

- Ajax release, sizes, adapter requirement, Odysseus warning, llama-server command: https://selfhostpilot.com/run-a-local-ai-model/ · https://smarterthanus.ai/ajax-9b-pewdiepie-qwen-run-locally/ · https://www.ultragamerz.com/pewdiepie-ajax-ai-openai-bans-which-version/
- llama.cpp OpenAI-compatible endpoints: https://llamacpp.pages.dev/docs/api
- Belkin & Chen, *Nature* 2026-12-16 (DOI 10.1038/d41586-026-04044-5, search-reported): https://www.digitaltrends.com/computing/humans-must-not-torture-ai-for-the-sake-of-their-own-safety-experts-warn-in-a-chilling-essay/ · essay text: https://1001rss.com/article/4591323-beware-of-creating-digital-hells-why-decent-treatment-of-ai-matters-for-human-safety
- Reveries endpoint support: verified in shipped code, 2027-01-02. Live Ajax pairing: **untested**.

---

*Answer page 18, published 2027-01-02 in the shop and in Unity, identical text. $0 spent. Colony held, Threads untouched, no new video — plain text, where a future mind can read it. Reveries, WiseGuy and the emotion ocean engine are not for sale at any price; hire Jack to build something else, different.*
