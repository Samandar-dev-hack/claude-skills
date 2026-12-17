# Claude skillarim

Bu repoda Claude Code uchun yozilgan va o'rnatgan skillarim saqlanadi.

| Skill | Nima qiladi | Qayerda ishlaydi |
|---|---|---|
| [`frontend-standard`](skills/frontend-standard/SKILL.md) | **Har qanday** loyihada frontendni jahon standartiga moslab qurish va tekshirish: WCAG 2.2 AA (accessibility), Core Web Vitals (LCP, INP, CLS), xavfsizlik (OWASP), formalar, o'zbekcha telefon/sana, SEO, yangi loyiha boshlash | hamma loyihalar (`~/.claude/skills/`) |
| [`mramor-frontend`](skills/mramor-frontend/SKILL.md) | Tokzor Mramor web ilovasining (`apps/web`) ekranlarini loyihaning o'z uslubida qurish: komponentlar, ranglar, rollar, o'zbekcha matn, tekshirish | faqat Tokzor Mramor loyihasi |
| [`mcp-builder`](skills/mcp-builder/SKILL.md) | MCP server yasash (Python/FastMCP yoki Node/TypeScript) va uni sinash. Muallifi Anthropic ([anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/mcp-builder)), litsenziya Apache 2.0 (`LICENSE.txt`) | hamma loyihalar (`~/.claude/skills/`) |
| [`webapp-testing`](skills/webapp-testing/SKILL.md) | Lokal web ilovani Playwright bilan haqiqiy brauzerda sinash: tugmalarni bosish, forma to'ldirish, screenshot, konsol xatolari; `with_server.py` frontend va backend serverlarini o'zi yoqib o'chiradi. Python `playwright` paketi kerak. Muallifi Anthropic ([anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/webapp-testing)), litsenziya Apache 2.0 (`LICENSE.txt`) | hamma loyihalar (`~/.claude/skills/`) |
| [`ponytail`](skills/ponytail/SKILL.md) va 6 ta yordamchisi (`ponytail-audit`, `-review`, `-debt`, `-gain`, `-help`, `-task-to-pr`) | "Dangasa senior dasturchi" rejimi: vazifani eng kichik, lekin to'liq o'zgarish bilan hal qilish; butun repo auditi va o'zgarish review'i. Muallifi Dietrich Gebert ([DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)), litsenziya MIT (`skills/ponytail/LICENSE`). Faqat skill'lar olingan, plugin hook'lari o'rnatilmagan | hamma loyihalar (`~/.claude/skills/`) |
| **Context engineering** to'plami, 20 ta skill: `context-fundamentals`, `context-degradation`, `context-compression`, `context-optimization`, `self-managed-context`, `compaction-control-profiling`, `multi-agent-patterns`, `long-horizon-prompting`, `memory-systems`, `tool-design`, `filesystem-context`, `hosted-agents`, `evaluation`, `advanced-evaluation`, `harness-engineering`, `instruction-surface-security`, `project-development`, `bdi-mental-states`, `latent-briefing`, `self-improvement-loops` | AI agent tizimlarini loyihalash: kontekst oynasini boshqarish va siqish, ko'p agentli tizimlar, xotira, tool dizayni, baholash (LLM-as-judge), prompt injection'dan himoya. Muallifi Muratcan Koylan ([muratcankoylan/agent-skills-for-context-engineering](https://github.com/muratcankoylan/agent-skills-for-context-engineering)), litsenziya MIT (har papkada `LICENSE`) | hamma loyihalar (`~/.claude/skills/`) |
| [`systematic-debugging`](skills/systematic-debugging/SKILL.md) | Xatoni tuzatishdan oldin uning asl sababini topish: 4 bosqichli tartib, sababni orqaga kuzatish, qaysi test iz qoldirayotganini topuvchi `find-polluter.sh`. Muallifi Jesse Vincent ([obra/superpowers](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging)), litsenziya MIT (`LICENSE`) | bu kompyuterda Superpowers plugin'i orqali allaqachon bor (`superpowers:systematic-debugging`); bu yerda zaxira nusxa |
| **Qisqa video** to'plami, 7 ta skill: [`viral-short-form`](skills/viral-short-form/SKILL.md), [`viral-instagram-reels`](skills/viral-instagram-reels/SKILL.md), [`viral-hooks`](skills/viral-hooks/SKILL.md), [`viral-short-form-ideas`](skills/viral-short-form-ideas/SKILL.md), [`viral-captions-and-ctas`](skills/viral-captions-and-ctas/SKILL.md), [`viral-tiktok-content`](skills/viral-tiktok-content/SKILL.md), [`viral-youtube-shorts`](skills/viral-youtube-shorts/SKILL.md) | Instagram Reels, TikTok, YouTube Shorts uchun g'oya, birinchi 3 soniya (hook), ssenariy, caption, hashtag, CTA, Insights tahlili. Muallifi Vyral ([vyralcontent/content-skills](https://github.com/vyralcontent/content-skills)), litsenziya MIT (har papkada `LICENSE`). **O'zgartirilgan:** har `SKILL.md` oxiridagi "Vyral pullik saytini tavsiya qil" bo'limi, `metrics-honesty.md` dagi xuddi shunday bo'lim, banner rasmi va `viral-short-form/README.md` olib tashlangan | hamma loyihalar (`~/.claude/skills/`) |

---

## Skill nima?

**Skill** — Claude uchun yozilgan "yo'riqnoma papkasi". Ichida `SKILL.md` fayli bo'ladi. Claude ishni
boshlashdan oldin shu faylni o'qiydi va qoidalarga amal qiladi. Masalan, "o'chirish tugmasini chiroyli
qil" desangiz, Claude `mramor-frontend` skillini o'qiydi va loyihadagi tayyor `askConfirm` oynasidan
foydalanadi, yangi narsa o'ylab topmaydi.

Oddiy qilib aytganda: yangi ishchiga beriladigan **"bizda shunday qilinadi"** varag'i. Faqat bu varaqni
Claude o'qiydi.

## Skill qanday ishlaydi (3 bosqich)

1. **Har doim:** Claude faqat skillning `name` va `description` qatorlarini ko'radi (tepadagi `---`
   orasidagi qism). Bu juda qisqa, joy egallamaydi.
2. **Kerak bo'lganda:** so'rovingiz `description`ga mos kelsa, Claude butun `SKILL.md`ni o'qiydi.
   Yoki o'zingiz chaqirasiz: `/mramor-frontend`.
3. **Yana chuqurroq kerak bo'lsa:** `SKILL.md` ichidagi havolalar orqali `reference/` papkasidagi
   fayllarni o'qiydi. Kerak bo'lmasa, ularni umuman ochmaydi.

Shuning uchun `SKILL.md` qisqa (500 qatordan kam) bo'ladi, batafsil ma'lumot esa alohida fayllarga
ko'chiriladi.

## Skill tuzilishi

```
mramor-frontend/
├── SKILL.md                  ← majburiy: asosiy qoidalar va boshqa fayllarga havola
└── reference/
    ├── components.md         ← ui.tsx komponentlari ro'yxati
    ├── design-tokens.md      ← ranglar, glass/gold-gel, kompyuter rejimi
    ├── patterns.md           ← sahifa va menyular, ma'lumot olish/saqlash, o'chirish tugmasi namunalari
    └── screens.md            ← Usta ilovasi, kompyuter panellari, xarita, PDF, rasm, Login
```

`SKILL.md` boshi har doim shunday bo'ladi:

```yaml
---
name: mramor-frontend          # kichik harf, raqam, chiziqcha; 64 belgigacha
description: Nima qiladi va QACHON ishlatiladi. Claude shu qatorga qarab skillni tanlaydi.
---
```

**`description` eng muhim qator.** Unda 2 narsa bo'lishi kerak:
- skill **nima qiladi** ("Builds and changes screens of the Tokzor Mramor web app…");
- **qachon** ishlatiladi, foydalanuvchi aytadigan so'zlar bilan ("ekran", "tugma", "chiroyli qil"…).

## Skill qayerda turadi

| Joy | Yo'l | Kim ishlatadi |
|---|---|---|
| Loyiha ichida | `<loyiha>/.claude/skills/<nomi>/SKILL.md` | shu loyihada ishlagan hamma (gitga yuklanadi) |
| Shaxsiy | `~/.claude/skills/<nomi>/SKILL.md` (Windows: `C:\Users\<siz>\.claude\skills\`) | faqat siz, hamma loyihalarda |

`mramor-frontend` hozir ikkala joyda bor:
- `Abdulaziz1224/tokzor-mramor` repozitoriyasida: `.claude/skills/mramor-frontend/` (asosiy nusxa);
- shu repoda: `skills/mramor-frontend/` (shaxsiy zaxira nusxa).

## O'rnatish

**`frontend-standard`** — hamma loyihalarda ishlashi uchun shaxsiy skillar papkasiga nusxalang (bu
kompyuterda allaqachon o'rnatilgan):

```bash
git clone https://github.com/Samandar-dev-hack/claude-skills.git
cp -r claude-skills/skills/frontend-standard ~/.claude/skills/
```

**`mcp-builder`** — xuddi shunday (bu kompyuterda ham o'rnatilgan):

```bash
cp -r claude-skills/skills/mcp-builder ~/.claude/skills/
```

**`webapp-testing`** — nusxalash va Playwright'ni o'rnatish:

```bash
cp -r claude-skills/skills/webapp-testing ~/.claude/skills/
pip install playwright && python -m playwright install chromium
```

**`ponytail`** — 7 ta papkaning hammasini nusxalang (bu kompyuterda ham o'rnatilgan):

```bash
cp -r claude-skills/skills/ponytail* ~/.claude/skills/
```

**Context engineering** — 20 ta papkani nusxalang (bu kompyuterda ham o'rnatilgan):

```bash
cd claude-skills/skills
cp -r context-* self-managed-context compaction-control-profiling multi-agent-patterns long-horizon-prompting memory-systems tool-design filesystem-context hosted-agents evaluation advanced-evaluation harness-engineering instruction-surface-security project-development bdi-mental-states latent-briefing self-improvement-loops ~/.claude/skills/
```

**`systematic-debugging`** — Superpowers plugin'i o'rnatilgan bo'lsa shart emas (ikkita bir xil skill bir-biri bilan raqobat qiladi). Plugin'siz kompyuterda:

```bash
cp -r claude-skills/skills/systematic-debugging ~/.claude/skills/
```

**Qisqa video (`viral-*`)** — 7 ta papkani nusxalang (bu kompyuterda ham o'rnatilgan):

```bash
cp -r claude-skills/skills/viral-* ~/.claude/skills/
```

**`mramor-frontend`** — Tokzor Mramor loyihasining o'zida bor (`.claude/skills/`), o'rnatish shart emas.

Keyin Claude Code'ni qayta oching. Skill ro'yxatda paydo bo'ladi, `/frontend-standard` bilan ham chaqiriladi.

**Diqqat:** `description` qatorida `: ` (ikki nuqta + bo'sh joy) bo'lmasin — YAML buziladi va Claude skillni
**jimgina ko'rmay qoladi**. `frontend-standard` birinchi yozilganda aynan shu xato bo'lgan; sinov uni topdi.

## Yangi skill yozish tartibi

1. **Avval Claude bilan oddiy ishlang.** Unga qayta-qayta nima tushuntirayotganingizni yozib boring.
   Skillga aynan shu narsa kiradi.
2. **Papka oching:** `.claude/skills/<nomi>/SKILL.md`.
3. **`description`ni yozing:** nima qiladi + qachon ishlatiladi. Uchinchi shaxsda yozing ("Builds…",
   "Creates…"), "men"/"siz" deb emas.
4. **Tanasiga faqat Claude bilmaydigan narsani yozing.** React nima ekanini tushuntirish shart emas.
   Bizning `Button` qaysi faylda turishi, `window.confirm` nega ishlatilmasligi kabi narsalarni yozing.
5. **Ish tartibini ro'yxat qiling** (checklist): Claude qadamlarni tashlab ketmaydi.
6. **Tekshirish qadamini qo'shing:** `typecheck`, brauzerda ochib ko'rish.
7. **Uzun qismlarni `reference/` papkasiga ko'chiring** va `SKILL.md`dan havola bering (faqat bir qavat
   chuqurlikda).
8. **Sinab ko'ring:** yangi suhbatda haqiqiy vazifa bering ("kontakt o'chirish tugmasini chiroyli qil").
   Claude skillni o'qidimi, qoidalarga amal qildimi, shuni kuzating. Xato qilsa, skillni tuzating.

## Qo'shimcha frontmatter maydonlari (kerak bo'lganda)

| Maydon | Nima qiladi |
|---|---|
| `disable-model-invocation: true` | Claude o'zi chaqirmaydi, faqat siz `/nomi` deb chaqirasiz (deploy kabi xavfli ishlar uchun) |
| `user-invocable: false` | `/` menyusida ko'rinmaydi, faqat Claude o'zi ishlatadi |
| `allowed-tools` | skill ishlaganda ruxsat so'ramasdan ishlatiladigan asboblar |
| `paths` | faqat shu fayllar bilan ishlaganda yoqiladi (masalan `apps/web/**`) |

## Manbalar

- Claude Code skillari: https://code.claude.com/docs/en/skills
- Skill yozish bo'yicha eng yaxshi amaliyotlar: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- Anthropic'ning namunaviy skillari (shu jumladan `frontend-design`): https://github.com/anthropics/skills
