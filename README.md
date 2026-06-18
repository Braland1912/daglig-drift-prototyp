# Daglig Drift – Prototyp

En klickbar prototyp för daglig drift/förvaltning (felanmälningar, besiktningar, ärenden och ronder).

## Visa prototypen

- **Live:** _(läggs till när GitHub Pages är aktiverat)_
- **Lokalt:** öppna `index.html` i en webbläsare (kräver internet – React, Tailwind och ikoner laddas från CDN).

## Funktioner

- Tre flikar: **Idag**, **Inkorg**, **Meddelanden**
- Språkväxling **SV / EN**
- Översikt med kategorier och brådskande-räknare
- Acceptera jobb, flytta till Idag/Denna vecka, ändra ordning, markera klar
- Detalj-vy som bottensheet

## Teknik

Fristående HTML – ingen byggprocess. React 18, Tailwind (Play CDN) och lucide-react via ESM/CDN. Prototyp-data nollställs vid omladdning.
