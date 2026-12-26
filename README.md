# FilmOFFnia

Domowa biblioteka filmowa (DVD i Blu-ray, bez 4K).

**Stała strona:** https://klukos23.github.io/filmoffnia/

To publiczne repozytorium trzyma tylko zbudowaną stronę (`index.html`), żeby GitHub Pages serwowało ten sam adres przy każdej aktualizacji.

Aktualizacja z boksa:

```bash
/home/box/dvd-katalog/deploy-pages.sh
```

Skrypt wgrywa bieżący build (`/workspace/filmoffnia-app/filmoffnia.html`, wynik `zrodla/build.sh`) jako `index.html` na gałąź `main` i publikuje go z katalogu głównego.
