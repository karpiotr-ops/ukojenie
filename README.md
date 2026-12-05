# Ukojenie

Aplikacja wspierająca pracę z bólem przewlekłym: dziennik bólu, lekcje, ćwiczenia (oddech 4–2–6, relaksacja Jacobsona, śledzenie somatyczne, SOS) z dźwiękami natury i oddechu.

To zwykła strona statyczna – nie wymaga budowania ani serwera.

## Zawartość

- `index.html` – cała aplikacja
- `sounds/` – nagrania (woda i ptaki, wdechy, wydechy)

## Publikacja

**Netlify (najprościej):** wejdź na app.netlify.com/drop i przeciągnij cały folder. Albo: Add new site → Import from GitHub → wybierz repozytorium, pola „Build command” i „Publish directory” zostaw puste.

**GitHub Pages:** wrzuć pliki do repozytorium, potem Settings → Pages → Source: „Deploy from a branch”, gałąź `main`, folder `/ (root)`.

## Uwagi

- Dane (wpisy, postępy) zapisują się tylko w przeglądarce danej osoby – nikt inny ich nie widzi i nie przenoszą się między urządzeniami.
- Prowadzenie głosem używa głosu wbudowanego w przeglądarkę/system. Jakość zależy od urządzenia (najlepiej brzmi w Chrome, Edge i Safari z polskim głosem).
- Dźwięki: „Running water and bird calls” (alex_jauk) i „Breathing” (cryptologymedia) z Pixabay.
