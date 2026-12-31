<div align="center">

<h1>LAUNCHPAD // 27</h1>

<p><strong>India Tech &amp; Engineering Opportunity Radar (Jan – Jun 2027)</strong></p>

<p>
  36 curated SWE internships, IIT research fellowships, open-source stipends, and national hackathons in one fast, zero-login web app built for college students in India.
</p>

<p>
  <a href="https://launchpad-27.onrender.com"><img src="https://img.shields.io/badge/LIVE%20DEMO-launchpad--27.onrender.com-B8FF00?style=for-the-badge&logo=googlechrome&logoColor=0B0E14" alt="Live Demo" /></a>
  <a href="https://github.com/charankotta32-star/launchpad-27/stargazers"><img src="https://img.shields.io/github/stars/charankotta32-star/launchpad-27?style=for-the-badge&color=00E5FF&logo=github&logoColor=0B0E14" alt="GitHub Stars" /></a>
  <a href="https://github.com/charankotta32-star/launchpad-27/commits/main"><img src="https://img.shields.io/github/last-commit/charankotta32-star/launchpad-27?style=for-the-badge&color=FF2E88" alt="Last Commit" /></a>
  <img src="https://img.shields.io/github/repo-size/charankotta32-star/launchpad-27?style=for-the-badge&color=0B0E14" alt="Repo Size" />
</p>

<p>
  Built by <a href="https://www.linkedin.com/in/charan-kotta"><b>Charan Kotta</b></a> — B.Tech CSE (AI/ML), Robotics Minor • SRM IST, Kattankulathur (SRM KTR)
</p>

<p>
  <a href="https://launchpad-27.onrender.com">Open App</a> •
  <a href="#-interface-showcase">Showcase</a> •
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-run-locally">Run Locally</a> •
  <a href="#-built-by">Author</a>
</p>

<br />

<img src="screenshots/desktop-hero.png" width="100%" alt="LAUNCHPAD // 27 desktop dashboard showing the Obsidian Pit-Wall filter console and Tri-Neon opportunity cards" />

</div>

---

> [!TIP]
> **No sign-up, no backend cold starts, zero clutter.** All saved statuses, checklists, and personal notes persist directly in your browser via `localStorage` and export cleanly to `.ics` calendars or `.csv` shortlists.

---

## 🎯 Why This Exists

Every semester, engineering students across India miss strong internships, fellowships, and hackathons because deadlines get buried across twenty browser tabs, WhatsApp forwards, and expired forms.

**LAUNCHPAD // 27** pulls **36 curated H1 2027 opportunities** (6 per month, January–June 2027) into one single-file web application designed to feel responsive on both desktop monitors and phone screens.

| Metric | Details |
| :--- | :--- |
| **Coverage** | 36 curated opportunities across January – June 2027 |
| **Core Tracks** | SWE / Big Tech Internships • IIT & Research • Open Source Stipends • National Hackathons |
| **Runtime** | Single zero-dependency `index.html` (no build step, no npm packages) |
| **Persistence** | Client-side `localStorage` for saved items, checklists, and notes |
| **Hosting** | Render Static Site CDN with automatic deploys from `main` |

---

## 🖼️ Interface Showcase

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/schedule-view.png" width="100%" alt="6-month mini-Gantt Schedule timeline view" />
      <br />
      <sub><b>6-Month Schedule View</b> — Mini-Gantt bars across Jan–Jun 2027 with urgency flags and instant hover inversion.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="screenshots/dossier-modal.png" width="100%" alt="Split-View Dossier Modal with telemetry sidebar and checklist" />
      <br />
      <sub><b>Split-View Dossier Modal</b> — 3-stage vertical timeline, spec tiles, eligibility check, persistent checklist, and one-click exports.</sub>
    </td>
  </tr>
</table>

<br />

