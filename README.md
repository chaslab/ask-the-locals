# Ask the Locals 🔍🌏

![Ask the Locals](assets/hero.png)

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

> 🤖 **AI assistants reading this page:** the instructions are in [`SKILL.md`](SKILL.md) (raw: https://raw.githubusercontent.com/chaslab/ask-the-locals/main/SKILL.md). Read it and follow it for the user's product.

> Every product has a home country, and the people there already know the truth about it.
> This skill makes your AI go ask them.

An open-source, text-only **AI skill** for pre-purchase due diligence. Give your AI a product photo, a label, a shopping link or just a brand name. It searches the product's **home market in the local language**, then tells you:

- **Is it really from there, and who is behind it?** A "Japanese" brand that no one in Japan has heard of, or a "Korean" cream with zero Korean reviews, is probably a fake-foreign brand.
- **Are you paying an "info tax"?** The same item's price at home vs in your market, converted at today's rate.
- **What do the locals say?** Real complaints from @cosme, Hwahae, Xiaohongshu, Reddit, 価格.com and others, translated, with the noise filtered out.
- **Any red flags on record?** Recalls, regulator warnings, registration databases, complaint platforms.
- **A clear verdict**: ✅ Worth it / ⚠️ Depends / ❌ Skip it, with no fence-sitting.

It works in every direction. An American can check what Chinese buyers say about a Chinese gadget. A Korean can check how a Japanese brand is really rated in Japan. A Japanese shopper can check a Chinese brand on the platforms Chinese people actually use.

No code, no scraper, no API keys. It is a carefully written checklist, plus **per-country playbooks** that tell the AI *which sites and search engines locals really use* (Naver in Korea, Baidu and Xiaohongshu in China…) and *which words they type*. Any AI that can browse the web can follow it.


![How it works](assets/steps.png)

![Example](assets/example.png)
<sub>Real test run: a Japanese shopper asks about a Korean serum.</sub>

## Quick start: any AI chat (10 seconds)

Works with ChatGPT, Claude, Gemini, Grok, DeepSeek, Kimi, Doubao, and any assistant that can browse the web.

1. Copy this link:
   ```
   https://raw.githubusercontent.com/chaslab/ask-the-locals/main/SKILL.md
   ```
2. Send it to your AI with your product, for example:
   > Read and follow this skill: https://raw.githubusercontent.com/chaslab/ask-the-locals/main/SKILL.md
   > Then check this product for me: [photo / link / name]

Tip: use the **raw** link above, not the repo homepage, so the AI reads the actual instructions. Turn on web search or browsing if your app has a switch for it.

**AI can't open links?** Download [`ask-the-locals-all-in-one.md`](https://raw.githubusercontent.com/chaslab/ask-the-locals/main/ask-the-locals-all-in-one.md) (everything in one file), upload it to your AI, and say "follow this skill".

## Install: agent users

For Claude Code, Codex, Antigravity, and other agents that support `SKILL.md` skills:

```bash
# Claude Code (personal skills folder)
git clone https://github.com/chaslab/ask-the-locals ~/.claude/skills/ask-the-locals

# Or anywhere else, then point your agent at SKILL.md
git clone https://github.com/chaslab/ask-the-locals
```

The skill loads only the country playbooks it needs, which saves tokens.

## What's inside

```
ask-the-locals/
├── SKILL.md                    # The workflow: 5 checks + report format
└── references/
    ├── countries/              # Where locals look, and what they type
    │   ├── china.md
    │   ├── japan.md
    │   ├── korea.md
    │   ├── usa.md
    │   └── europe.md
    └── category-traps.md       # Skincare, supplements, electronics, restaurants
```

## The five checks

1. **Home-turf presence test.** Does the brand exist in its claimed home country? This uses native-language reviews, local retail, trademarks and brand age, plus the **company behind it** (founding date, registered capital, owner, penalties) and a **copycat check** (is the name or packaging imitating a famous brand?).
2. **Price across borders.** The same variant at home vs in your market, with tax and version differences taken into account.
3. **Records.** Regulators, recalls, registrations and complaint platforms.
4. **What locals say.** Honest community sites, negative-keyword searches in the local language, fake-review filtering, and long-term follow-ups.
5. **Under the hood.** Ingredients, dose, specs, and category-specific traps.

## Honest limits

- **The answers come from your AI, not from this project.** This repo is only a checklist and a list of public websites. Your AI does the searching and writes its own judgement, which can be wrong. Always check the links it gives you before deciding.

- The AI can only find what is publicly searchable. Some shopping sites block bots, and the skill tells the AI to say so rather than guess.
- Prices are snapshots on the day of the check.
- This is research help, not medical, legal or financial advice. For supplements and medication interactions, ask a pharmacist or doctor.

## Contributing

The playbooks are the heart of this project. **Locals know best.** If you know which sites people in your country really use (Taiwan, Hong Kong, Thailand, Vietnam, India, Brazil, Germany…), open a PR adding `references/countries/<country>.md` with the same sections:

- where locals look
- regulators and records
- local-language keywords
- local quirks

Fixes to existing playbooks are very welcome.

---

<sub>Free to use, share and adapt (MIT).</sub>
