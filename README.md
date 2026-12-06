# PC Flip Manager

Lagerhantering och ekonomi för köp, bygge och försäljning av begagnade datorer och datordelar.
Hela appen är en enda fil, `index.html`. Data sparas i Supabase (eller lokalt i webbläsaren om Supabase inte är konfigurerat).

## Lägga upp på GitHub

1. Skapa ett nytt repo på github.com (t.ex. `pc-flip-manager`).
2. Klicka **Add file → Upload files**, dra in `index.html` och `README.md`, och klicka **Commit changes**.
3. Vill du nå sidan på webben: gå till **Settings → Pages**, välj **Deploy from a branch**, branch `main` och mapp `/ (root)`, och spara. Efter en minut finns sidan på `https://<ditt-användarnamn>.github.io/<repo-namn>/`.

GitHub Pages är publikt även om repot är privat (på gratiskontot krävs publikt repo för Pages). Datan ligger dock i Supabase bakom inloggning, inte i filen.

## Supabase

- `SUPABASE_URL` och `SUPABASE_ANON_KEY` står överst i skriptet i `index.html`. Den publika (publishable/anon) nyckeln är tänkt att synas, men lägg **aldrig** in `service_role`-nyckeln.
- Kontrollera i Supabase att **Row Level Security** är påslaget för tabellen `app_state`, så att bara inloggade användare i rätt workspace kan läsa och skriva.
- Användare loggar in med användarnamn; internt blir det `användarnamn@pcflip.local` i Supabase Auth.

## Backup

Under **Inställningar → Data** kan du exportera all data som JSON och importera den igen.
