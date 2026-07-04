---
name: website-rebuild
description: Kompletter Website-Rebuild-Workflow für Unternehmen — von der Tiefenanalyse bis zur conversion- und SEO-optimierten Seite. Phase 1: Business-Recherche (Leistungen, Markt, Wettbewerber, Positionierungslücken lokal/national), Zielkundenprofile nach DISC mit Painpoints, alle Fakten (Impressum, Adresse, Leistungen). Phase 2: Strategie (Positionierung, Messaging-Hierarchie, Seitenstruktur). Phase 3: Build mit Design-Standards (Premium-UI, Animationen, Lucide Icons, keine Emojis, mobile-first, rechtssicher). Use when rebuilding or creating a company website, when asked "website-rebuild: [URL/Firma]", "baue die Website neu", "erstelle eine Website für [Unternehmen]", or for conversion/SEO-focused site relaunches.
---

# Website-Rebuild (Analyse → Strategie → Build)

Baut Websites, die auf echtem Wissen basieren statt auf Annahmen. Der häufigste
Fehler bei KI-generierten Websites: sofort losbauen. Dieser Skill erzwingt die
Reihenfolge **Recherche → Strategie → Build** — erst wenn das Fundament steht,
wird Code geschrieben.

Eingabe: bestehende URL, Firmenname oder Beschreibung des Unternehmens.

---

## Phase 1 — Tiefenanalyse (nichts bauen!)

Alle Erkenntnisse in `analyse.md` im Projektordner sammeln. Parallel
recherchieren wo möglich (WebSearch + WebFetch gleichzeitig).

### 1.1 Unternehmen verstehen

- Bestehende Website vollständig lesen (alle Unterseiten via WebFetch)
- Google: Firmenname + Ort → Google Business Profile, Bewertungen (Sterne UND
  Bewertungstexte — dort stehen die echten Kaufgründe und Painpoints!)
- Social-Media-Präsenzen, Branchenverzeichnisse, Presseerwähnungen
- Extrahieren: Leistungen (vollständige Liste), USPs laut Selbstdarstellung,
  Team/Größe, Historie, Zertifikate/Mitgliedschaften

### 1.2 Harte Fakten sichern (für Impressum & Footer)

Systematisch suchen und in einer Faktentabelle festhalten:
- Vollständiger Firmenname + Rechtsform, Geschäftsführer/Inhaber
- Anschrift, Telefon, E-Mail
- Handelsregister-Nr. + Registergericht, USt-IdNr. (Impressum der Altseite,
  Handelsregister-Portale, northdata.de)
- Öffnungszeiten, Standorte, Einzugsgebiet
- Was nicht auffindbar ist: als offene Frage an den Nutzer markieren — NIEMALS
  Registerdaten oder USt-IdNr. erfinden

### 1.3 Markt & Wettbewerb

- Marktgröße und Trend der Branche (grob reicht: wächst/stagniert/schrumpft, warum)
- 3–5 direkte Wettbewerber identifizieren (lokal) + 2–3 überregionale Benchmarks
- Pro Wettbewerber: Website ansehen und bewerten — Positionierung, Preis-
  transparenz, Stärken, Schwächen, Design-Niveau, was machen sie besser/schlechter?
