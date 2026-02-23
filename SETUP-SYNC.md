# Synkronisering mellom to telefoner (Supabase)

For at begge telefoner skal se samme data, må du sette opp en gratis Supabase-database og fylle inn nøklene i `index.html`.

## 1. Lag Supabase-konto og prosjekt

1. Gå til **https://supabase.com** og klikk **Start your project**.
2. Logg inn med GitHub (eller e-post).
3. Klikk **New project**. Velg organisasjon, gi prosjektet et navn (f.eks. «sofie-og-baby»), sett passord for databasen, og klikk **Create new project**.
4. Vent til prosjektet er klart (1–2 min).

## 2. Lag tabell for app-data

1. I Supabase-dashboardet: gå til **SQL Editor** (menyen til venstre).
2. Klikk **New query** og lim inn dette:

```sql
create table app_data (
  key text primary key,
  value jsonb
);

-- Tillat lesing og skriving med anon-nøkkel (alle med lenken kan bruke appen)
alter table app_data enable row level security;

create policy "Tillat alt for anon"
  on app_data for all
  using (true)
  with check (true);
```

3. Klikk **Run** (eller Ctrl+Enter).

## 3. Hent URL og nøkkel

1. Gå til **Project Settings** (tannhjul nederst til venstre).
2. Klikk **API** i menyen.
3. Under **Project URL** kopierer du URL-en (f.eks. `https://xxxxx.supabase.co`).
4. Under **Project API keys** kopierer du **anon** **public**-nøkkelen (den som er synlig, ikke «secret»).

## 4. Lim inn i appen

1. Åpne **index.html** i en teksteditor.
2. Finn disse to linjene øverst i scriptet (rundt linje 425–426):

   ```javascript
   var SUPABASE_URL = '';   // f.eks. https://xxxxx.supabase.co
   var SUPABASE_ANON_KEY = '';  // anon/public key fra Supabase-dashboard
   ```

3. Lim inn URL mellom anførselstegnene i `SUPABASE_URL` og anon-nøkkelen i `SUPABASE_ANON_KEY`, f.eks.:

   ```javascript
   var SUPABASE_URL = 'https://xxxxx.supabase.co';
   var SUPABASE_ANON_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...';
   ```

4. Lagre filen.

## 5. Last opp appen på nytt

Last opp den oppdaterte **index.html** (og evt. denne mappen) til Netlify, GitHub Pages eller der du har lagt den. Åpne samme lenke på begge telefonene – da deler de samme data, og endringer på den ene vises på den andre (vanligvis innen ca. 30 sekunder, eller når du bytter side/oppdaterer).

---

**Uten Supabase:** Hvis du ikke fyller inn URL og nøkkel, fungerer appen som før – data lagres bare på den enkelte enheten (localStorage).
