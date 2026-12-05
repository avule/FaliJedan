# FaliJedan

Veb aplikacija za organizaciju rekreativnih sportskih termina. Organizator objavi termin sa kapacitetom, igrači se prijavljuju, a kada se neko odjavi, mesto automatski preuzima prvi sa liste čekanja.

Većina rekreativnih sportova zahteva tačan broj igrača — zakupljen teren bez jednog učesnika je otkazan termin. Organizacija kroz grupne čatove ne rešava ni domet (poziv stiže samo onima koji su već u grupi) ni pouzdanost (najava dolaska ne obavezuje i ne ostavlja trag). FaliJedan dodaje i jedno i drugo: javni feed termina po gradu i sportu, plus evidenciju pojavljivanja sa ocenom pouzdanosti i automatskim sankcijama.

## Tehnologije

| Biblioteka | Verzija | Uloga |
|---|---|---|
| Next.js | `^16.2.6` | App Router, renderovanje na serveru, server akcije |
| React | `^19.2.6` | komponente |
| TypeScript | `^5.6.3` | statička provera tipova (`strict`) |
| Supabase | `@supabase/ssr ^0.10.3`, `supabase-js ^2.106.0` | PostgreSQL, Auth, Storage, Realtime |
| Tailwind CSS | `^3.4.13` | stilizacija |
| Zod | `^3.23.8` | validacija ulaza u server akcijama |
| Leaflet | `^1.9.4` + `react-leaflet ^5.0.0` | mapa termina (OpenStreetMap pločice) |
| Vitest | `^4.1.9` | jedinični testovi |

## Arhitektura

Klijent komunicira sa bazom preko **javno dostupnog anon ključa**. To je polazna pretpostavka celog modela: svaki zahtev koji može da uputi korisnički interfejs može se uputiti i mimo njega, pa provera u klijentskom kodu nema zaštitnu vrednost.

Iz toga slede tri pravila koja se drže dosledno:

**1. Pisanje ide isključivo kroz `SECURITY DEFINER` RPC.** Nad `applications` i `appearances` ne postoji nijedna RLS politika koja dozvoljava upis — direktna izmena je nemoguća. Sve menjaju funkcije u bazi (`apply_to_slot`, `withdraw_from_slot`, `approve_application`, `kick_from_slot`, `confirm_appearances`), koje uslove proveravaju unutar transakcije.

**2. Kapacitet se čuva zaključavanjem reda.** `select * from slots where id = ? for update` sprečava da dve istovremene prijave na poslednje mesto obe prođu. Isto se primenjuje pri odjavi, odobravanju i izbacivanju.

**3. Ne čuva se ono što se može izračunati.** Nivo igrača se izvodi iz XP-a, a ocena pouzdanosti iz `no_show_log` za poslednjih 30 dana (računate PostgREST kolone). Uskladištena vrednost koja se izvodi iz druge uvek pre ili kasnije odstupi.

### Poslovna logika prijava

- **casual / mid** — prijava se automatski prihvata do kapaciteta, dalje ide na listu čekanja
- **competitive** — prijava ide u `pending` i čeka organizatora; `filled_spots` se ne dira dok se ne odobri
- oslobođeno mesto (odjava ili izbacivanje) automatski preuzima prvi sa liste čekanja, po vremenu prijave

### Pouzdanost i sankcije

Ocena = `100 − 10 × (izostanci + kasne odjave u poslednjih 30 dana)`, izračunata pri čitanju, pa se oporavlja kako događaji stare. Odjava manje od 2h pre termina beleži se kao kasna. Četiri izostanka u 30 dana znače automatsku zabranu prijava na 14 dana, koja se proverava na ulazu u `apply_to_slot`.

### Gejmifikacija

XP (odigran meč 100, organizovan 60, popunjen termin 40, prvi meč u sportu 50, bonus na svaki peti u nizu 50), nivoi po krivi `500 + (L−1) × 250`, nizovi uzastopnih dolazaka, šest bedževa i rang-lista po gradu. Dodela ide samo kroz `award_xp`, koja nije dostupna nijednoj klijentskoj ulozi.

### Obaveštenja

Primarni kanal su obaveštenja unutar aplikacije (`notifications` + Realtime zvonce u zaglavlju) — rade bez ijedne spoljne usluge. Email je opcioni drugi kanal: bez `RESEND_API_KEY` slanje se tiho preskače, a sve ostalo radi normalno.

### Ograničavanje učestalosti

