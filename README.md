<div align="center">

### Hi, I'm Simone 👋

iOS Developer at **SRF** (Swiss Radio and Television) · Based in Switzerland 🇨🇭

![Swift](https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0071E3?style=flat&logo=swift&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

</div>

I mostly build iPhone apps with **Swift** and **SwiftUI**, and like to dig into algorithmic trading, quantum computing and AI on the side.

## What I'm building

### 词 Cidian

![Status: In development](https://img.shields.io/badge/Status-In_development-F5A623?style=flat)

A Chinese to English dictionary for iPhone that works fully offline. Still in development.

- **Dictionary** based on CC-CEDICT with example sentences, character breakdowns and audio
- **Sentence splitting** for any Chinese text you type or paste in
- **Flashcards** with spaced repetition, daily reviews and streaks
- **AI stories** written only from the words you saved, with pinyin and translation on demand

`SwiftUI` `SwiftData` `SQLite FTS5` `OpenRouter`

<p align="center">
  <img src="assets/cidian-word.png" width="240" alt="Cidian word with example sentences" />
  <img src="assets/cidian-progress.png" width="240" alt="Cidian study progress" />
  <img src="assets/cidian-story.png" width="240" alt="Cidian AI story with pinyin" />
</p>

### ♞ Chessory

[![Download on the App Store](https://img.shields.io/badge/Download_on_the-App_Store-0D96F6?style=flat&logo=apple&logoColor=white)](https://apps.apple.com/app/chessory/id6823947174)

An iPhone companion for Chessnut electronic chessboards, now live on the [App Store](https://apps.apple.com/app/chessory/id6823947174).

- **Live recording** of games played on the real board over Bluetooth, with LEDs showing misplaced pieces
- **Chess clock** with Fischer increments, low time alerts and click sounds
- **Game review** with Stockfish: accuracy, evaluation graph and move classification
- **Friends** to watch live and share games with through Game Center and iCloud

`SwiftUI` `SwiftData` `Core Bluetooth` `Stockfish` `CloudKit`

<p align="center">
  <img src="assets/chessory-rated.png" width="240" alt="Chessory: every move, rated" />
  <img src="assets/chessory-board.png" width="240" alt="Chessory: play on a real board" />
  <img src="assets/chessory-report.png" width="240" alt="Chessory: see how you played" />
</p>
<p align="center">
  <img src="assets/chessory-live.png" width="240" alt="Chessory: watch friends play live" />
  <img src="assets/chessory-clock.png" width="240" alt="Chessory: a clock built in" />
  <img src="assets/chessory-games.png" width="240" alt="Chessory: every game, saved" />
</p>

## Open source contributions

🍎 **[Apple Container](https://github.com/apple/container)**
- Added the `container cp` command for copying files between host and container → [PR #1190](https://github.com/apple/container/pull/1190) ✅
- Fixed duplicated environment variables when overriding a Dockerfile `ENV` → [PR #1218](https://github.com/apple/container/pull/1218) ✅

🍎 **[Apple Containerization](https://github.com/apple/containerization)**
- Added path resolution for CopyIn using Stat → [PR #727](https://github.com/apple/containerization/pull/727) ✅
