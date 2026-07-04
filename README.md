# Website-Rebuild — Claude Skill

Kompletter Website-Rebuild-Workflow: **Analyse → Strategie → Build**. Verhindert den häufigsten Fehler bei KI-Websites — sofort losbauen ohne zu wissen, für wen und gegen wen.

## Der Workflow

**Phase 1 — Tiefenanalyse** (nichts wird gebaut)
- Unternehmen: Leistungen, USPs, Bewertungen, alle harten Fakten (Impressum-Daten via Handelsregister-Recherche)
- Markt & Wettbewerb: 3–5 lokale Wettbewerber bewertet, Positionierungslücke lokal/national identifiziert
- Zielkunden: 2–3 Profile nach DISC-Modell mit Painpoints aus echten Quellen (die 1–3-Sterne-Bewertungen der Wettbewerber sind Gold)
- SEO-Ist-Zustand + Redirect-Map

**Phase 2 — Strategie**
- Positionierungssatz, Messaging-Hierarchie, Tonalität nach DISC-Typ
- Sitemap mit Keyword-Zuordnung (eine Leistungsseite pro Haupt-Keyword)
- Conversion-Pfad + Sektionsplan

**Phase 3 — Build**
- Premium-Design-Standards: Typografie-Paarungen, Lucide Icons (keine Emojis!), dezente Scroll-Animationen, mobile-first
- SEO-Technik: Schema.org JSON-LD, Meta-Struktur, Performance
- Rechtssicherheit DE: Impressum, Datenschutz, BFSG-Barrierefreiheit
- QA-Checkliste mit Lighthouse-Zielen vor Übergabe

## Enthaltene Referenzen

- `references/disc-conversion.md` — DISC-Typen für Web-Conversion, Branchen-Gewichtung, Painpoint-Quellen
- `references/design-standards.md` — vollständige Design-, Copy-, SEO- und QA-Checklisten

## Installation

```bash
git clone https://github.com/altovate-GmbH/website-rebuild-skill.git
cp -r website-rebuild-skill ~/.claude/skills/website-rebuild
```

Dann in Claude Code:

```
website-rebuild: https://alte-website.de
```

oder

```
Erstelle eine Website für [Firma, Ort, Branche]
```

## Framework-agnostisch

Funktioniert mit React/Vite, Next.js, Astro oder als Prompt-Serie für Lovable & Co. — der Skill fragt nach deinem Setup.

## License

MIT — Built by [Alexander Buchmann](https://altovate.de) / Altovate GmbH