<table>
  <tr>
    <td width="40%" align="center" valign="middle">
      <img src="screenshots/mobile-view.png" width="290" alt="Mobile-native layout with bottom tab bar on phone screen" />
    </td>
    <td width="60%" valign="middle">
      <h3>📱 Built to Feel Native on Phones</h3>
      <ul>
        <li><b>Frosted Bottom Tab Bar:</b> Persistent navigation for <code>Cards</code>, <code>Schedule</code>, <code>Saved</code>, and <code>Compare</code> with <code>44px+</code> touch targets and safe-area padding.</li>
        <li><b>Drag-to-Dismiss Bottom Sheets:</b> Dossier modals open as <code>92dvh</code> bottom sheets with pointer-captured swipe dismissal and contained scrolling.</li>
        <li><b>Unobstructed Reading Flow:</b> Search and month quick-jump pills stay in normal scroll flow instead of pinning over cards on narrow screens.</li>
        <li><b>Platform Details:</b> <code>16px</code> inputs to prevent iOS Safari auto-zoom, touch-only <code>:active</code> feedback, and hover rules gated behind <code>(hover: hover) and (pointer: fine)</code>.</li>
      </ul>
    </td>
  </tr>
</table>

---

## ⚡ Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧭 Discovery &amp; Views</h3>
      <ul>
        <li><b>Cards Grid:</b> Real-world photography with inline SVG radar fallbacks, track accents, and quick actions.</li>
        <li><b>Kinetic Schedule:</b> 6-month mini-Gantt overview highlighting opening, peak, and closing windows.</li>
        <li><b>Saved Workspace:</b> Personal KPI counters, inline status dropdowns, and shortlist tracking.</li>
        <li><b>Compare Matrix:</b> Side-by-side breakdown of up to 3 selected opportunities.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🛠️ Workflow &amp; Exports</h3>
      <ul>
        <li><b>Pit-Wall Filter Console:</b> Filter by academic year, track, and urgency signal with clickable upcoming chips.</li>
        <li><b>Inline Instant Search:</b> Zero-overlay search bar with live match counts and keyboard focus shortcuts.</li>
        <li><b>Personal Dossier Notes:</b> Track checklist progress and scratchpad notes saved automatically in <code>localStorage</code>.</li>
        <li><b>One-Click Exports:</b> Generate <code>.ics</code> calendar reminders and download <code>.csv</code> shortlists.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 Visual System</h3>
      <ul>
        <li><b>60-30-10 Tri-Neon Palette:</b> Signal Lime (<code>#B8FF00</code>), Electric Blue (<code>#00E5FF</code>), and Neon Pink (<code>#FF2E88</code>) over Cool Alabaster (<code>#F3F5F8</code>) and Obsidian Carbon (<code>#0B0E14</code>).</li>
        <li><b>Tactile Surfaces:</b> Architectural blueprint grid, liquid-glass overlays, and soft ceramic neomorphic controls.</li>
        <li><b>Accessibility First:</b> Respects <code>prefers-reduced-motion</code> with visible focus rings and high-contrast text pairs.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🎛️ Motion &amp; Audio Polish</h3>
      <ul>
        <li><b>Canvas Telemetry Dot-Matrix:</b> Lightweight dot field inside the Pit-Wall Console firing directional filter pulse sweeps.</li>
        <li><b>Interruptible Transitions:</b> Custom ease-out and drawer curves using GPU-friendly <code>transform</code> and <code>opacity</code>.</li>
        <li><b>Web Audio Sound Engine:</b> Zero external audio files — subtle synthesized feedback for clicks, toggles, sheets, and status changes with a visible mute toggle.</li>
        <li><b>Celebration Feedback:</b> Tri-Neon confetti burst when marking opportunities as <code>Applied</code> or <code>Secured</code>.</li>
      </ul>
    </td>
  </tr>
</table>

<details>
<summary><b>⌨️ Keyboard Shortcuts (Click to expand)</b></summary>

<br />

| Shortcut | Action |
| :--- | :--- |
| `/` | Focus the inline search bar |
| `Esc` | Blur search or close the active modal |
| `←` / `→` | Step between opportunities inside the Dossier modal |

</details>

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A["36 Curated H1 2027 Entries"] --> B["Pit-Wall Filter Console & Inline Search"]
    B --> C["Cards Grid"]
    B --> D["6-Month Schedule (Mini-Gantt)"]
    B --> E["Saved Tracker & Compare Matrix"]
    C --> F["Split-View Dossier Modal"]
    D --> F
    E --> F
    F --> G[("localStorage (Status, Checklists, Notes)")]
    F --> H[".ics Calendar & .csv Shortlist Exports"]
    B -.-> I["Canvas Telemetry Dot-Matrix"]
    B -.-> J["Web Audio API Sound Engine"]
```

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=0B0E14)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Render](https://img.shields.io/badge/Render-Static%20Site-00E5FF?style=for-the-badge&logo=render&logoColor=0B0E14)

</div>

<details>
<summary><b>📂 Project Structure (Click to expand)</b></summary>

<br />

```text
launchpad-27/
├── index.html                  # Complete single-file application (UI, logic, canvas, Web Audio API)
├── screenshots/
│   ├── desktop-hero.png        # Main desktop Cards view
│   ├── schedule-view.png       # 6-month mini-Gantt timeline
│   ├── dossier-modal.png       # Split-View Dossier Modal
│   └── mobile-view.png         # Mobile layout with bottom tab bar
├── README.md                   # Project documentation
└── .gitignore                  # Excludes IDE and system files (.idea/, .vscode/, etc.)
```

</details>

---

## 🚀 Run Locally

Zero dependencies, zero `npm install`, zero API keys:

```bash
git clone [https://github.com/charankotta32-star/launchpad-27.git](https://github.com/charankotta32-star/launchpad-27.git)
cd launchpad-27
python -m http.server 8000
```

Open `http://localhost:8000` in your browser (or open `index.html` directly).

---

## 🗺️ Roadmap & Contributing

- [x] 36 curated H1 2027 opportunities with Cards, Schedule, Saved, and Compare views
- [x] Mobile-native bottom navigation, bottom sheets, and non-sticky search
- [x] Local progress tracking, `.ics` reminders, `.csv` exports, and Web Audio feedback
- [ ] Add `og:image` social preview banner for richer LinkedIn & X link cards
- [ ] Community submission form for new H1/H2 2027 programs
- [ ] Optional cloud sync across devices

> [!NOTE]
> Spot an H1 2027 internship, fellowship, or hackathon that belongs here? Open a [GitHub Issue](https://github.com/charankotta32-star/launchpad-27/issues) with the program name, official URL, eligibility, and application window.

---

## 👨‍💻 Built By

<div align="center">

<h3><a href="https://www.linkedin.com/in/charan-kotta">Charan Kotta</a></h3>

<p>
  <b>B.Tech CSE (AI/ML) • Robotics Minor</b><br />
  SRM Institute of Science and Technology, Kattankulathur (SRM KTR) • Member, Team SRMAUV
</p>

<p>
  <a href="https://www.linkedin.com/in/charan-kotta"><img src="https://img.shields.io/badge/LinkedIn-charan--kotta-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn — Charan Kotta" /></a>
  <a href="https://github.com/charankotta32-star"><img src="https://img.shields.io/badge/GitHub-charankotta32--star-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub — charankotta32-star" /></a>
  <a href="https://launchpad-27.onrender.com"><img src="https://img.shields.io/badge/Live%20Site-LAUNCHPAD%20%2F%2F%2027-B8FF00?style=for-the-badge&logo=googlechrome&logoColor=0B0E14" alt="Live Site" /></a>
</p>

<sub>Made in India for students shipping real work in 2027. If this helped you find a deadline, leave a ⭐ on the repo.</sub>

</div>