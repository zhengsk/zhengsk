<h1 align="center">Hi, I'm ShaoKai Zheng 👋</h1>

<p align="center">
  Front-end / full-stack engineer in Hangzhou with 15 years of shipping web products, from Vue, React and Next.js front ends to Node.js back ends, most recently leading front-end teams.<br>
  On the side I build native Mac apps: small, fast tools that live in the menu bar, answer to a keyboard shortcut, and get out of your way.
</p>

<p align="center">
  <a href="https://overlay.top">overlay.top</a> ·
  <a href="https://kopit.app">kopit.app</a> ·
  <a href="mailto:hello@kopit.app">hello@kopit.app</a>
</p>

## What I'm building

<table>
  <tr>
    <td align="center" width="96">
      <a href="https://overlay.top"><img src="assets/overlay.png" width="72" alt="Overlay icon"></a>
    </td>
    <td>
      <strong><a href="https://overlay.top">Overlay</a></strong> — a summonable web workspace that floats above your fullscreen apps.<br>
      One shortcut brings AI, docs, dashboards, and everyday web tools above whatever you're working in. Tabs, groups, free-form split layouts, edge-hiding, built-in notes and terminal.
      <div><sub>macOS · <a href="https://overlay.top">Website</a> · <a href="https://apps.apple.com/app/id6796396728?mt=12">Mac App Store</a> (<a href="https://apps.apple.com/cn/app/id6796396728?mt=12">CN</a>)</sub></div>
    </td>
  </tr>
  <tr>
    <td align="center" width="96">
      <a href="https://kopit.app"><img src="assets/kopit.svg" width="72" alt="Kopit icon"></a>
    </td>
    <td>
      <strong><a href="https://kopit.app">Kopit</a></strong> — keyboard-first clipboard memory for Mac.<br>
      Never copy it twice. Text, links, images, colors, files and even text inside images, all searchable, all pasted without leaving the app you're in.
      <div><sub>macOS · <a href="https://kopit.app">Website</a> · <a href="https://apps.apple.com/app/id6798485270?mt=12">Mac App Store</a> (<a href="https://apps.apple.com/cn/app/id6798485270?mt=12">CN</a>)</sub></div>
    </td>
  </tr>
  <tr>
    <td align="center" width="96">
      <a href="https://framit.kopit.app"><img src="assets/framit.svg" width="72" alt="Framit icon"></a>
    </td>
    <td>
      <strong><a href="https://framit.kopit.app">Framit</a></strong> — screenshots, scrolling capture and screen recording for Mac.<br>
      Capture, then get to work: copy it, copy the text inside it, mark it up, pin it above your windows. Free.
      <div><sub>macOS · <a href="https://framit.kopit.app">Website</a> · in active development</sub></div>
    </td>
  </tr>
  <tr>
    <td align="center" width="96">
      <a href="https://markit.kopit.app">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/markit-dark.svg">
          <img src="assets/markit-light.svg" width="72" alt="Markit icon">
        </picture>
      </a>
    </td>
    <td>
      <strong><a href="https://markit.kopit.app">Markit</a></strong> — a Markdown editor for Mac that leaves your notes as plain files.<br>
      True WYSIWYG editing, strict GFM, and an ordinary <code>.md</code> on disk. Commit it, sync it, open it in VS Code. Your writing never needs migrating.
      <div><sub>macOS · <a href="https://markit.kopit.app">Website</a> · <a href="https://apps.apple.com/app/id6804651408?mt=12">Mac App Store</a> (<a href="https://apps.apple.com/cn/app/id6804651408?mt=12">CN</a>)</sub></div>
    </td>
  </tr>
  <tr>
    <td align="center" width="96">
      <a href="https://cal.kopit.app"><img src="assets/lilical.svg" width="72" alt="LiLi Cal icon"></a>
    </td>
    <td>
      <strong><a href="https://cal.kopit.app">LiLi Cal · 历历</a></strong> — a calendar and tasks companion for your Mac menu bar.<br>
      Events, tasks, Pomodoro, countdowns, lunar dates, solar terms and public holidays for 150+ countries. Two-way sync with Apple Calendar and Reminders. No account, nothing tracked.
      <div><sub>macOS · iOS · <a href="https://cal.kopit.app">Website</a> · <a href="https://apps.apple.com/app/id6792025726?mt=12">Mac App Store</a> (<a href="https://apps.apple.com/cn/app/id6792025726?mt=12">CN</a>)</sub></div>
    </td>
  </tr>
</table>

## How they're made

- **Native first.** Swift, AppKit and SwiftUI, built with SwiftPM. Global hotkeys via Carbon so nothing needs Accessibility permission. Domain logic lives in UI-free packages and is covered by hundreds of `swift test` cases per app.
- **Two release lines per app.** A Mac App Store build, plus a direct-download build with Sparkle auto-updates where it makes sense.
- **Websites on the edge.** Every product site is Next.js on Cloudflare Workers, localized into eight languages, and reads the same update manifest the app's updater does, so the site and the app never drift apart.
- **Shared plumbing.** A common licensing backend (Cloudflare Workers + D1) and a small release console I built to ship all of the above from one place.

## Get in touch

- 📫 [hello@kopit.app](mailto:hello@kopit.app)
- 🌐 [overlay.top](https://overlay.top) · [kopit.app](https://kopit.app)
- 📍 Hangzhou, China

---

<details>
<summary>中文简介</summary>
<br>

杭州前端 / 全栈工程师，15 年 Web 开发经验（Vue、React、Next.js、Node.js），带过前端团队。业余做 macOS 原生应用：常驻菜单栏、快捷键唤起、不打扰。

- **[Overlay](https://overlay.top)** — 一键唤起、浮在全屏应用之上的网页工作台
- **[Kopit](https://kopit.app)** — 键盘优先的 macOS 剪贴板管理器
- **[Framit](https://framit.kopit.app)** — 截图 / 滚动截屏 / 录屏 / 贴图（开发中，免费）
- **[Markit](https://markit.kopit.app)** — 所见即所得的 Markdown 编辑器，磁盘上只留标准 `.md`
- **[历历 · LiLi Cal](https://cal.kopit.app)** — 菜单栏日历：农历、节气、法定节假日（含调休）、倒数日、番茄钟，与系统日历 / 提醒事项双向同步

</details>
