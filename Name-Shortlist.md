# Name shortlist

Screened on 2026-10-26 after the register checks on [[Trademark Search]] (Cairn) and [[Eolas Name Check]] turned up conflicts. The brief: short, satisfying, distinctive, not tied to one metric, and ideally a Gaelic word. This is a preliminary screen, **not a clearance search and not legal advice**.

## Decision (2026-10-26)

**Tuig** was chosen (Irish for "understand"). The project was renamed from Cairn, and the repository is now `baggerspion/tuig`.

What was found for tuig specifically:

- **UK register (live marks, classes 9, 35, 38, 42):** no TUIG mark. The only near result was TUIGA Yacht Club de Monaco and a related mark, in classes that are unrelated apart from class 35.
- **Domains:** `tuig.dev`, `tuig.io`, `tuig.sh` and `tuig.co` free, `tuig.com` taken (checked with Verisign's RDAP).
- **Packages and GitHub:** the npm name `tuig` is free. The GitHub user `tuig` is taken, and `tuighq`, `tuig-dev` and `tuig-metrics` are free.
- **Existing projects with similar names:** a Rust crate `tuig-ui` (a character-grid UI library, about 389 downloads) and a Go library `tuigo` (terminal user interfaces). Both are small developer projects. They are in the developer-tools space, so some confusion is possible.

Follow-ups, tracked in issues: choose and register a domain (#4), have a trade mark attorney run a proper clearance and check wider registers (#5), and decide whether to move the repo to a `tuighq` organisation (#7).

## Summary

- Four names passed every screen: **tomhas**, **bealach**, **tuig** and **stiuir**. None is registered in the UK in the software classes, none shows up as an existing software product, and `.dev`, `.io`, `.sh` and `.co` are free for each.
- **No `.com` is available for any of them.** All six checked `.com` domains returned registered from Verisign's RDAP service.
- Three other candidates were dropped because the UK register showed similar marks in classes 9 and 42.

## How the screen worked

1. 46 candidate words (Irish, Scottish Gaelic, Scots landscape words, and invented names) were checked for DNS records on `.com`, `.dev`, `.io`, `.sh` and `.co`, plus GitHub and npm names.
2. Ten survivors were run through the UK IPO register: word search, "Similar" type, live marks only, classes 9, 35, 38 and 42. The same automated search reproduced the manual result for "eolas" exactly (29 marks).
3. Finalists were checked against Verisign and Google registry RDAP, GitHub organisation names, web searches for existing products, and an Irish dictionary for the meanings.

## Finalists

| Name | Meaning (Irish, per [teanglann.ie](https://www.teanglann.ie/en/fgb/tomhas)) | UK register (live, classes 9, 35, 38, 42) | Domains | Packages and GitHub | Notes |
|---|---|---|---|---|---|
| **tomhas** | Measure or gauge, quantity, system of measurement. Also a guess or riddle | No TOMHAS. Nearest is TOMHAW (classes 9, 14), a different word | `.dev`, `.io`, `.sh`, `.co` free. `.com` taken | npm free. GitHub `tomhas` taken, `tomhashq`, `tomhas-dev`, `tomhas-metrics` free | Best meaning fit for a metrics product. Not obvious to pronounce |
| **bealach** | Way, route, track, pass. A mountain pass in Scottish usage | Only "Bealach Productions" (classes 35, 41) | `.dev`, `.io`, `.sh`, `.co` free. `.com` taken | npm free. GitHub `bealach` taken, `bealachhq`, `bealach-dev` free | Fits the trail and waymarker idea behind "Cairn". Spelling is hard for non-Irish speakers |
| **tuig** | Understand (verb) | Only TUIGA Yacht Club de Monaco, a different name in unrelated classes except 35 | `.dev`, `.io`, `.sh`, `.co` free. `.com` taken | npm free. GitHub `tuig` taken, `tuighq` free | Short, in the "dub" mould. A Rust crate `tuig-ui` and a Go library `tuigo` exist, which are small developer projects with similar names |
| **stiuir** (stiúir) | Steer, guide, direct. Also rudder or direction | No similar marks at all | `.dev`, `.io`, `.sh`, `.co` free. `.com` taken | npm free. GitHub `stiuir` free, `stiuirhq` free | The cleanest register result. The accent is lost in ASCII and the spelling is the hardest to read |

I did not find any of the four as an existing software, app or company name in web searches. Searches are not exhaustive.

## Dropped

| Name | Reason |
|---|---|
| buaic | BUAI (UK register, classes 9, 35, 42, 45) is very close |
| mearsa | MEARS (classes 9, 35, 36, 37, 39, 41, 42, 43, 44, 45) |
| sgurr | "sgurr energy" (classes 9, 36, 37, 39, 42) |
| lorg | Similar LogR and LOGR marks in classes 9 and 42, and the npm name is taken |
| tomhais | Spelling too close to tomhas (it is the verb form). Kept as a spare |
| sruth | `.dev` and `.co` taken |
| Most real English and Scots words (brae, tarn, firth, kelda and others) | `.dev`, `.io`, `.sh` and `.co` are all registered |

## Caveats

- **Pronunciation.** Irish spelling is a barrier for most English speakers. I have not verified how each is pronounced. A name that people cannot say or spell costs word-of-mouth.
- **Register limits.** Only UK marks in four classes, live only, top results from an automated similar search. EU, WIPO and US registers and pending applications were not checked. A trade mark attorney should run a proper clearance on the chosen name.
- **Meanings** are from the Irish dictionary. Scottish Gaelic usage may differ.
- **Domains.** The `.com` name is taken for all of them, so the product would launch on `.dev`, `.io`, `.sh` or `.co`, as Dub did on `.co`.

## Sources

- [UK IPO: Search for a trade mark](https://trademarks.ipo.gov.uk/ipo-tmtext) (searched 2026-10-26)
- [Foclóir Gaeilge-Béarla](https://www.teanglann.ie/en/fgb/tomhas) for tomhas, [stiúir](https://www.teanglann.ie/en/fgb/stiúir), [tuig](https://www.teanglann.ie/en/fgb/tuig) and [bealach](https://www.teanglann.ie/en/fgb/bealach)
- Verisign and Google registry RDAP for domain status
