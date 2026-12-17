<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Arman Samary. I design and ship AI-native products, end to end. Next to it the icons of twelve apps." width="100%">
</picture>

I'm a product engineer with a computer science degree, based in Germany. I take products from the first sketch to the App Store: product, interface, architecture, backend, release, support. **Twelve of my apps are live**, and most of my recent work is about one question: how do you let a language model act for someone without it acting against them?

## Start here

<table>
<tr><td><img src="assets/icons/scoops.png" width="56" alt=""></td><td><strong><a href="https://github.com/SPRTCS/scoops">Scoops</a></strong> · open source<br>A self-hosted team of AI agents for iPhone, iPad, Mac and Watch. They plan, use tools and a computer, hand work to each other, and ask before anything leaves the house. Swift and Python, Apache 2.0.</td></tr>
<tr><td><img src="assets/icons/voice-writer.png" width="56" alt=""></td><td><strong><a href="https://github.com/SPRTCS/voice-writer-showcase">Voice Writer</a></strong> · on the App Store<br>Dictation that checks what the model did to your words: numbers, negations, names, and thanks you never said.</td></tr>
<tr><td><img src="assets/icons/snipsnap.png" width="56" alt=""></td><td><strong><a href="https://github.com/SPRTCS/snipsnap-showcase">SnipSnap</a></strong> · on the Mac App Store<br>A video editor that agents can operate through MCP, with transactions, undo and confirmations.</td></tr>
<tr><td><img src="assets/icons/cadence.png" width="56" alt=""></td><td><strong><a href="https://github.com/SPRTCS/cadence-showcase">Cadence</a></strong> · private, shown under a codename<br>An operations app whose MCP server gives an agent exactly the rights of the person it works for.</td></tr>
</table>

## Apps

| | App | What it is | Details | Get it |
|---|---|---|---|---|
| <img src="assets/icons/atrium.png" width="36" alt=""> | **Atrium** | A second brain for your AI: an organised knowledge vault with an MCP server | [Showcase](https://github.com/SPRTCS/atrium-showcase) | [App&nbsp;Store](https://apps.apple.com/de/app/id6778931055) |
| <img src="assets/icons/draw.png" width="36" alt=""> | **Draw** | A native hand-drawn whiteboard with on-device diagrams and agent edits you can undo | [Showcase](https://github.com/SPRTCS/draw-showcase) | [App&nbsp;Store](https://apps.apple.com/us/app/draw-native-whiteboard/id6815704744) |
| <img src="assets/icons/smallnote.png" width="36" alt=""> | **Smallnote** | A paper notebook for iPhone, iPad and Watch | [Showcase](https://github.com/SPRTCS/smallnote-showcase) | [App&nbsp;Store](https://apps.apple.com/us/app/smallnote/id6828976879) |
| <img src="assets/icons/airbox.png" width="36" alt=""> | **Airbox** | Temporary file rooms for workshops and events | [Showcase](https://github.com/SPRTCS/airbox-showcase) | [App&nbsp;Store](https://apps.apple.com/us/app/airbox/id6791186854) |
| <img src="assets/icons/imagy.png" width="36" alt=""> | **Imagy** | A private photo app for close friends | [Showcase](https://github.com/SPRTCS/imagy-showcase) | [App&nbsp;Store](https://apps.apple.com/us/app/imagy-bilder-teilen/id6797298654) |
| <img src="assets/icons/swifly.png" width="36" alt=""> | **Swifly** | Turns an iPhone or iPad into a macro board for the Mac | [Showcase](https://github.com/SPRTCS/swifly-showcase) | [App&nbsp;Store](https://apps.apple.com/us/app/swifly-fast-macros/id6799517739) |
| <img src="assets/icons/lori-stories.png" width="36" alt=""> | **Lori&nbsp;Stories** | Personal bedtime stories, written and read aloud | [Showcase](https://github.com/SPRTCS/lori-stories-showcase) | [App&nbsp;Store](https://apps.apple.com/de/app/lori-stories/id6751772882) |
| <img src="assets/icons/equalz.png" width="36" alt=""> | **Equalz** | A canvas calculator where results stay connected | [Showcase](https://github.com/SPRTCS/equalz-showcase) | [App&nbsp;Store](https://apps.apple.com/us/app/equalz/id6758153993) |
| <img src="assets/icons/orbit-mobile.png" width="36" alt=""> | **Orbit** | An Arc-style browser on Chromium, built on [Ardia](https://github.com/mantrakp04/ardia) | [Source](https://github.com/SPRTCS/orbit) | [App&nbsp;Store](https://apps.apple.com/app/id6829252959) |

**In development:** [Brief](https://github.com/SPRTCS/brief-showcase), an AI-native mail client · [AIS Code](https://github.com/SPRTCS/ais-code-showcase), coding agents on your Mac, steered from your phone · [Orbit Desk](https://github.com/SPRTCS/orbit-desk-showcase), remote desktop for your own machines · [Lullu](https://github.com/SPRTCS/lullu-showcase), baby and pregnancy tracking synced through the parents' own iCloud

## Engineering approach

I own each product end to end, from requirements and interface design to architecture, backend, release and operations. The same principles apply across all of them:

- **Deterministic control over AI.** Models propose, code decides. Permissions, payments, outgoing messages and deletions are enforced in code, never by a prompt alone.
- **Tests where failure is expensive.** Automated tests focus on [authorization](https://github.com/SPRTCS/imagy-showcase), [billing](https://github.com/SPRTCS/lori-stories-showcase), [sync](https://github.com/SPRTCS/brief-showcase) and [live data migrations](https://github.com/SPRTCS/cadence-showcase).
- **Data safety by design.** When a step fails, the user's work is preserved and can be recovered.
- **Repeatable releases.** Most apps are built in Xcode Cloud and go through TestFlight before the App Store. In [Voice Writer](https://github.com/SPRTCS/voice-writer-showcase), a failing test stops the release.
- **Documented decisions.** Each showcase covers the key trade-offs, how the product is tested and its known limits.

AI coding agents are part of my daily workflow. I define the architecture and constraints, review and test the output, and take responsibility for everything that ships.

## Contact

[armansamary@gmail.com](mailto:armansamary@gmail.com) · [App Store](https://apps.apple.com/us/developer/id1549472681)

The app showcases contain documentation and code excerpts. I'm happy to walk through the private source in an interview.
