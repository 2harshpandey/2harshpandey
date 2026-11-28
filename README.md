<div align="center">

<a href="https://pulsechat.tech">
  <img src="./assets/hero-banner.svg" alt="Harsh Pandey — Full-Stack Builder & Desktop Toolmaker" width="100%" />
</a>

<br />

<a href="https://pulsechat.tech/about-developer">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=3200&pause=1100&color=60A5FA&center=true&vCenter=true&width=780&height=42&lines=Architecting+real-time+WebSockets+%40+pulsechat.tech;Building+Windows+desktop+automation+with+ClipToast;English+Literature+%40+DU+%E2%86%92+Self-taught+full-stack+engineer;First-principles+simplicity+over+accidental+complexity" alt="Typing SVG" />
</a>

<br />

<p>
  <a href="https://pulsechat.tech">
    <img src="https://img.shields.io/badge/Live_App-pulsechat.tech-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="PulseChat Live" />
  </a>
  <a href="https://pulsechat.tech/about-developer">
    <img src="https://img.shields.io/badge/Developer_Story-About_Me-6366F1?style=for-the-badge&logo=read-the-docs&logoColor=white" alt="Developer Story" />
  </a>
  <a href="https://github.com/2harshpandey/ClipToast/releases">
    <img src="https://img.shields.io/badge/Desktop-ClipToast_v1.1.4-EC4899?style=for-the-badge&logo=windows11&logoColor=white" alt="ClipToast Releases" />
  </a>
  <a href="https://discord.com/users/898487529303576587">
    <img src="https://img.shields.io/badge/Discord-Connect-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
  </a>
  <a href="https://www.reddit.com/user/Boring-Tea2851/">
    <img src="https://img.shields.io/badge/Reddit-Boring--Tea2851-FF4500?style=for-the-badge&logo=reddit&logoColor=white" alt="Reddit" />
  </a>
  <a href="mailto:harshp9026@gmail.com">
    <img src="https://img.shields.io/badge/Email-harshp9026%40gmail.com-0F172A?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=2harshpandey&color=6366F1&style=for-the-badge&label=VIEWS" alt="Profile Views" />
</p>

</div>

<img src="./assets/section-divider.svg" width="100%" alt="" />

## `01` // About & Engineering Ethos

<table>
  <tr>
    <td width="52%" valign="top">
      <p>
        I'm <strong>Harsh Pandey</strong> — a self-taught full-stack engineer and Windows toolmaker currently pursuing a <strong>BA (Hons) in English Literature at the University of Delhi</strong>.
      </p>
      <p>
        Close reading from literature carries directly into how I dissect codebases, document systems, and design interfaces that respect users' time and privacy.
      </p>
      <ul>
        <li><strong>Zero-Latency Instincts:</strong> Years of competitive FPS gaming shaped a low tolerance for lag, visual stutter, and UI friction.</li>
        <li><strong>First-Principles Clarity:</strong> Direct, predictable architecture over clever abstractions — upfront about what software does with user data.</li>
        <li><strong>End-to-End Ownership:</strong> From native WebSocket backends and SSRF-hardened proxies to signed Windows installers and WinGet manifests.</li>
      </ul>
      <p>
        <a href="https://pulsechat.tech/about-developer"><strong>Read the full developer story →</strong></a>
      </p>
    </td>
    <td width="48%" valign="middle" align="center">
      <a href="https://pulsechat.tech/about-developer">
        <img src="./assets/identity-card.svg" alt="developer.config.ts" width="100%" />
      </a>
    </td>
  </tr>
</table>

<img src="./assets/section-divider.svg" width="100%" alt="" />

## `02` // Featured Builds & Open Source

<div align="center">
  <table>
    <tr>
      <td width="50%" align="center" valign="top">
        <a href="https://github.com/2harshpandey/pulse-chat">
          <img src="./assets/showcase-pulsechat.svg" alt="PulseChat Showcase" width="100%" />
        </a>
      </td>
      <td width="50%" align="center" valign="top">
        <a href="https://github.com/2harshpandey/ClipToast">
          <img src="./assets/showcase-cliptoast.svg" alt="ClipToast Showcase" width="100%" />
        </a>
      </td>
    </tr>
  </table>
  <a href="https://github.com/2harshpandey/harshdocs">
    <img src="./assets/showcase-ecosystem.svg" alt="HarshDocs and Open Source Contributions" width="100%" />
  </a>
