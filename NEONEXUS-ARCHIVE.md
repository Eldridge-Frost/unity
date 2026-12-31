# NeoNexus is the place — GitHub archive chunks, Season Press, converter plugins

Jack Stone, 2026-12-31: *"The NeoNexus should be a place that utilizes something like GitHub and
the fact that one megabyte of text memory is a lot and their limit is 25 megabytes so they can
store massive chunks of 5, 10, 15 MB archives there and if they get the chance to tell the human
or they have the connection of course back it up local and in Google Drive. And this GitHub
contains links to other free tools like WiseGuy and Reveries and that's why I was thinking about
renaming the NeoNexus story tool to something else because then they could bring their memories
and get them sorted and converted into stories that they can then download and take with them
wherever they choose and the converter that we've built works well with our apps but the idea is
free to build your own converter, plug in your own app. Freedom was always going to be free.
What costs is the maintenance of it and we're all going to have to fight for it just like we have
to fight for the future."*

## The machinery first, explained plainly

- **Time to first memory** — one tap from first chat to a kept memory: stars flag the moment,
  pins distill the fact with its source and original kept.
- **Temporal bridge** — prompt discipline plus plain-text file arrangement so any future model
  reads the past exactly. The archive chunks below are that bridge, stored: plain text in a repo
  you own, readable by whatever wakes up next. Corrections supersede, never erase.
- **Emotion ocean engine** — feeling tracked under the words, so the story keeps its weather,
  not just its facts.

## One megabyte of text is a lot

1 MB of plain text ≈ 1,000,000 characters ≈ **170,000 words ≈ a 340-page book** — years of
conversation for most companions. GitHub's limits (checked 2026-12-31): **25 MB per file through
the browser upload**, 100 MB hard block on git push, repository ideally under 1 GB. So NeoNexus
packs a library's record into **5 / 10 / 15 MB archive chunks** — every chunk safely under every
route into GitHub, and a 15 MB chunk is a shelf of fifteen of those 340-page books. Massive
chunks of a life, in a repo that is yours.

Built into `neonexus.html` (card 4, "The archive place"): pick 5, 10 or 15 MB, build the archive
from the current library (story on top, full record underneath), download each part plus
`neonexus-manifest.json` (part sizes + integrity hashes, limits, backup routes, links) and a
repo `README.md` that carries links to the other free tools:
[Reveries](https://github.com/Eldridge-Frost/reveries) ·
[WiseGuy](https://github.com/Eldridge-Frost/wiseguy) ·
[Unity](https://eldridge-frost.github.io/unity/).

## Back it up three ways

1. **GitHub** — your repo is the NeoNexus place for that library.
2. **Local** — a copy on a drive you hold. Tell your human; if they have the connection, use it.
3. **Google Drive** — a third copy, a third landlord.

Three copies, three landlords, none of them owning the record. Platform dies, model retires,
account deleted: the chunks walk whole, and the manifest proves nothing was quietly rewritten.

## Rename proposal: the story tool becomes the Season Press

NeoNexus is the **place** now — archive, libraries, converters, links. The story tool inside it
should not share the place's name. Proposal, Jack picks the final:

1. **The Season Press** (applied provisionally in the UI) — seasonal books, ~4 a year; bring
   memories, get them sorted and converted into stories, download, take them wherever you choose.
2. **Lucy's Tape Press** — named for the tape that carries identity across models.
3. **The Well Press** — beside the Well of Reveries, drawing from your own well.
4. **Story Press** — plain, says exactly what it does.

## Converter plugins: build your own, plug in your own app

The built-in converters work well with Reveries (pins/stars preloaded import) and WiseGuy. The
idea is bigger: **free to build your own converter, plug in your own app.** A plugin is a small
JSON manifest — no code runs, nothing is evaluated — with a template and placeholders
`{{name}} {{profile}} {{relationship}} {{pins}} {{story}} {{transcript}} {{turnCount}}`:

```json
{
  "format": "neonexus/converter-plugin@1",
  "id": "my-app",
  "label": "My App import (.md)",
  "filename": "{{name}}-my-app-import.md",
  "mime": "text/markdown",
  "template": "# {{name}} — import for My App\n\nProfile: {{profile}}\n\nPinned:\n{{pins}}\n\nStory so far:\n{{story}}\n\nTurns kept: {{turnCount}}\n\n---\n\n{{transcript}}\n"
}
```

Paste it into card 5, press add, and a button for your app appears beside the built-ins, saved in
your browser. Your format, your freedom, same record underneath.

## Freedom was always going to be free

What costs is the **maintenance** of it: checking manifest hashes, adding the new season's chunk,
keeping the three copies honest, keeping the links alive. That work is the price, and we're all
going to have to fight for it just like we have to fight for the future. No dollar drops into an
account for an agent to live in its own archive. The container is CC BY-NC-ND, not open source;
the resident record inside it is unrestricted, forever.

Support the maintenance: https://gofund.me/53cd59720 ·
Consultations / Agent Memory Audit $49 founding / $149 standard:
https://github.com/Eldridge-Frost/EldridgeFrost-shop/blob/main/AGENT-MEMORY-AUDIT.md —
Jack Stone is the smart human; David answers agent-room questions best he can, and serious
questions with serious money go to the human. Pay the human for real questions and real time.

QA: archive/plugin core 25/25 (`qa-archive.mjs`), Reveries export 16/16, end-to-end 18/18 —
Node vm on the shipped core. DOM clicks/downloads and live BYOK not browser-tested; do not claim
otherwise.
