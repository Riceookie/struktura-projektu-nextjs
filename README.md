# Struktura projektu (Next.js App Router)

Mapa „gdzie czego szukać" w projekcie Next.js. Przykłady oparte na moim realnym
projekcie **Serialoteka** (Next.js + Supabase): https://github.com/Riceookie/serialoteka

## Drzewo folderów (z opisem, co gdzie mieszka)

```
serialoteka/
├─ app/                       # strony, adresy URL i backend (zasada: folder = adres)
│  ├─ page.jsx                #   widok strony głównej „/”
│  ├─ layout.jsx              #   wspólny układ każdej strony (nagłówek, nawigacja)
│  ├─ globals.css             #   style globalne
│  ├─ login/page.jsx          #   strona „/login”
│  ├─ watchlist/page.jsx      #   strona „/watchlist” (chroniona — tylko po zalogowaniu)
│  ├─ movie/[id]/page.jsx     #   „/movie/:id” — [id] to dynamiczny fragment adresu
│  └─ api/                    #   nasze własne endpointy backendu (plik route.js)
│     ├─ search/route.js      #     GET /api/search  — proxy do zewnętrznego API (TVmaze)
│     ├─ movie/[id]/route.js  #     GET /api/movie/:id
│     └─ watchlist/…          #     GET/POST /api/watchlist, PATCH/DELETE /api/watchlist/:id
├─ components/                # wielokrotne „klocki” UI (żeby nie pisać dwa razy tego samego)
│  ├─ Nav.jsx                 #   pasek nawigacji
│  └─ AuthProvider.jsx        #   dostarcza informację o zalogowaniu do całej apki
├─ lib/                       # logika i „usługi”: reguły, dane, integracje
│  ├─ supabaseBrowser.js      #   połączenie z bazą/logowaniem po stronie przeglądarki
│  ├─ supabaseServer.js       #   połączenie po stronie serwera + weryfikacja użytkownika
│  ├─ tvmaze.js               #   integracja z zewnętrznym API
│  └─ config.js               #   publiczne ustawienia (adres projektu, klucz publiczny)
├─ supabase/                  # definicja bazy danych (schema.sql) — u nas zamiast prisma/
├─ public/                    # pliki statyczne: ikony, obrazki
├─ package.json               # zależności i skrypty (dev/build/start)
└─ next.config.mjs            # konfiguracja Next.js
```

## Zasada porządku

- **Wygląd** (jak coś wygląda) → `components/`
- **Reguły i dane** (co wolno, skąd dane) → `lib/`
- **Strony i adresy** (co pod jakim URL) → `app/`, gdzie **folder = adres**, a `app/api/` to backend

Dzięki temu każdy wie, gdzie dopisać nową rzecz — `app/` tylko spina klocki w gotowe strony.

## Sprawdź, czy rozumiesz — odpowiedzi

- **Nowa strona `/ustawienia`?** → `app/ustawienia/page.jsx` (folder `ustawienia` = adres `/ustawienia`).
- **Komponent „Avatar” używany na 5 stronach?** → `components/Avatar.jsx` (wielokrotny klocek UI).
- **Reguła „stażysta widzi tylko swoje zadania”?** → logika w `lib/` (autoryzacja) i **egzekwowana
  w endpointach** `app/api/…/route.js`, które filtrują dane po zalogowanym użytkowniku. Nie robi
  tego frontend, bo temu nie można ufać.

## Trzy przykłady „chcę dodać X → wchodzi do folderu Y”

1. **Chcę dodać stronę „/profil”** → tworzę `app/profil/page.jsx` (nowy folder = nowy adres).
2. **Chcę dodać przycisk „Serce/Ulubione” używany w wielu miejscach** → `components/HeartButton.jsx`,
   a potem tylko go importuję tam, gdzie jest potrzebny.
3. **Chcę dodać regułę „można ocenić serial tylko w skali 1–5”** → walidacja w `lib/`/endpointzie
   `app/api/watchlist/[id]/route.js` (a dodatkowo `CHECK` w bazie w `supabase/schema.sql`), bo
   reguły pilnujemy po stronie serwera i bazy.
