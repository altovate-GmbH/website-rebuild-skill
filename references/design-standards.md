# Design- & Qualitätsstandards für den Build

## Typografie

- Zwei Schriften max.: eine Display-Schrift (Headlines) + eine Text-Schrift
- Bewährte Paarungen: Playfair Display + Inter (premium/klassisch),
  Space Grotesk + Inter (modern/tech), Fraunces + DM Sans (warm/editorial)
- Fonts LOKAL hosten (kein Google-Fonts-CDN → DSGVO + Performance)
- Fließtext: 16–18px, line-height 1.6–1.7, max. 65–75 Zeichen Zeilenlänge
- Headline-Hierarchie klar abgestuft; H1 deutlich dominant

## Farben

- CI des Kunden übernehmen; falls keine existiert: 1 Grundton + 1 Akzent + Neutrale
- Akzentfarbe NUR für CTAs und wichtige Highlights (Verknappung = Wirkung)
- Kontraste: Text auf Hintergrund min. WCAG AA (4,5:1 Fließtext, 3:1 große Headlines)
- Dunkle Sektionen als Rhythmus-Wechsel einsetzen (nicht die ganze Seite dunkel)

## Icons & Bildsprache

- **Lucide** (lucide.dev) oder Tabler — durchgängig outline, eine Strichstärke
- **Verboten:** Emojis als UI-Elemente (🔥✅🚀 in Headlines/Listen/Buttons)
- Icons dezent: 20–24px inline, max. 32–40px in Feature-Karten, in gedeckter Farbe
- Bilder: echte Firmenfotos > KI-Ambient > Stock. Stockfotos mit „Business-
  Handshake"-Ästhetik komplett vermeiden
- Alle Bilder: WebP, explizite width/height (kein Layout-Shift), lazy loading
  außer Hero

## Animationen

- Scroll-Reveal: Elemente faden/sliden dezent ein (einmalig, 300–600ms,
  ease-out, max. 20–30px Versatz) — Intersection Observer oder Framer Motion
- Stagger bei Karten-Grids (50–100ms Versatz pro Karte)
- Hover: subtile Transformationen (scale 1.02, Schatten-Vertiefung, Farb-Shift)
- Zähler-Animationen bei Zahlen/Stats beim Einscrollen
- **Verboten:** Endlos-Loops die Aufmerksamkeit fressen, Parallax-Exzesse,
  Animationen > 800ms, autoplay-Videos mit Ton
- IMMER: `@media (prefers-reduced-motion: reduce)` → Animationen aus

## Layout & Mobile

- Mobile-first ab 360px; Breakpoints ~640/768/1024/1280
- Touch-Targets ≥ 44×44px; Abstand zwischen klickbaren Elementen ≥ 8px
- Sticky Header mobil schlank (≤ 64px), CTA im Header
- Telefonnummer als tel:-Link, E-Mail als mailto:, Adresse verlinkt auf Maps
- Formulare: so wenig Felder wie möglich (Name, Kontakt, Nachricht reicht meist),
  Labels sichtbar (keine reinen Placeholder), Fehler inline
- Sektionen: großzügiges Padding (py-16 bis py-24 Desktop), klare visuelle
  Trennung, max. Content-Breite ~1200px

## Copy-Regeln

- Hero: Painpoint oder Ergebnis, nicht Firmenname als Headline
  („Ihre Heizung streikt? Heute noch da." statt „Willkommen bei Müller GmbH")
- Nutzen vor Feature, konkret vor abstrakt, aktiv vor passiv
- Zahlen wo möglich (Jahre, Projekte, Kunden, Reaktionszeit)
- Keine Floskeln: „maßgeschneiderte Lösungen", „Ihr kompetenter Partner",
  „Qualität und Service" sind verbotene Nullaussagen
- CTAs beschreiben was passiert: „Kostenlos beraten lassen" > „Absenden"
- Du/Sie konsistent — nach Zielgruppe entscheiden und durchziehen

## SEO-Technik-Checkliste (pro Seite)

- [ ] Title ≤ 60 Zeichen, Haupt-Keyword vorne, Marke hinten
- [ ] Meta-Description ≤ 155 Zeichen mit Handlungsanreiz
- [ ] Genau eine H1, Keyword enthalten
- [ ] H2/H3 logisch, Long-Tail-Varianten in H2s
- [ ] URL-Slug kurz, Keyword, keine Umlaute/Sonderzeichen
- [ ] Alt-Texte beschreibend (nicht „bild1.jpg")
- [ ] Interne Verlinkung: jede Seite von min. 2 anderen erreichbar
- [ ] JSON-LD: LocalBusiness (Startseite), Service (Leistungsseiten),
      FAQPage (bei FAQ), BreadcrumbList
- [ ] OG-Tags + og:image (1200×630)
- [ ] Canonical gesetzt

## QA-Checkliste vor Übergabe

- [ ] Alle Seiten auf 360px, 768px, 1440px geprüft (Screenshots)
- [ ] Lighthouse: Performance ≥ 90, SEO ≥ 95, Accessibility ≥ 90
- [ ] Alle Links funktionieren (keine 404, keine Platzhalter-#)
- [ ] Formular getestet (Absenden + Validierung + Erfolgsmeldung)
- [ ] tel:/mailto:-Links funktionieren
- [ ] Impressum + Datenschutz von jeder Seite in ≤ 2 Klicks
- [ ] Favicon + og:image vorhanden
- [ ] 301-Redirects der alten URLs aktiv
- [ ] sitemap.xml + robots.txt vorhanden
- [ ] Keine Konsolen-Fehler
- [ ] prefers-reduced-motion getestet
- [ ] Tastatur-Navigation: alle interaktiven Elemente erreichbar, Fokus sichtbar
