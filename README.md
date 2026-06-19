# Hvaler Kiosk

En enkel Astro-app: prisliste og kalkulator for kiosken. Trykk på varene for å
legge dem til, juster antall i bestillingen, og skriv inn vekt i gram for
smågodt (20 kr/hg). Totalen vises nederst.

## Kom i gang

```bash
npm install
npm run dev      # utviklingsserver på http://localhost:4321
```

## Bygg for produksjon

```bash
npm run build    # statiske filer havner i dist/
npm run preview  # forhåndsvis bygget lokalt
```

## Oppdatere prisene

Alle varer og priser ligger samlet øverst i `src/pages/index.astro`
(`products`-listen). Endre der, så følger resten av appen etter:

```ts
{ id: "pringles", name: "Pringles", type: "unit", price: 35 },
```

- `type: "unit"` – pris per stk
- `type: "weight"` – pris per hg (skriver inn gram i bestillingen)
