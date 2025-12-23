# Papercut

> AI-powered motion for static images. Make scrapbook scenes come alive.

![Status](https://img.shields.io/badge/status-early%20development-yellow)
![License](https://img.shields.io/badge/license-MIT-blue)

## What is Papercut?

Turn static images into living scrapbook animations with just a few lines of code.

### The Problem
Creating motion graphics for documentary-style content is slow and expensive:
- Manual keyframing in After Effects: 8-12 min per shot
- Generic AI video tools: expensive, unpredictable, wrong aesthetic
- Template marketplaces: require After Effects, not customizable

### The Papercut Solution
AI-powered Remotion templates that understand your content:
```typescript
import { ScrapbookScene, AnimatedEyes } from '@papercut/core';

<ScrapbookScene>
  <Character src="cleopatra.png" />
  <AnimatedEyes 
    lookAt="narrative-focus"  // AI follows the story
    blinkPattern="natural"
  />
</ScrapbookScene>
```

**Result:** Professional scrapbook animation in 30 seconds.

---

## Current Status (December 2024)

🚧 **Early Development** - Building in public

**What works:**
- [ ] Basic Remotion setup
- [ ] Static scrapbook compositions
- [ ] Manual eye animation

**Coming soon:**
- [ ] AI eye detection (MediaPipe)
- [ ] Intelligent motion paths
- [ ] Paper texture effects
- [ ] n8n workflow integration

---

## Why Scrapbook Aesthetic?

The scrapbook look solves three problems:

1. **Algorithmically unique** - stands out from generic AI content
2. **Production efficient** - no filming, just AI-generated cutouts
3. **Emotionally effective** - nostalgic + uncanny valley = engagement

**Perfect for:**
- Documentary creators
- Historical content
- True crime channels
- Educational shorts
- Faceless YouTube automation

---

## Roadmap

### Phase 1: Core Animation Engine (Weeks 1-2)
- [ ] AnimatedEyes component
- [ ] Blink patterns (natural, expressive, idle)
- [ ] Look-at-target motion
- [ ] Basic paper textures

### Phase 2: AI Intelligence (Weeks 3-4)
- [ ] Automatic eye detection
- [ ] Scene composition analysis
- [ ] Motion path generation
- [ ] Emotional state mapping

### Phase 3: Production Pipeline (Weeks 5-6)
- [ ] Airtable integration
- [ ] n8n workflow templates
- [ ] Batch rendering
- [ ] YouTube upload automation

### Phase 4: Product Launch (Month 2+)
- [ ] Web UI at papercut.studio
- [ ] Template marketplace
- [ ] SaaS offering

---

## Tech Stack

**Core:**
- [Remotion](https://www.remotion.dev/) - Programmatic video generation
- [TypeScript](https://www.typescriptlang.org/) - Type safety

**AI Layer:**
- [MediaPipe](https://mediapipe.dev/) - Face/eye detection
- [Claude](https://www.anthropic.com/claude) via MCP - Scene analysis
- [Kei.ai](https://kei.ai/) - Image/video generation

**Automation:**
- [n8n](https://n8n.io/) - Workflow orchestration
- [Airtable](https://airtable.com/) - Project management
- [ElevenLabs](https://elevenlabs.io/) - Voiceover generation

---

## Contributing

Papercut is open source (MIT License). Contributions welcome!

**Current needs:**
- [ ] Remotion developers - help build motion templates
- [ ] Designers - scrapbook aesthetic examples
- [ ] Testers - try early builds, report issues

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## License

MIT © 2024 [DLTSYSTM32]

**Why MIT?** 
- Anyone can use the core library (drives adoption)
- Commercial SaaS built on top (papercut.studio)
- Agency/consulting offers for custom implementations

---

## Acknowledgments

Inspired by:
- Documentary creators who spend hours in After Effects
- The faceless YouTube automation community
- Nick Saraev's directive/execution framework
- The Remotion community

---

**Questions?** Open an issue or reach out on [Twitter/Discord]

**Want updates?** Star the repo 🌟
