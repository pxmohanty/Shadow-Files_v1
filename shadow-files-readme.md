<div align="center">

# 🕵️ SHADOW FILES — The Blackthorn Estate

**“Every secret leaves a trace.”**

*An interactive noir detective thriller. An isolated coastal estate. A dead industrialist behind a bolted oak door. Five suspects trapped by a rising storm. Inspect the crime scene, cross-examine alibis, connect forensic traces, and indict the killer.*

<br />

[Live Demo](https://shadow-files-game.netlify.app) · [Preview](#preview) · [Case Phases](#investigation-phases) · [Suspects](#persons-of-interest) · [Controls](#controls--accessibility) · [License](#license)

</div>

---

## Preview

**Play it live:** [shadow-files-game.netlify.app](https://shadow-files-game.netlify.app)

> GitHub READMEs don't support embedded interactive iframes, so drop screenshots or a short GIF into `assets/` at the paths below to render clickable previews that open the live game.

| Landing Screen | Crime Scene Floorplan | Deduction Board |
| :---: | :---: | :---: |
|  |  |  |

---

## Investigation Phases

Case File **#884-B** unfolds across 7 structured tabs with live progress counters:

1. **Case Overview (`PHASE A // INCIDENT REPORT`)** — Review the death of *Adrian Blackthorn (62, Founder of Blackthorn-Vale Logistics)*, discovered at *10:15 PM* during a *Storm Warning Level 3*, along with the investigation objectives needed to unlock the accusation.
2. **Crime Scene (`PHASE B // ARCHITECTURAL RECONNAISSANCE`)** — Explore the interactive *Blackthorn Study & Conservatory Floorplan* across 4 zones (*Master Wing*, *Private Study (Locked)*, *East Conservatory*, and *Downstairs Coatroom*). Inspect **9 clickable hotspots**—including the *Shattered Mantel Clock*, *Crystal Scotch Tumblers*, *Hearth Ashes & Charred Paper*, *East Terrace French Doors*, *Conservatory Drainage Grate*, *Doctor's Leather Satchel*, *Study Security Terminal*, *Evelyn's Dressing Bureau*, and *Classical Maritime Bookshelf*—read forensic observations and detective inferences, and bag evidence.
3. **Evidence Locker (`PHASE C // CHAIN OF CUSTODY`)** — Manage up to **8 bagged exhibits** with live keyword search, category filtering, forensic notes, and timeline markings.
4. **Suspects (`PHASE D // DOSSIERS & STATEMENTS`)** — Review dossiers and enter the **Interrogation Room** with demeanor tracking, selectable questioning, and evidence-gated confrontation prompts (e.g., `[Present Divorce Retainer]`).
5. **Deduction Board (`PHASE E // FORENSIC CORRELATION`)** — Pair exhibits (`Exhibit A` + `Exhibit B`) to verify up to **6 forensic, chronological, or motive deductions**.
6. **Timeline (`PHASE F // CHRONOLOGICAL SEQUENCE`)** — Reorder **6 murder-night event cards** spanning `8:45 PM` to `9:44 PM` (tagged as *Forensic Trace*, *Verified Log*, or *Confirmed Fact*) and verify the chronology.
7. **Final Accusation** — Unlocks once you collect at least **6 of 8 evidence items**, form **3 of 6 deductions**, and verify the **6-part timeline**.

---

## Persons of Interest

| Suspect | Role |
| :--- | :--- |
| **Evelyn Blackthorn** | The Estranged Spouse |
| **Marcus Vale** | Managing Business Partner |
| **Clara Wren** | Executive Personal Assistant |
| **Dr. Samuel Cross** | Family Physician |
| **Daniel Blackthorn** | The Indebted Nephew |

---

## Controls & Accessibility

* **Auto-Save Indicator** — Live `SAVED` / `SAVING` status badge in the persistent header.
* **Audio Toggle** — Mute / enable ambient audio directly from the top bar.
* **Motion Toggle** — Switch motion preferences (`Motion: Standard`) for accessibility.
* **Reset Case** — Restart the investigation at any time from the header.
* **Noir Dark Theme** — Built around charcoal (`#0c0e13`), slate panels (`#151922`), burgundy (`#7a2838` / `#9e354a`), and amber (`#d99b43`) accents.

---

## Running Locally

```bash
git clone https://github.com/pxmohanty/[your-repo-name].git
cd [your-repo-name]
```

> Serve the directory with a local static server (or open the deployed app directly at [shadow-files-game.netlify.app](https://shadow-files-game.netlify.app)):
>
> ```bash
> python3 -m http.server 8000
> ```

---

## Deployment

Hosted as a static web app on **[Netlify](https://shadow-files-game.netlify.app)**.

---

## License

This project is licensed under the **[MIT License](https://www.google.com/search?q=LICENSE)** — see the `LICENSE` file for details.

---

## Credits

* **Created by:** [Pratyush](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fpxmohanty)