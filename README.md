# renozam.pl – usługi koparko-ładowarką i ładowarką JCB, Zamość

Strona statyczna (HTML + CSS) dla JCB Express. Tel. 601 164 644.

## Publikacja na GitHub Pages

1. Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)** → Save.
2. W polu **Custom domain** powinno być `renozam.pl` (plik `CNAME` już to ustawia).
3. Gdy DNS zacznie działać, zaznacz **Enforce HTTPS**.

## DNS domeny renozam.pl (u rejestratora)

| Typ   | Nazwa | Wartość |
|-------|-------|---------|
| A     | @     | 185.199.108.153 |
| A     | @     | 185.199.109.153 |
| A     | @     | 185.199.110.153 |
| A     | @     | 185.199.111.153 |
| AAAA  | @     | 2606:50c0:8000::153 |
| AAAA  | @     | 2606:50c0:8001::153 |
| AAAA  | @     | 2606:50c0:8002::153 |
| AAAA  | @     | 2606:50c0:8003::153 |
| CNAME | www   | andrzejziommmmm.github.io. |

Usuń stare rekordy A/AAAA/CNAME dla `@` i `www`, jeśli wskazują gdzie indziej.

## Pozostałe domeny

`renozam-ladowarka.pl` i `renozam-koparka.pl` mają przekierowywać na `https://renozam.pl/`:
najlepiej przekierowaniem 301 w panelu rejestratora (np. „Przekierowanie domeny / WWW”).
Jeśli rejestrator tego nie ma, użyj gotowych mini-stron z przekierowaniem (osobne repozytoria).

## Po starcie

- Google Search Console: dodaj `renozam.pl`, wyślij `https://renozam.pl/sitemap.xml`.
- Wizytówka Google: pole „Witryna” → `https://renozam.pl/`.
