<div align="center">

<a href="https://nexeno.io"><img src="https://github.com/Nexeno-HQ/.github/raw/main/profile/assets/nexeno-logo.svg" alt="Nexeno" height="44"></a>

<h3>Your Nextcloud. Your data. Your rules.</h3>

<p>Enterprise-grade apps for Nextcloud: project management, licence governance<br>
and a professional interface, on infrastructure your organisation controls.</p>

<p>
  <a href="https://nexeno.io"><strong>Website</strong></a> &nbsp;·&nbsp;
  <a href="https://nexeno.io/en/features"><strong>Nexeno Projects</strong></a> &nbsp;·&nbsp;
  <a href="https://nexeno.io/en/services"><strong>Services</strong></a> &nbsp;·&nbsp;
  <a href="https://nexeno.io/en#contact"><strong>Contact us</strong></a>
</p>

<sub>📍 Based in Freiburg, Germany &nbsp;·&nbsp; Made for enterprises, the public sector and education</sub><br>
<sub><strong>English</strong> &nbsp;·&nbsp; <a href="https://github.com/Nexeno-HQ/.github/blob/main/profile/README.de.md">Deutsch</a></sub>

</div>

---

## Our apps

### 📋 Nexeno Projects

![Launching soon](https://img.shields.io/badge/status-launching_soon-f59e0b) ![Nextcloud native](https://img.shields.io/badge/Nextcloud-native-0082c9?logo=nextcloud&logoColor=white)

**Project management that lives inside Nextcloud.** Plan, track and deliver work next to your files, calendars and conversations, without moving project data to another cloud.

<a href="https://nexeno.io/en/features"><img src="https://github.com/Nexeno-HQ/.github/raw/main/profile/assets/nexeno-projects-tour.gif" alt="Tour of Nexeno Projects: Kanban board, calendar, teams, task details and project overview" width="100%"></a>

- **Boards, lists and timelines.** Drag-and-drop Kanban boards, quick list views, and timelines that show dependencies and deadlines before they become problems.
- **Need-to-know access.** Every contributor sees exactly the projects they belong to, and nothing more.
- **Collaboration where the work is.** Comments, mentions and notifications, with Files, Calendar and Talk connected to each project.
- **Privacy by design.** Every field has a clear purpose, a retention rule and a restrictive default.

**[Explore the features →](https://nexeno.io/en/features)** &nbsp;·&nbsp; **[Get launch updates →](https://nexeno.io/en#subscribe)** &nbsp;·&nbsp; **[Talk to us →](https://nexeno.io/en#contact)**

### 🎨 Nexeno Theme

[![Install from the Nextcloud App Store](https://img.shields.io/badge/Nextcloud_App_Store-Install-0082c9?logo=nextcloud&logoColor=white)](https://apps.nextcloud.com/apps/nexeno_theme) [![Latest release](https://img.shields.io/github/v/release/Nexeno-HQ/nexeno_theme?label=release&color=0082c9)](https://github.com/Nexeno-HQ/nexeno_theme/releases) ![Nextcloud 32 to 35](https://img.shields.io/badge/Nextcloud-32_%E2%80%93_35-0082c9)

**A polished, consistent interface for Nextcloud and the apps your team uses every day.** Each person turns it on for themselves, and switching back is one click away.

<a href="https://github.com/Nexeno-HQ/nexeno_theme"><img src="https://github.com/Nexeno-HQ/.github/raw/main/profile/assets/nexeno-theme.png" alt="Nexeno Theme in light and dark mode on desktop, tablet and phone" width="100%"></a>

- **Light, Dark or automatic**, in Nexeno blue, your organisation's colour or each user's own colour.
- **Accessible.** Works with Nextcloud's high-contrast mode at a 7:1 text contrast ratio (WCAG AAA), and respects reduced motion and the OpenDyslexic font.
- **Private.** Nothing leaves your server: no third-party fonts, scripts or tracking.
- **No extra setup.** No background jobs, email server or extra apps, and one command removes every setting.

### ♻️ Nexeno FreeUp

[![Install from the Nextcloud App Store](https://img.shields.io/badge/Nextcloud_App_Store-Install-0082c9?logo=nextcloud&logoColor=white)](https://apps.nextcloud.com/apps/nexeno_freeup) [![Latest release](https://img.shields.io/github/v/release/Nexeno-HQ/nexeno_freeup?label=release&color=0082c9)](https://github.com/Nexeno-HQ/nexeno_freeup/releases) ![Nextcloud 31 to 35](https://img.shields.io/badge/Nextcloud-31_%E2%80%93_35-0082c9)

**Free up licences and storage in Nextcloud, safely and with approval.** FreeUp finds accounts nobody uses any more and files stored many times over, then acts only after an approver says yes.

- **Inactive accounts.** Lists accounts with no login for 4 to 24 months and disables them after approval. Their files stay, and nothing is lost.
- **Duplicate files.** Keeps one copy, gives every other owner a read-only share of it, and moves the extra copies to their owners' trash bins.
- **People are told first.** Users get an email and a notification, plus a waiting period in which signing in keeps their account.
- **Reversible and reported.** One-click restore, a full activity record, PDF reports, CSV exports and an optional monthly licence email for finance.

Ideal for organisations with high turnover, such as universities, schools and public bodies.

## Quality you can verify

Facts about our published apps that you can check for yourself:

| | Nexeno Theme | Nexeno FreeUp |
| --- | :---: | :---: |
| Listed on the official Nextcloud App Store | ✅ | ✅ |
| Signed releases | ✅ | ✅ |
| Supported Nextcloud versions | 32 – 35, 36 in pre-release | 31 – 35 |
| Languages | 12 | 12 |
| Public source code | [AGPL-3.0-or-later](https://github.com/Nexeno-HQ/nexeno_theme) | [AGPL-3.0-or-later](https://github.com/Nexeno-HQ/nexeno_freeup) |
| Published security policy | [✅](https://github.com/Nexeno-HQ/nexeno_theme/security/policy) | [✅](https://github.com/Nexeno-HQ/nexeno_freeup/security/policy) |
| Data handling | Loads nothing from outside services | Reads only what Nextcloud already knows; reports contain counts only |

## Why Nexeno

- 🛡️ **Sovereign by design.** Nexeno runs inside your own Nextcloud, on your hardware or with a provider you choose. Your data stays where you decide, under a contract you can show an auditor.
- ✅ **Made for organisations with obligations.** Approval steps, activity records and restrictive defaults for teams that answer to data protection officers, auditors and procurement rules.
- 🧩 **Native to Nextcloud.** Works with the accounts, groups and files you already manage, so there is no new platform to roll out or approve.

## Quick start

For Nextcloud administrators:

```bash
sudo -u www-data php occ app:install nexeno_theme
sudo -u www-data php occ app:install nexeno_freeup
```

Or open **Apps** in Nextcloud, search for **Nexeno** and click **Download and enable**. Each user then picks the theme under **Personal settings → Appearance and accessibility**, and FreeUp appears in the app menu. FreeUp runs on Nextcloud background jobs, so make sure system cron is set up.

## Services for organisations

Need more than an app? The Nexeno team helps organisations run Nextcloud well, whether or not they use our apps.

- **Installation and setup.** Nextcloud on your own servers or infrastructure, sized for your team from day one.
- **Customisation and branding.** Themes, workflows and app configuration that make Nextcloud your organisation's own platform.
- **Migration.** Files, users and data moved from other platforms with minimal disruption.
- **Managed hosting and support.** Updates, monitoring, backups and security patching, so Nextcloud keeps running without taking up your team's time.

**[See all services →](https://nexeno.io/en/services)** &nbsp;·&nbsp; We usually reply within one working day.

## Security

Found a vulnerability? Please report it privately to **support@nexeno.io**, not in a public issue. Our [security policy](https://github.com/Nexeno-HQ/.github/blob/main/SECURITY.md) explains what to include and how we handle reports.

## Get involved

- ⭐ **Star** the repositories and **rate** the apps on the Nextcloud App Store. It helps other organisations find them.
- 🐞 **Report bugs and ideas** in each app's issue tracker, with your Nextcloud version and the steps to reproduce.
- 📰 **Get release news**, including the Nexeno Projects launch, through the [newsletter](https://nexeno.io/en#subscribe).
- 💬 **Questions and business enquiries:** support@nexeno.io or our [contact form](https://nexeno.io/en#contact).

---

<div align="center">
<sub><a href="https://nexeno.io">nexeno.io</a> &nbsp;·&nbsp; <a href="https://nexeno.io/en/legal-notice">Legal notice</a> &nbsp;·&nbsp; <a href="https://nexeno.io/en/privacy-policy">Privacy policy</a><br>
Nextcloud is a trademark of Nextcloud GmbH.</sub>
</div>