Jedna tabela (`rate_limits`) i jedna funkcija (`check_rate_limit`) sa fiksnim kliznim prozorom. Provera živi u bazi, jer bi se izvan nje mogla zaobići. Primenjeno na prijave (15/min), poruke (30/min), registraciju (5/15min) i slanje mejlova za potvrdu i reset lozinke (3/10min).

## Struktura

```
app/
  (auth)/         prijava, registracija, potvrda mejla
  (app)/          igraj, novi-slot, moji-slotovi, prijave, profil, slot/[id], igrac/[id]
  auth/           callback, reset lozinke, zaboravljena lozinka
  onboarding/     početno podešavanje profila
  api/cron/       reminders, close-slots
  uslovi/, privatnost/
components/       auth, chat, gamification, layout, map, nav, profile, slots, ui
lib/
  actions/        server akcije (jedini sloj pisanja)
  data/           čitanje za server komponente
  email/          notify, templates, prefs, transport
  supabase/       server, client, middleware
  __tests__/      Vitest
supabase/migrations/   0001–0021
types/database.ts
```

## Pokretanje

Potreban je Node.js 20+ i Supabase projekat.

```bash
npm install
```

Primeni migracije iz `supabase/migrations/` **u numerisanom redosledu** — svaka pretpostavka prethodne. Preko Supabase CLI (`supabase db push`) ili ručno kroz SQL editor.

Napravi `.env.local`:

```bash
# obavezno
NEXT_PUBLIC_SUPABASE_URL=https://<projekat>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon kljuc>
SUPABASE_SERVICE_ROLE_KEY=<service role kljuc>   # samo server, nikad do browsera
NEXT_PUBLIC_SITE_URL=http://localhost:3000       # auth callback i linkovi u mejlovima
CRON_SECRET=<proizvoljna tajna>                  # bez nje cron rute vraćaju 403

# opciono — bez ovoga email kanal je neaktivan, aplikacija radi normalno
RESEND_API_KEY=<kljuc>
EMAIL_FROM="FaliJedan <noreply@tvoj-domen.com>"
```

U Supabase podešavanjima dodaj `${NEXT_PUBLIC_SITE_URL}/auth/callback` u dozvoljene redirect URL-ove.

```bash
npm run dev
```

## Skripte

| Komanda | Opis |
|---|---|
| `npm run dev` | razvojni server |
| `npm run dev:turbo` | razvojni server sa Turbopack-om |
| `npm run build` | produkciona izgradnja |
| `npm start` | pokretanje izgrađene aplikacije |
| `npm run lint` | ESLint |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | Vitest |

## Periodični poslovi

Definisani u `vercel.json`, oba se vrte svakog sata i oba zahtevaju `Authorization: Bearer $CRON_SECRET`:

- `/api/cron/reminders` — podsetnik za termine koji počinju za 23–25h. Pravi obaveštenje u aplikaciji za svakog prihvaćenog igrača, i mejl onima sa adresom. Dupli podsetnik sprečava `applications.reminder_sent_at`.
- `/api/cron/close-slots` — zatvara termine koji su počeli pre više od 4h a organizator nije potvrdio pojavljivanja. Dira samo status, nikome ne menja pouzdanost.

## Testovi

```bash
npm test
```

Pokriveno je ono što je čista, deterministička logika — kriva nivoa, katalog XP-a i registar bedževa. Poslovna logika u bazi (RPC funkcije i RLS politike) **nije** pokrivena automatizovanim testovima; za to bi trebalo okruženje sa privremenom instancom baze i izvršavanjem upita pod različitim identitetima.

## Migracije

21 migracija, primenjuju se u numerisanom redosledu. Nekoliko njih su ispravke ranijih, sa obrazloženjem u komentarima samog fajla:

| | |
|---|---|
| `0006` | skinut direktan upis na `applications` i `appearances` (javni anon ključ) |
| `0010` | sudar imena kolone `level` sa postojećim enumom; nivo se od tada računa iz XP-a |
| `0011` | zatvorena javno čitljiva XP istorija |
| `0012` | vraćeno ručno odobravanje takmičarskih termina koje je `0009` nehotice prepisala |
| `0019` | povučen grant na `check_rate_limit` kojim se mogla trošiti tuđa kvota |
| `0021` | pouzdanost prestala da se čuva, računa se iz `no_show_log` pri čitanju |

## Licenca

Projekat je rađen kao diplomski rad na Univerzitetu Singidunum, Fakultet za informatiku i računarstvo.
