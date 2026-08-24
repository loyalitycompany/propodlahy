# Webglobe DNS → Vercel

Najbezpečnejší variant je ponechať DNS vo Webglobe a zmeniť iba webové A/CNAME záznamy.

## 1. Najprv pridaj doménu vo Verceli

Vo Verceli otvor `Project → Settings → Domains` a pridaj hlavnú doménu aj `www`. Vercel zobrazí presné DNS hodnoty pre tvoj projekt; tie majú prednosť pred všeobecnými hodnotami nižšie.

## 2. Webglobe — hlavná doména

V `Doména → DNS → DNS záznamy` vytvor alebo uprav:

- **Meno:** nechaj prázdne
- **Typ:** A
- **Hodnota:** `76.76.21.21`
- **TTL:** `3600`

Webglobe používa prázdne pole Meno pre apex/hlavnú doménu.

## 3. Webglobe — www

Vytvor alebo uprav:

- **Meno:** `www`
- **Typ:** CNAME
- **Hodnota:** `cname.vercel-dns-0.com`
- **TTL:** `3600`

Ak Vercel pri projekte zobrazí unikátny CNAME, použi presne tú hodnotu namiesto všeobecnej.

## 4. Dôležité

Ak cez Webglobe používaš e-mail, nemaž MX, SPF, DKIM ani DMARC záznamy. Odstráň iba konfliktné staré webové A/AAAA/CNAME záznamy pre apex alebo `www`, ktoré smerujú na pôvodný hosting.

Po uložení sa vráť do Vercel → Settings → Domains a skontroluj stav. HTTPS certifikát zabezpečí Vercel automaticky po správnom DNS.

## Alternatíva: nameservery Vercelu

Je možné nastaviť `ns1.vercel-dns.com` a `ns2.vercel-dns.com`, ale iba ak prenesieš do Vercelu všetky existujúce DNS záznamy vrátane e-mailových. Pre tento web je jednoduchší a bezpečnejší A/CNAME variant vyššie.
