# Lokality výstavby — Poprad 60 km

Statická HTML stránka so zoznamom lokalít a projektov výstavby v okruhu približne 60 km od Popradu.

## Nasadenie cez GitHub + Vercel

1. Vytvor nový GitHub repozitár.
2. Nahraj obsah tohto priečinka do koreňa repozitára.
3. Vo Verceli zvoľ **Add New → Project** a importuj GitHub repozitár.
4. Framework Preset nechaj **Other**.
5. Build Command a Output Directory nechaj prázdne.
6. Klikni **Deploy**.
7. Vercel vytvorí verejnú adresu `*.vercel.app`.
8. V **Project → Settings → Domains** pridaj vlastnú doménu.
9. DNS nastav podľa `WEBGLOBE-DNS.md`.

Každý ďalší push do hlavnej vetvy GitHub repozitára Vercel automaticky nasadí.