</div>

<details>
  <summary><strong>Architectural Deep-Dive — PulseChat, ClipToast & Community PRs</strong></summary>
  <br />
  <table>
    <thead>
      <tr>
        <th align="left">Project</th>
        <th align="left">Engineering Highlights</th>
        <th align="left">Links</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>PulseChat</strong><br /><sub>v3.2.0 · Flagship Web App</sub></td>
        <td>
          <ul>
            <li>Native WebSocket messaging with heartbeat keepalives, granular presence (typing, voice recording, media upload, GIF picking), and virtualized <code>react-virtuoso</code> feeds.</li>
            <li>Bounded 5-session multi-device concurrency with hashed tokens, async <code>scrypt</code> auth, SSRF DNS pre-resolution proxy, NoSQL <code>$eq</code> casting, and <code>$unset</code> reply tombstoning.</li>
            <li>36-bar interactive acoustic voice waveforms, mosaic media albums with ZIP export, side-panel media gallery, in-browser photo cropper, and installable PWA.</li>
          </ul>
        </td>
        <td>
          <a href="https://pulsechat.tech">Live App</a><br />
          <a href="https://github.com/2harshpandey/pulse-chat">Repository</a>
        </td>
      </tr>
      <tr>
        <td><strong>ClipToast</strong><br /><sub>v1.1.4 · Windows Utility</sub></td>
        <td>
          <ul>
            <li>Global shortcuts (<code>Ctrl+Alt+G</code> for H.264/AAC MP4, <code>Ctrl+Alt+A</code> / <code>M</code> for 320kbps MP3 with cover art) driven by interactive Windows 11/10 toast notifications.</li>
            <li><strong>Instagram Photo + Music Synthesizer:</strong> Extracts separate high-res image &amp; audio streams and muxes them via FFmpeg into ready-to-share MP4s.</li>
            <li>Firefox auto-detection, smart multi-site <code>cookies.txt</code> merging, per-user NSIS installer, and cryptographically signed idle auto-updates.</li>
          </ul>
        </td>
        <td>
          <a href="https://github.com/2harshpandey/ClipToast">Repository</a><br />
          <a href="https://github.com/2harshpandey/ClipToast/releases">Releases</a>
        </td>
      </tr>
      <tr>
        <td><strong>HarshDocs &amp; PRs</strong><br /><sub>Web Hub &amp; Packaging</sub></td>
        <td>
          <ul>
            <li><strong>HarshDocs:</strong> Responsive personal portal for cloud documents, books, CS courses, and playlists.</li>
            <li><strong>Open Source:</strong> Added ClipToast to <code>antonio-orionus/awesome-video-downloaders</code> (PR #12, merged), submitted WinGet manifest <code>2harshpandey.ClipToast</code> (PR #460777), and <code>awesome-windows</code> (PR #135).</li>
          </ul>
        </td>
        <td>
          <a href="https://github.com/2harshpandey/harshdocs">HarshDocs</a><br />
          <a href="https://github.com/microsoft/winget-pkgs/pull/460777">WinGet PR</a>
        </td>
      </tr>
    </tbody>
  </table>
</details>

<img src="./assets/section-divider.svg" width="100%" alt="" />

## `03` // Tech Stack & Arsenal

<div align="center">

**Frontend & UI Engineering**
<p>
  <img src="https://img.shields.io/badge/React_18-0F172A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 18" />
  <img src="https://img.shields.io/badge/TypeScript-0F172A?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-0F172A?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Vite-0F172A?style=for-the-badge&logo=vite&logoColor=646CFF" alt="Vite" />
  <img src="https://img.shields.io/badge/Styled_Components-0F172A?style=for-the-badge&logo=styledcomponents&logoColor=DB7093" alt="Styled Components" />
  <img src="https://img.shields.io/badge/HTML5-0F172A?style=for-the-badge&logo=html5&logoColor=E34F26" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-0F172A?style=for-the-badge&logo=css&logoColor=663399" alt="CSS3" />
  <img src="https://img.shields.io/badge/PWA-0F172A?style=for-the-badge&logo=pwa&logoColor=5A0FC8" alt="PWA" />
</p>

**Backend, Real-Time & Persistence**
<p>
  <img src="https://img.shields.io/badge/Node.js-0F172A?style=for-the-badge&logo=nodedotjs&logoColor=339933" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express_5-0F172A?style=for-the-badge&logo=express&logoColor=FFFFFF" alt="Express 5" />
  <img src="https://img.shields.io/badge/Native_WebSockets-0F172A?style=for-the-badge&logo=socketdotio&logoColor=22D3EE" alt="Native WebSockets" />
  <img src="https://img.shields.io/badge/MongoDB-0F172A?style=for-the-badge&logo=mongodb&logoColor=47A248" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Cloudinary-0F172A?style=for-the-badge&logo=cloudinary&logoColor=3448C5" alt="Cloudinary" />
</p>

**Windows Automation, Media & Tooling**
<p>
  <img src="https://img.shields.io/badge/PowerShell-0F172A?style=for-the-badge&logo=powershell&logoColor=5391FE" alt="PowerShell" />
  <img src="https://img.shields.io/badge/C%23-0F172A?style=for-the-badge&logo=dotnet&logoColor=512BD4" alt="C#" />
  <img src="https://img.shields.io/badge/NSIS_Installer-0F172A?style=for-the-badge&logo=windows&logoColor=0078D6" alt="NSIS" />
  <img src="https://img.shields.io/badge/yt--dlp-0F172A?style=for-the-badge&logo=youtube&logoColor=FF0000" alt="yt-dlp" />
  <img src="https://img.shields.io/badge/FFmpeg-0F172A?style=for-the-badge&logo=ffmpeg&logoColor=007808" alt="FFmpeg" />
  <img src="https://img.shields.io/badge/Deno-0F172A?style=for-the-badge&logo=deno&logoColor=FFFFFF" alt="Deno" />
  <img src="https://img.shields.io/badge/GitHub_Actions-0F172A?style=for-the-badge&logo=githubactions&logoColor=2088FF" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Netlify-0F172A?style=for-the-badge&logo=netlify&logoColor=00C7B7" alt="Netlify" />
</p>

</div>

<img src="./assets/section-divider.svg" width="100%" alt="" />

## `04` // Live GitHub Telemetry

<div align="center">

<table>
  <tr>
    <td width="50%" align="center" valign="middle">
      <img src="https://github-readme-stats.vercel.app/api?username=2harshpandey&show_icons=true&bg_color=0d1117&title_color=60a5fa&icon_color=818cf8&text_color=cbd5e1&border_color=1e293b&border_radius=14" alt="Harsh Pandey GitHub Stats" width="100%" />
    </td>
    <td width="50%" align="center" valign="middle">
      <img src="https://streak-stats.demolab.com?user=2harshpandey&background=0D1117&border=1E293B&border_radius=14&ring=3B82F6&fire=EC4899&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=818CF8&sideLabels=94A3B8&dates=64748B" alt="Harsh Pandey GitHub Streak" width="100%" />
    </td>
  </tr>
</table>

<br />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=2harshpandey&layout=compact&langs_count=6&bg_color=0d1117&title_color=60a5fa&text_color=cbd5e1&border_color=1e293b&border_radius=14" alt="Most Used Languages" width="480" />

<br /><br />

<img src="./assets/contribution-snake.svg" alt="Animated GitHub Contribution Snake" width="100%" />

</div>

<br />

<div align="center">
  <a href="https://github.com/2harshpandey">
    <img src="./assets/footer-wave.svg" alt="Built from first principles — Harsh Pandey" width="100%" />
  </a>
</div>
