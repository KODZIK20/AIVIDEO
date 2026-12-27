# CLIPAI — prawdziwe generowanie AI video

## Co działa
- Frontend bez konta użytkownika.
- Prawdziwe wysyłanie zadań do Kling 4.0 Flash przez fal.ai.
- Kolejka zadań i automatyczne sprawdzanie statusu.
- Odtwarzanie i pobieranie wygenerowanego MP4.
- Pionowy format 9:16, 720p.

## Ograniczenia modelu
Ten endpoint generuje pojedynczy klip 3–20 sekund. Dlatego interfejs oferuje 5, 10, 15 i 20 sekund. Link do inspiracji jest odbierany, ale ten endpoint text-to-video nie analizuje filmu pod podanym adresem. Funkcja analizy referencji wymaga modelu video-to-video/reference i osobnej implementacji.

## Uruchomienie / publikacja
GitHub Pages nie uruchomi API. Użyj Vercel, który obsłuży frontend i funkcje `/api`.

1. Wgraj zawartość tego folderu do repozytorium GitHub.
2. Zaloguj się do Vercel i zaimportuj repozytorium.
3. W Vercel → Project Settings → Environment Variables dodaj `FAL_KEY` z panelu fal.ai.
4. Wdróż projekt. Strona i `/api/*` będą działać pod jednym adresem.

Lokalnie:
- `npm install -g vercel`
- `vercel dev`

## Koszty i „brak limitu”
Nie ma limitu liczby generacji ustawionego w kodzie strony, ale nie jest to darmowe ani nieskończone. Kling 4.0 Flash kosztuje obecnie $0.094 za sekundę filmu 720p według cennika fal.ai. Przykładowo 15 s to około $1.41, a 20 s około $1.88 za generację (przed ewentualnymi podatkami/opłatami). Każdy może wysłać wiele zleceń, ale rachunek płaci właściciel klucza API. W produkcji konieczne są zabezpieczenia przed botami i nadużyciami, inaczej ktoś może wyczyścić saldo.

## Bezpieczeństwo
- `FAL_KEY` jest używany wyłącznie w funkcjach serwerowych i nigdy nie trafia do HTML.
- Funkcja statusu akceptuje tylko adresy HTTPS hosta `queue.fal.run`.
- Przed publicznym uruchomieniem dodaj rate limiting / CAPTCHA / limit kosztów na koncie dostawcy.
