<picture>
  <source media="(max-width: 600px)" srcset="assets/header-mobile.svg">
  <img src="assets/header.svg" width="100%" alt="Teaching machines to learn. Still learning myself. Open to internships.">
</picture>

[Try DROP](https://dropem.vercel.app/app) · [Explore Repovision](https://pranav-teja-aluvala.github.io/Repovision/waypoint.html) · [See shipment model results](https://github.com/Pranav-Teja-Aluvala/shipment-delay-risk#data-and-results)

<br>

<p align="center">
<a href="https://www.linkedin.com/in/aluvala-pranav-teja"><img src="assets/link-linkedin.svg" width="215" alt="LinkedIn"></a>
<a href="mailto:pranavteja.aluvala@gmail.com"><img src="assets/link-email.svg" width="215" alt="Email me"></a>
<a href="https://leetcode.com/u/A-pranavTeja/"><img src="assets/link-leetcode.svg" width="215" alt="LeetCode"></a>
<a href="https://pranav-teja-aluvala.github.io/Pranav-Teja-Aluvala/certs.html"><img src="assets/link-certificates.svg" width="215" alt="Certificates"></a>
</p>

<picture>
  <source media="(max-width: 600px)" srcset="assets/about-mobile.svg">
  <img src="assets/about.svg" width="100%" alt="I like turning “what if?” into something I can actually run. Exploring machine learning, data analysis, and software development — and learning to explain why the code works. The ideas usually arrive at 2 AM; remembering to commit them is an ongoing side quest. Third-year CSE, fifth semester. CGPA 8.82; latest SGPA 9.65.">
</picture>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="assets/section-tools-mobile.svg">
  <img src="assets/section-tools.svg" width="100%" alt="The workbench">
</picture>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="assets/toolkit-mobile.svg">
  <img src="assets/toolkit.svg" width="100%" alt="Tools I’m familiar with: Python, Java, C; HTML, CSS, JavaScript, React, Node.js; MongoDB and SQL; scikit-learn, PyTorch, TensorFlow; NumPy, pandas, Matplotlib and Seaborn.">
</picture>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="assets/section-projects-mobile.svg">
  <img src="assets/section-projects.svg" width="100%" alt="Things I’ve built">
</picture>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="assets/portfolio/project-drop-mobile.svg">
  <img src="assets/portfolio/project-drop.svg" width="100%" alt="DROP. Move a file, link or note between your devices in a temporary browser room. Scan a QR code, approve the second device and send. Built with TypeScript, WebRTC, Node.js, Web Crypto.">
</picture>

<p><a href="https://github.com/Pranav-Teja-Aluvala/Drop"><img src="assets/portfolio/link-source.svg" width="178" alt="Source code"></a> <a href="https://dropem.vercel.app/app"><img src="assets/portfolio/link-drop.svg" width="178" alt="Open DROP"></a></p>

<details>
<summary>DROP screenshots and build notes</summary>

![DROP interface](assets/portfolio/drop-local-preview.jpg)

[Earlier DROP interface](assets/portfolio/drop-preview.jpg)

I built DROP for the moment when a file is on one device and needs to be on another. The first device creates a room, and the second joins with a QR code or a short code. The room owner approves each new device. Once the browsers connect, files and chat travel over an ordered WebRTC data channel.

I start with an offer. It contains the file name, size, and SHA-256 checksum. Once the receiver accepts, the sender streams chunks of up to 16 KiB and waits when the data channel’s buffer fills.

[Read the build notes and diagrams](https://github.com/Pranav-Teja-Aluvala/Drop/blob/main/docs/architecture.md).

</details>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="assets/portfolio/project-flux-mobile.svg">
  <img src="assets/portfolio/project-flux.svg" width="100%" alt="FLUX. A listening theater for YouTube. Audio from the active tab drives a circular spectrum while timed lyrics follow the track. Built with React, TypeScript, Web Audio, Three.js.">
</picture>

<p><a href="https://github.com/Pranav-Teja-Aluvala/FLUX"><img src="assets/portfolio/link-source.svg" width="178" alt="Source code"></a> <a href="https://pranav-teja-aluvala.github.io/FLUX/#demo"><img src="assets/portfolio/link-flux.svg" width="178" alt="Play FLUX demo"></a></p>

<details>
<summary>FLUX screenshots and build notes</summary>

![FLUX interface](assets/portfolio/flux-local-preview.jpg)

[Earlier FLUX interface](assets/portfolio/flux-preview.jpg)

### FLUX audio pipeline

I use Chrome’s tab capture to get audio from the YouTube tab you choose. Web Audio turns that stream into frequency data, and Three.js uses it to move the particles and the circular spectrum. The track artwork sets the colors.

```mermaid
flowchart TD
  A["Selected YouTube tab"] --> B["Chrome tab audio capture"]
  B --> C["Web Audio frequency frames"]
  C --> D["Three.js visualization"]
  A --> E["Video metadata and artwork"]
  E --> F["Visualization colors"]
  F --> D
```

Captured audio drives the spectrum, while video artwork supplies its colors.

### Lyric timing

![FLUX timing study showing a seek to nine seconds and playback at double speed](assets/portfolio/flux-timing.gif)

This silent test recording uses FLUX’s spectrum renderer and timed-line selector with a synthetic frequency sweep and four labeled cues. Watch the highlighted cue change when playback jumps to nine seconds and advances at double speed.

I keep a separate clock for playback. The app uses the video position, chapter offset, and playback rate to find the current lyric or caption. The public demo gives you a quick way to see the spectrum using the bundled Phase Zero loop.

```mermaid
flowchart TD
  A["YouTube video position"] --> B["Player clock sample"]
  C["Playback rate and sample timestamp"] --> B
  D["Chapter start offset"] --> B
  B --> E["Current track position"]
  F["Timed lyric lines"] --> G["Select active line"]
  E --> G
  G --> H["Highlight lyric"]
```

The player position, playback rate, and chapter offset determine the active lyric line.

[Read the full FLUX documentation](https://github.com/Pranav-Teja-Aluvala/FLUX#readme).

</details>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="assets/portfolio/project-repovision-mobile.svg">
  <img src="assets/portfolio/project-repovision.svg" width="100%" alt="Repovision. A local-first repository explorer with a navigable code map, interview practice, and answers linked to source lines. Built with React 19, TypeScript, Vite, D3, Python, FastAPI, NetworkX.">
</picture>

<p><a href="https://github.com/Pranav-Teja-Aluvala/Repovision"><img src="assets/portfolio/link-source.svg" width="178" alt="Source code"></a> <a href="https://pranav-teja-aluvala.github.io/Repovision/"><img src="assets/portfolio/link-repovision.svg" width="178" alt="Explore Repovision"></a></p>

<details>
<summary>Repovision screenshots and build notes</summary>

![Repovision interface](assets/portfolio/repovision-local-preview.jpg)

[Earlier Repovision interface](assets/portfolio/repovision-preview.jpg)

I built Repovision to help me get oriented in a codebase. It opens a local folder, a public GitHub ref, or the bundled Waypoint example, then loads a size-limited snapshot into memory. The overview pulls its description and setup instructions from the README when available, with manifest metadata as a fallback for the description.

I walk Python syntax trees to find definitions, imports, calls, and supported route decorators. FastAPI serves that shared NetworkX graph to the React workspace, where I use D3 for the code map. Non-Python files are still browsable, and dynamic calls can leave gaps in the Python graph.

[Read the build notes and diagrams](https://github.com/Pranav-Teja-Aluvala/Repovision#build-notes).

</details>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="assets/portfolio/project-portfolio-mobile.svg">
  <img src="assets/portfolio/project-portfolio.svg" width="100%" alt="Personal Portfolio. A personal site with an interactive portrait, project galleries, a learning archive, and the Orbit navigation workspace. Built with JavaScript, Node.js, GSAP, CSS, SVG.">
</picture>

<p><a href="assets/portfolio/portfolio-local-preview.jpg"><img src="assets/portfolio/link-portfolio-preview.svg" width="178" alt="Portfolio screenshot"></a> <a href="https://pranav-teja-aluvala.github.io/Pranav-Teja-Aluvala/certs.html"><img src="assets/portfolio/link-archive.svg" width="178" alt="Learning archive"></a></p>

<details>
<summary>Personal Portfolio screenshots and build notes</summary>

![Personal Portfolio interface](assets/portfolio/portfolio-local-preview.jpg)

[Earlier Personal Portfolio interface](assets/portfolio/portfolio-preview.jpg)

## Building pages from shared data

I use a small Node build to turn my profile, projects, and shared components into HTML. Each page has its own address, so you can send someone straight to a project or the recruiter view. I can also update a project in one place and use the same details across the site.

```mermaid
flowchart TD
  A["Profile and project data"] --> B["Node static build"]
  C["Shared page components"] --> B
  D["Navigation command data"] --> B
  B --> E["Directly addressable HTML pages"]
  B --> F["Orbit command registry"]
  G["Local images, diagrams and fonts"] --> E
```

Shared data and page components produce directly addressable HTML pages and an Orbit command registry.

## Getting around with Orbit

I built Orbit as a shortcut to the same pages. You can open it with Ctrl K or Cmd K, type a page name, and follow the matching command. Both Orbit and the command reference read from the same registry.

```mermaid
sequenceDiagram
  participant U as Visitor
  participant O as Orbit dialog
  participant R as Command registry
  U->>O: Open with Ctrl K or Cmd K
  U->>O: Type a command or page name
  O->>R: Filter matching commands
  R-->>O: Matching destinations
  U->>O: Choose and press Enter
  O->>U: Navigate to the selected page
```

A command is matched against the registry before the browser opens its destination.

</details>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="assets/section-more-mobile.svg">
  <img src="assets/section-more.svg" width="100%" alt="Learning &amp; life">
</picture>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="assets/certificates-mobile.svg">
  <img src="assets/certificates.svg" width="100%" alt="Certificates and learning. Turns out there’s a whole Google Drive full of certificates. Listing everything here would turn this README into a terms-and-conditions document. FR. So they got a dedicated page. By “I built it,” I mean my agent. I provided the instructions and complained when something broke. Project management, apparently. Machine learning · Skill assessments · Hackathons · Simulations">
</picture>

<br>

<p align="center"><a href="https://pranav-teja-aluvala.github.io/Pranav-Teja-Aluvala/certs.html"><img src="assets/link-collection.svg" width="215" alt="View certs"></a></p>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="assets/human-mobile.svg">
  <img src="assets/human.svg" width="100%" alt="Human.exe. Music and Minecraft. Doomscrolling, for research purposes. Vibe coding. If it works, apparently that was the plan. Pretty chill. The compiler can panic for both of us.">
</picture>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="assets/internship-card-mobile.svg">
  <img src="assets/internship-card.svg" width="100%" alt="Open to internships. I’m looking for internship opportunities in AI/ML, software development, and practical engineering. I’d love to contribute to real projects, learn from a team, and build things beyond localhost. I take the work seriously. The README gets the occasional joke.">
</picture>

<br>

<p align="center"><a href="mailto:pranavteja.aluvala@gmail.com?subject=Internship%20Opportunity"><img src="assets/link-talk.svg" width="215" alt="Email about internships"></a></p>

### Open-source contributions

My Griptape pull requests cover [activity schema defaults](https://github.com/griptape-ai/griptape/pull/2531) and [loading Data Lake assets by path](https://github.com/griptape-ai/griptape/pull/2532).
