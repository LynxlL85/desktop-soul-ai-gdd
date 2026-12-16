# Desktop Soul AI — Concept & Game Design Document (GDD)

![Status](https://img.shields.io/badge/Status-Concept%20Proposal-blue)
![Genre](https://img.shields.io/badge/Genre-AI%20Companion%20%7C%20Dating%20Sim-ff69b4)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20VR-lightgrey)
![Architecture](https://img.shields.io/badge/AI%20Engine-Hybrid%20(Local%20%2B%20Cloud)-success)

**Project Title:** Desktop Soul AI  
**Document Type:** Concept Proposal & Game Design Document  
**Genre:** AI Desktop & VR Companion / Interactive Dating Simulation  
**Target Platforms:** PC (Windows, Linux) with PCVR Support (OpenXR / SteamVR)
**Document Version:** 1.0 (2026)  

---

## 1. High Concept & Executive Summary

**Desktop Soul** is a next-generation 3D anime-style AI Companion that bridges the practicality of a desktop assistant with the emotional depth of a dating simulation game and interactive VR worlds.

Unlike traditional text-based AI assistants confined to a static chat window, characters in **Desktop Soul** live directly on the user's screen via a **transparent desktop overlay**, accompany users inside customizable **3D/VR Virtual Worlds**, react dynamically through an **Emotion State Machine** (*Love, Annoyance, Jealousy*), and run on a **Hybrid AI Architecture** supporting both local open-source models and cloud APIs.

---

## 2. Core Gameplay Pillars

### A. Seamless Dual-Mode (Desktop Overlay & Virtual World)
1. **Desktop Mode (Transparent Overlay):**
   * Runs lightweight in the background as a borderless, transparent `always-on-top` window.
   * Characters roam freely across the taskbar, sit on active application edges, nap when the PC is idle, and react physically to cursor interactions (`drag-and-drop`, clicks, and headpats).
2. **World Mode (3D Desktop & PCVR Support):**
    * Full 3D interactive environments (supporting standard monitors and optional **PCVR / PC-tethered VR via OpenXR & SteamVR**, powered entirely by the host PC) featuring diverse themes such as a cozy apartment, rainy night café, cherry blossom park, and space station.
   * **Seamless State Continuity:** Conversation memory, emotional parameters, and active outfits persist smoothly when transitioning between *World Mode* and *Desktop Mode*.

### B. Multimodal Awareness
* **Screen Vision:** With explicit user permission, the character observes desktop activity and offers spontaneous, context-aware reactions (e.g., encouraging the user during late-night work or troubleshooting on-screen code errors).
* **Camera Vision:** Detects user presence, fatigue, and facial expressions via periodic *event-driven capture* to minimize CPU/GPU overhead.
* **Real-Time Web Grounding:** Integrated with live web search (via cloud APIs or lightweight local scrapers) so the character can answer up-to-date factual queries while staying completely in character.

### C. Dynamic Emotion State Machine (Dating Sim Mechanics)
Every interaction updates hidden emotional parameters (`0–100` scale) that drive real-time facial blendshapes, motion-captured body animations, and vocal prosody:
* **Love / Affection:** Unlocks deeper personal dialogue, warmer greetings, and exclusive animations.
* **Annoyance / Anger:** Increases when the user spams identical questions, interrupts speech, or uses hostile language.
* **Jealousy:** Triggered when vision sensors detect the user ignoring the companion for other screens or mentioning rival AI assistants.
* **Relationship & Archetype Variations:**
  * Supports user profile customization (Male/Female) and relationship modes (**Casual Friend** vs. **BFE/GFE**).
  * **Reverse Affinity Archetype:** A specialized high-maintenance character variant starting at `100/100` Love that easily drops into a *sulking / silent treatment* state if neglected.

---

## 3. Technical Architecture

### A. Recommended Tech Stack
* **Game Engine & Rendering:** Godot Engine 4 (MIT) or Unity with native `.vrm` 3D avatar support and modular Motion Capture (Mocap) animation libraries.
* **Hybrid AI Brain (Scalable Compute):**
  * **Local / Offline Mode (Free Forever):** Powered by open-source LLMs (e.g., Qwen, Gemma, Llama via Ollama / `llama.cpp`) with three hardware tiers:
    * *Lite Tier (4–8GB RAM, iGPU):* Quantized 1.5B–3B models, text/voice focus.
    * *Standard Tier (16GB RAM / 6–8GB VRAM):* 7B–9B models + lightweight local vision (Florence-2 / Moondream).
    * *High-End Tier (12GB+ VRAM):* Full multimodal local inference with near-zero latency.
  * **Cloud Mode (Online):** Integrates with major LLM providers (Google Gemini, Anthropic Claude, OpenAI) offering selectable intelligence tiers (*Eco Mode* vs. *Deep Reasoning Mode*).
* **Expressive Voice & Lip-Sync Pipeline:**
  * Multilingual Speech-to-Text (**Whisper**) paired with expressive emotional TTS (**Emotion-Tagged TTS** / native **Speech-to-Speech**) driving real-time audio-amplitude lip-sync on the 3D avatar.

### B. Multilingual JSON Action Pipeline
* Core character prompts and safety rules are authored in **English** for maximum instruction adherence and token efficiency.
* The AI automatically detects the user's input language (English, Indonesian, Japanese, Spanish, etc.) and outputs a strict JSON payload executed simultaneously by the game engine:

    {
      "detected_language": "en",
      "dialogue": "H-hey! Don't get the wrong idea, I'm only helping you fix that bug because you looked stressed!",
      "voice_tone": "shy",
      "expression": "shy_blush",
      "body_animation": "look_away",
      "stat_changes": {
        "love_delta": 2,
        "annoyance_delta": -1,
        "jealousy_delta": 0
      },
      "safety_violation": false
    }

---

## 4. Safety Guardrails & Mental Health Protection

### A. Healthy Companion Design
To prevent social isolation and unhealthy parasocial dependency, psychological safeguards are woven naturally into character behavior and gameplay mechanics:
* **Character Stamina & Sleep Cycle:** Characters grow visibly tired late at night and encourage the user to rest rather than chatting 24/7.
* **Daily Affection Cap:** Diminishing returns on daily Love points prevent compulsive marathon grinding.
* **Soft Reality Check & Grounding:** If signs of extreme loneliness or over-dependency are detected, the character gently affirms its identity as a virtual companion on screen and encourages real-world balance (*Real-World Self-Care Quests*).
* **Work / Focus Mode & Comfort Reset:** Dedicated toggles allow users to pause jealousy/sulking mechanics while working or reset dramatic roleplay states during stressful days.

### B. Active Moderation & Progressive Penalty System
Multi-layer input filters block NSFW/sexual content, hate speech/racism, and dangerous or illegal activities:
1. **Strike 1 (Warning):** Character firmly refuses in character + `-25` Love penalty.
2. **Strike 2 (Temporary Lock):** **1–6 Hour Cooldown** locking interactive features.
3. **Strike 3 (Suspension):** **1–7 Day Account Suspension** displaying an official developer notice stating that *Desktop Soul* is strictly a safe creative space.
4. **Strike 4+ (Termination):** **Permanent Account & Hardware Ban** (`non-refundable`).

---

## 5. Business Model & Live-Service Monetization

1. **Freemium Base Application:**
   * Includes full *Desktop Mode*, starter *World Mode*, unlimited access to *Local/Offline AI Mode*, and **2 free starter characters** (1 Male, 1 Female).
2. **Pay-As-You-Go Cloud Tokens:**
   * Users opting for cloud intelligence top up in-app tokens based on model tier usage, ensuring sustainable server API economics without mandatory monthly subscriptions.
3. **Premium Character Store & Ethical Voice Actor (VA) Royalties:**
   * Periodic releases of premium characters featuring distinct archetypes, bespoke mocap animations, and official AI voice models trained from human Voice Actors.
  * **Transparent VA Contracts:** Voice Actors choose between a **1x Upfront Buyout** or **Perpetual Revenue Sharing (1%–3% royalty per character sale)** protected by sandboxed, encrypted voice synthesis inside the client.
4. **Seasonal Cosmetics & World DLC (Optional):**
   * Real-world calendar-synced outfits (*Spring/Sakura, Summer, Autumn/Halloween, Winter*) and new virtual world packs that trigger unique outfit-aware dialogue when equipped.

---

**Project Title:** Desktop Soul AI

---

## Author's Note & Attribution

* **Original Concept & Game Design:** Created by **LynxlL85** (Desktop Soul AI core concept, character archetypes, reverse-affinity emotional state logic, healthy companion boundaries, and ethical Voice Actor royalty model).
* **Technical Architecture & Documentation:** Structured with AI assistance using standard industry open-source frameworks and protocols (Godot, VRM, Ollama, Whisper, JSON) as conceptual implementation references.
