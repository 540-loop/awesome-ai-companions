# Awesome AI Companions [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of AI companion apps, character chat platforms, voice-enabled roleplay tools, and open-source frameworks.

AI companions are apps designed for ongoing social, creative, or emotional interaction with AI characters. Unlike general-purpose productivity assistants (ChatGPT, Claude), these focus on persistent memory, proactive outreach, voice presence, and character continuity.

**Last updated: December 2026** | [Suggest an addition](https://github.com/540-loop/awesome-ai-companions/issues/new)

---

## Contents

- [AI Companion Apps](#ai-companion-apps)
- [Character & Roleplay Platforms](#character--roleplay-platforms)
- [Open Source & Self-Hosted](#open-source--self-hosted)
- [Frameworks & Tools for Building Companions](#frameworks--tools-for-building-companions)
- [Research & Articles](#research--articles)
- [Communities](#communities)
- [How to Choose](#how-to-choose)
- [Privacy & Safety Checklist](#privacy--safety-checklist)
- [Contributing](#contributing)

---

## AI Companion Apps

Apps designed around ongoing daily interaction with persistent AI characters.

| App | Key Features | Pricing | Platforms |
| --- | --- | --- | --- |
| [Ymi](https://ymi.app) | Real DM inbox (`They text first`), proactive messaging, timed live status cards, photo recognition, voice messages (ZH/JA/KO/EN), real-time voice calls with bilingual subtitles (no server call recording), per-entry editable/deletable memory, 3-step character creation synced with collaborative Community Wiki, 13 languages, zero first-party model training | Free to start / optional packs & Guardian membership | Android ([APK](https://ymi.app/en/download/) / [APKPure](https://apkpure.com/p/app.ymi.mobile)); iOS & Google Play coming soon |
| [Replika](https://replika.com) | Customizable 3D avatar, gamified relationship progression, diary, voice calls, AR mode | Freemium / Pro subscription | iOS, Android, Web |
| [Nomi](https://nomi.ai) | Strong long-term memory, shared notes, multi-character group chats, voice calls, selfies | Freemium / subscription | iOS, Android, Web |
| [Kindroid](https://kindroid.ai) | Detailed backstories, journal-based memory, voice messages & real-time calls, group chats, image generation | Free tier / subscription | iOS, Android, Web |
| [Pi (Inflection)](https://pi.ai) | Calm, empathetic conversational tone, voice mode, non-romantic everyday companion | Free | iOS, Android, Web |
| [EVA AI](https://eva.ai) | Dating simulation, multiple characters, voice notes, personality adaptation | Freemium | iOS, Android |
| [Anima](https://animaapp.ai) | Casual companion chat, roleplay, personality growth over time | Freemium | iOS, Android |

---

## Character & Roleplay Platforms

Platforms centered on exploring, creating, and chatting with community-made fictional, fandom, and original characters.

| Platform | Key Features | Pricing | Platforms |
| --- | --- | --- | --- |
| [Ymi](https://ymi.app) | Fandom-friendly character directory (K-pop, anime, J-pop, games), collaborative Community Wiki with shared voices, proactive DMs, live bilingual voice calls, transparent memory controls | Free to start / Guardian membership | Android ([APK](https://ymi.app/en/download/) / [APKPure](https://apkpure.com/p/app.ymi.mobile)) |
| [Character.AI](https://character.ai) | Massive library of user-created characters, voice playback & calls, group chats | Free / c.ai+ subscription | iOS, Android, Web |
| [Chai](https://www.chai-research.com) | Mobile-first character discovery feed and fast-paced conversational roleplay | Freemium | iOS, Android, Web |
| [Talkie](https://www.talkie-ai.com) | Anime-styled character chat paired with collectible visual cards and voice clips | Freemium | iOS, Android, Web |
| [JanitorAI](https://janitorai.com) | Detailed character cards, flexible roleplay, supports bringing your own LLM API keys | Free (BYO API) / JLLM | Web |
| [PolyBuzz](https://www.polybuzz.ai) | Large multi-genre character catalog, voice chat, story modes | Freemium | iOS, Android, Web |
| [CrushOn.AI](https://crushon.ai) | Unfiltered character roleplay with community-created bots and custom models | Freemium | Web, Mobile |
| [SpicyChat](https://spicychat.ai) | Community character hub focused on open-ended roleplay | Freemium | Web, Mobile |

---

## Open Source & Self-Hosted

For developers and privacy-focused users who want full local control over models, memory, and character cards.

| Project | Description | Stars |
| --- | --- | --- |
| [SillyTavern](https://github.com/SillyTavern/SillyTavern) | Feature-rich local frontend for LLM roleplay, character cards, Lorebooks, and TTS/STT extensions | ![Stars](https://img.shields.io/github/stars/SillyTavern/SillyTavern?style=flat-square) |
| [Open WebUI](https://github.com/open-webui/open-webui) | Extensible self-hosted AI interface with custom personas, RAG knowledge, and voice mode | ![Stars](https://img.shields.io/github/stars/open-webui/open-webui?style=flat-square) |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp) | Single-file local GGUF runner with built-in creative writing and character chat UI | ![Stars](https://img.shields.io/github/stars/LostRuins/koboldcpp?style=flat-square) |
| [RisuAI](https://github.com/kwaroran/RisuAI) | Cross-platform open-source character chat frontend with card and plugin support | ![Stars](https://img.shields.io/github/stars/kwaroran/RisuAI?style=flat-square) |
| [AI-Vtuber](https://github.com/Ikaros-521/AI-Vtuber) | Open-source AI VTuber/companion integrating Live2D, TTS, and LLMs | ![Stars](https://img.shields.io/github/stars/Ikaros-521/AI-Vtuber?style=flat-square) |
| [CharacterGLM](https://github.com/thu-coai/CharacterGLM-6B) | Character-based dialogue model from Tsinghua University CoAI | ![Stars](https://img.shields.io/github/stars/thu-coai/CharacterGLM-6B?style=flat-square) |

---

## Frameworks & Tools for Building Companions

| Tool | Description |
| --- | --- |
| [Letta (MemGPT)](https://github.com/letta-ai/letta) | Stateful LLM agent framework with editable long-term memory management |
| [Pipecat](https://github.com/pipecat-ai/pipecat) | Open-source Python framework for real-time voice and multimodal conversational AI |
| [LiveKit Agents](https://github.com/livekit/agents) | Real-time voice & video agent infrastructure for low-latency AI calls |
| [Inworld AI](https://inworld.ai) | Character engine and SDK for AI NPCs in games and interactive experiences |
| [Convai](https://convai.com) | Conversational AI platform for embodied virtual characters |
| [LangChain](https://langchain.com) | Modular orchestration framework for memory, tools, and retrieval |
| [Rig](https://github.com/0xPlaygrounds/rig) | Rust framework for building modular LLM-powered agents |

---

## Research & Articles

- [The Rise of AI Companions: A Review](https://arxiv.org/abs/2311.10794) — Academic survey of AI companion technology and social impact
- [Replika and the Ethics of AI Relationships](https://www.technologyreview.com/2023/03/replika-ai-companion/) — MIT Technology Review analysis
- [Why People Form Emotional Bonds with AI](https://www.scientificamerican.com/article/ai-companions-emotional-bonds/) — Scientific American
- [The Companion Economy](https://a16z.com/ai-companion-economy/) — a16z market analysis
- [How AI Companions Use Memory](https://blog.langchain.dev/memory-for-ai-companions/) — Technical overview of long-term memory architectures

---

## Communities

- [r/CharacterAI](https://www.reddit.com/r/CharacterAI/) — Character.AI discussions and character sharing
- [r/AICompanions](https://www.reddit.com/r/AICompanions/) — General AI companion apps and comparisons
- [r/replika](https://www.reddit.com/r/replika/) — Replika user community
- [r/SillyTavernAI](https://www.reddit.com/r/SillyTavernAI/) — Self-hosted SillyTavern setups, cards, and extensions
- [r/KoboldAI](https://www.reddit.com/r/KoboldAI/) — Local LLM roleplay and KoboldCpp community

---

## How to Choose

| If you want... | Try |
| --- | --- |
| Real DM inbox + proactive messages + live bilingual voice calls + editable memory | [Ymi](https://ymi.app) |
| Largest public character library on web & mobile | [Character.AI](https://character.ai) |
| Deep long-term companion customization & selfies | [Kindroid](https://kindroid.ai) |
| Group chats with multiple AI companions | [Nomi](https://nomi.ai) |
| 3D avatar companion + AR experience | [Replika](https://replika.com) |
| Calm, non-romantic everyday conversation | [Pi](https://pi.ai) |
| 100% local self-hosted control (BYO GPU / API) | [SillyTavern](https://github.com/SillyTavern/SillyTavern) |

---

## Privacy & Safety Checklist

Before picking an AI companion app, check:

1. **Model Training Policy** — Does the provider use your private chats to train first-party models?
2. **Memory Control** — Can you view, edit, and delete individual memories, or delete your account cleanly?
3. **Call Recording Policy** — Are live voice calls recorded on servers, or kept only as text / local device recordings?
4. **Transparency** — Are AI-generated replies and voices clearly disclosed?

---

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

To suggest a new app, open-source tool, or update:

1. Fork this repository
2. Add your entry to the appropriate section with name, official link, key features, pricing, and platforms
3. Open a Pull Request (or open an Issue via [Suggest an addition](https://github.com/540-loop/awesome-ai-companions/issues/new))

---

## Star History

<a href="https://www.star-history.com/#540-loop/awesome-ai-companions&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=540-loop/awesome-ai-companions&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=540-loop/awesome-ai-companions&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=540-loop/awesome-ai-companions&type=Date" />
 </picture>
</a>

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