- **Positionierungslücke ableiten:** Welche Position ist lokal unbesetzt?
  (z.B. „der Premium-Anbieter", „der Schnellste", „der Spezialist für X",
  „der Einzige mit Festpreis"). National: Gibt es ein Vorbild, dessen
  Positionierung lokal noch niemand spielt?

### 1.4 Zielkundenprofile (DISC)

2–3 Kernzielgruppen definieren. Pro Zielgruppe:
- Wer (Rolle, Situation, Budget)
- **DISC-Typ** und was das für die Seite bedeutet (siehe
  `references/disc-conversion.md`):
  - **D (dominant):** will Ergebnis + Schnelligkeit → kurze Copy, Zahlen, CTA oben
  - **I (initiativ):** will Begeisterung + soziale Bestätigung → Bilder, Stories, Testimonials
  - **S (stetig):** will Sicherheit + Vertrauen → Garantien, Prozess-Transparenz, persönliche Vorstellung
  - **G/C (gewissenhaft):** will Details + Beweise → FAQs, Zertifikate, ausführliche Leistungsbeschreibungen
- **Painpoints:** aus Bewertungen (eigene + Wettbewerber!), Foren, Google-
  „Leute fragen auch". Die Negativ-Bewertungen der Wettbewerber sind Gold —
  dort steht, was die Zielgruppe hasst.
- Kaufauslöser und Einwände

### 1.5 SEO-Ist-Zustand

- Für welche Keywords rankt die alte Seite vermutlich? (Title/H1s der Altseite prüfen)
- Keyword-Set ableiten: Haupt-Keyword pro Seite, lokale Kombinationen
  („[Leistung] [Stadt]"), Long-Tail aus „Leute fragen auch"
- Bestehende URLs notieren → Redirect-Map, damit kein Ranking verloren geht

**Gate:** Analyse als kompakte Zusammenfassung präsentieren (Positionierung,
Zielgruppen, Top-Painpoints, Keyword-Set, offene Fakten-Fragen). Erst nach
Bestätigung → Phase 2. Bei fehlenden kritischen Fakten: jetzt nachfragen.

---

## Phase 2 — Strategie (immer noch nichts bauen!)

### 2.1 Positionierung & Messaging

- Ein Positionierungssatz: „Für [Zielgruppe] ist [Firma] der [Kategorie], der
  [Differenzierung], weil [Beweis]."
- Messaging-Hierarchie: Hero-Botschaft → 3 Kernargumente → Beweise
- Tonalität passend zum dominanten DISC-Typ der Hauptzielgruppe

### 2.2 Seitenstruktur & Conversion-Pfad

- Sitemap: Welche Seiten? (Leistungsseiten einzeln für SEO! Eine Seite pro
  Haupt-Keyword)
- Pro Seite: Ziel, Haupt-Keyword, primärer CTA
- Conversion-Pfad: Wo landet der Besucher, was soll er als Nächstes tun,
  wie wenige Klicks bis zur Kontaktaufnahme?
- Sektionsplan der Startseite nach bewährtem Muster:
  Hero (Painpoint + Lösung + CTA) → Social Proof → Leistungen → Prozess
  („So läuft's ab" — wichtig für S-Typen) → Über uns (echt, keine Floskeln) →
  Testimonials → FAQ (C-Typen + SEO) → Kontakt/CTA

**Gate:** Strategie kurz bestätigen lassen → Phase 3.

---

## Phase 3 — Build

### 3.1 Design-Standards (nicht verhandelbar)

Vollständige Checkliste in `references/design-standards.md`. Kernregeln:

- **Premium statt Template-Look:** eigenständige Typografie (eine Display- +
  eine Text-Schrift, z.B. via Google Fonts), großzügiger Whitespace, klare
  Farbwelt aus der CI (max. 1 Akzentfarbe)
- **Icons:** Lucide (oder Tabler) — konsistent outline, eine Strichstärke.
  **NIEMALS Emojis als Icons** (keine Apple-Emojis in Headlines, Listen, Buttons)
- **Animationen:** dezent und performant — Scroll-Reveals (Intersection
  Observer/Framer Motion), Hover-Mikrointeraktionen, sanfte Übergänge.
  Keine Dauer-Loops, nichts was ablenkt. `prefers-reduced-motion` respektieren
- **Mobile-first:** ab 360px designen, Touch-Targets ≥ 44px, Menü/CTAs mit dem
  Daumen erreichbar, Telefonnummer klickbar (tel:-Link)
- **Echte Inhalte:** Copy aus der Analyse (Painpoints der Zielgruppe wörtlich
  aufgreifen), keine Lorem-Platzhalter, keine generischen Stock-Floskeln
- Wenn lokal verfügbar: Design-Skills nutzen (z.B. ui-ux-pro-max, frontend-design)

### 3.2 SEO-Standards

- Ein Haupt-Keyword pro Seite: in Title (≤ 60 Zeichen), Meta-Description
  (≤ 155, mit Klickanreiz), H1 (nur eine!), URL-Slug, erstem Absatz
- Semantische Struktur: H2/H3-Hierarchie sauber, Alt-Texte beschreibend
- Schema.org: LocalBusiness (mit Adresse, Öffnungszeiten, Geo), Service,
  FAQPage, BreadcrumbList — als JSON-LD
- Ladezeit: Bilder als WebP mit width/height, Fonts mit display=swap,
  keine Render-Blocker
- Redirect-Map aus 1.5 umsetzen (301 von alten URLs)
- robots.txt + sitemap.xml

### 3.3 Rechtssicherheit (Deutschland)

- Impressum aus der Faktentabelle (1.2) — vollständig nach § 5 DDG,
  von jeder Seite in max. 2 Klicks erreichbar
- Datenschutzerklärung passend zu den tatsächlich eingesetzten Diensten
  (Fonts lokal hosten spart Consent-Ärger!)
- Cookie-Consent NUR wenn wirklich einwilligungspflichtige Dienste laufen —
  besser: ohne Tracking-Cookies bauen, Banner ganz vermeiden
- Barrierefreiheit (BFSG seit 06/2025 für viele B2C-Angebote): Kontraste
  AA, Tastatur-Navigation, Fokus-Zustände, aria-Labels
- Wenn lokal verfügbar: website-recht-check Skill als Abschlussprüfung laufen lassen

### 3.4 Qualitätskontrolle vor Übergabe

Checkliste komplett durchgehen (`references/design-standards.md`, Abschnitt QA):
- Alle Seiten mobil + Desktop geprüft (Screenshots)
- Lighthouse-Werte: Performance/SEO/Accessibility ≥ 90 anstreben
- Alle Links, Formulare, CTAs funktionieren
- Impressum/Datenschutz verlinkt und vollständig
- Meta-Tags + Schema auf jeder Seite validiert

### Output

1. Fertige Website (Framework nach Nutzer-Setup: React/Vite, Next, Astro,
   Lovable-Prompt-Serie — vorher fragen falls unklar)
2. `analyse.md` — die komplette Recherche (bleibt als Asset beim Kunden)
3. Übergabedokument: was wurde gebaut, Keyword-Zuordnung, Redirect-Map,
   offene Punkte (fehlende Fotos, Texte zur Freigabe, Anwaltscheck Impressum)

---

## Grenzen

- Registerdaten/USt-IdNr. nie erfinden — im Zweifel Platzhalter + offene Frage
- Rechtstexte sind Entwürfe, kein Anwaltsersatz
- Bei Bildern: echte Firmenfotos anfordern; KI-Bilder nur als Ambient/Platzhalter
  und als solche gekennzeichnet
