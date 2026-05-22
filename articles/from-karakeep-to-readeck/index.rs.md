---
title: "Zamena menadžera obeleživača od 1,3 GB jednim od 17 MB"
description: "Pritisak na memoriju na mom VPS-u od 7,6 GB naterao me je da napustim Karakeep. Migracija na Readeck prerasla je u mali Go projekat (višekorisnički Telegram bot i MCP server) koji sada povezujem sa Claude-om."
date: 2026-05-13
lastmod: 2026-05-22
draft: true
tags: ["build-logs", "systems-automation", "personal-stack", "pet-projects"]
cover: ""
toc: true
---

Neko vreme sam to ignorisao: svaki put kada bih pogledao `docker stats` na svom Hetzner VPS-u, Karakeep je bio ubedljivo najteži kontejner. Server od 7,6 GB RAM-a, 25 servisa i jedna Node aplikacija koja zauzima **1,32 GB** rezidentne memorije za ono što je, u mom slučaju, samo glorifikovana lista linkova sa snimcima ekrana.

Slobodna RAM memorija je pala na **1,4 GB**, swap je bio popunjen na 2,0 / 2,0 GB, a Postgres (ograničen na 768 MB) je dostizao 61% iskorišćenosti. Ništa nije gorelo, ali rezerva je prestala da deluje kao rezerva.

Ovaj post je priča o tome kako sam to razvezao. Postalo je tri stvari, redom: revizija, migracija i zatim, jer delovi sa police nisu baš odgovarali, mali Go projekat.

## Revizija

Prvi korak je bio da se utvrdi šta je zapravo trošilo najviše resursa. `docker stats --no-stream` i `for f in /proc/*/status; do awk '/^VmSwap:/{if($2>0)print …}' $f; done` su rangirali sve po memoriji i po rezidentnosti u swap-u. Prvih šest:

| Kontejner | RAM |
|---|---:|
| `karakeep-web` | 1.32 GB |
| `memory-embeddings` (TEI za RAG) | 964 MB |
| `authentik-server` | 728 MB |
| `city_dashboard` | 622 MB |
| `infra-postgres` | 469 MB |
| `authentik-worker` | 281 MB |

Swap od 2 GB bio je skoro potpuno „hladan“. `vmstat` je pokazivao `si=2, so=3 kB/s`: swap was full, ali aktivnog swap-ovanja zapravo nije bilo. Kernel je prebacio u swap neaktivne procese (TEI se pokreće jednom u 30 minuta, a radnici Evening News-a su takođe periodični) i držao aktivne stranice u RAM-u. Taj pritisak je bio školski primer zdravog ponašanja sistema, a ne stvarni problem.

Prava ispravka je bila jednostavna: povukao sam novu Karakeep sliku (njihov `:release` tag je zaostajao tri meseca), dodao drugi swap fajl od 4 GB i smanjio `vm.swappiness` sa Ubuntu-ove podrazumevane vrednosti od 60 na 20. Nakon toga:

| Metrika | Pre | Posle |
|---|---:|---:|
| Koristi se RAM | 5.4 GB | 4.4 GB |
| Dostupno | 1.4 GB | 2.7 GB |
| Swap | 2.0 / 2 GB (100%) | 1.9 / 6 GB (32%) |

Jednostavna nadogradnja verzije Karakeepa je smanjila njegov RAM sa 1,32 GB na 818 MB, što je ušteda od oko 500 MB samo zahvaljujući svežem procesu i čistom Node heap-u. Mašina je ponovo prodisala.

Ali kada jednom skineš 500 MB sa cilja od 800 MB, počneš da se pitaš da li ti uopšte treba tih 800 MB.

## Izbor

Karakeep ima ozbiljne prednosti: automatsko tagovanje pomoću veštačke inteligencije, Chrome-om vođen pipeline za snimanje stranica i ekrana, i nativne mobilne aplikacije sa share-proširenjima. Jednakost u mom slučaju je da su većina sačuvanih stavki URL-ovi prosleđeni iz Telegrama, koje kasnije čitam na iOS-u. AI oznake su lepa stvar, ali ne i neophodna. Arhiva snimaka ekrana je takođe lepa stvar, ali funkcionalan share sheet na mobilnim uređajima je obavezan.

Moj prvi instinkt bio je [linkding](https://github.com/sissbruecker/linkding). Python/Django, oko 100 MB rezidentno, i neobično bogat ekosistem trećih strana: tri iOS aplikacije (LinkBuddy, Linkdy, LinkThing), četiri Android klijenta (LinkBuddy, Linkdy, Linklater, Pinkt), nekoliko Telegram botova, proširenja za pretraživače, čak i "linkding-injector" koji prikazuje vaše sačuvane linkove unutar Google ili DuckDuckGo rezultata. Radio bi.

Ono što me zaustavilo bio je UI. linkding je kompetentan interni alat, gust i funkcionalan. Estetika je "ticket tracker 2019", i ja bih gledao u ovu stvar svakodnevno, u svoje slobodno vreme. To nije tehnička zamerka, ali je prava.

Sledeći na listi bio je [Readeck](https://readeck.org/). Iz iste Go porodice kao i ostatak mog steka, oko 60 MB rezidentne memorije, uz OPDS podršku za slanje obeleživača na e-čitač u EPUB formatu. Prethodni put kada sam ga razmatrao, odustao sam jer nije bilo nativnih mobilnih aplikacija. Ovog puta sam pogledao napomene o izdanju i otkrio da je [verzija v0.22 iz marta 2026.](https://readeck.org/en/blog/202602-readeck-22/) donela iOS aplikaciju sa OAuth-om i offline čitanjem, uz aktivan Android klijent na [F-Droid-u](https://f-droid.org/packages/de.readeckapp/). Ta prepreka je sada uklonjena.

[Shiori](https://github.com/go-shiori/shiori) bio je na listi radi potpunosti. Go binarno, oko 30 MB, namerno minimalno: nema mobilnih aplikacija, nema AI, beta-stage proširenje za pretraživač. Pravi alat za nekoga, pogrešan za mene.

Jedina preostala realna zamerka za Readeck bilo je Karakeep-ovo automatsko tagovanje pomoću AI-ja. Razmišljao sam o tome neko vreme. Dosadniji odgovor je da u praksi skoro nikada nisam pretraživao obeleživače po tagovima koje je Karakeep generisao; bili su zanimljivi za gledanje nakon čuvanja, ali ne i ključ za pronalaženje. Zanimljiviji odgovor je da uz MCP server ispred Readecka, AI tagovanje postaje BYO-LLM: Claude može da pozove `readeck_get_article`, sažme ga i pozove `readeck_add_labels` na zahtev i po mom ukusu. To nije funkcija koju gubim, već je samo premeštam na mesto koje u potpunosti kontrolišem.

Readeck je pobedio. Korisničko iskustvo čitanja je čistije nego na linkding-u, situacija sa mobilnim aplikacijama je sada zadovoljavajuća, u pitanju je Go binarni fajl, ima OPDS za e-čitač, a zamerka oko AI tagovanja se ispostavila kao rešiva, a ne fatalna. Jedini kompromis koji ostaje jeste nedostatak punih Chrome snimaka ekrana. Readeck izdvaja tekst članka i čuva lokalne resurse, ali ne čuva kompletan vizuelni arhiv stranice. Za način na koji koristim menadžer obeleživača, to je fer razmena.

## Povezivanje

Dva postojeća dela infrastrukture su nosila implementaciju: deljeni Postgres (`infra-postgres`) i authentik SSO.

Za Postgres sam samo kreirao `readeck_user` ulogu i `readeck` bazu podataka u istoj instanci koju Authentik i nekoliko drugih servisa već koriste. Readeck kontejner se povezuje sa `READECK_DATABASE_SOURCE=postgres://readeck_user:…@infra-postgres-1:5432/readeck?sslmode=disable`. Jedan backup pipeline pokriva sve.

SSO je bio teži nego što sam očekivao.

Readeck podržava prosleđenu autentifikaciju (forwarded authentication) iz kutije: čita `Remote-User`, `Remote-Email` i `Remote-Groups` zaglavlja od poverljivog reverznog proksija. Authentik proxy outpost emituje `X-authentik-username`, `X-authentik-email` i `X-authentik-groups`. Ugrađeni middlewares u Traefik-u ne mogu da preimenuju zaglavlja. Mogu da postave statička prilagođena zaglavlja, ali ne mogu da ih generišu na osnovu vrednosti iz dolaznih zaglavlja.

Moj prvi pokušaj bio je Caddy sidecar ispred Readecka:

```caddyfile
:8080 {
  reverse_proxy readeck:8000 {
    header_up Remote-User   {http.request.header.X-Authentik-Username}
    header_up Remote-Email  {http.request.header.X-Authentik-Email}
    header_up Remote-Groups admin
  }
}
```

To je radilo: oko 10 MB RAM-a za shim, dva kontejnera po servisu, ali je funkcionisalo ispravno.

Zatim sam krenuo da tražim čišći put i našao sam ga: mape opsega Authentik mogu vratiti poseban ključ, `ak_proxy.additionalHeaders`, koji outpost emituje kao proizvoljna zaglavlja odgovora. Mapa opsega za Readeck postala je:

```python
return {
    "ak_proxy": {
        "user_attributes": request.user.group_attributes(request),
        "is_superuser": request.user.is_superuser,
        "additionalHeaders": {
            "Remote-User":   request.user.username,
            "Remote-Email":  request.user.email,
            "Remote-Groups": "admin" if request.user.is_superuser else "user",
        },
    }
}
```

Sve je rešeno jednim specifičnim `authResponseHeaders=…,Remote-User,Remote-Email,Remote-Groups` na forwardAuth middleware-u unutar Traefik labela (oznaka), bez ikakvog sidecara. Ideja sa Caddy-jem je tiho umrla.

Tokom testiranja pojavila su se još dva ograničenja:

1. **Mobilne aplikacije koriste API tokene, a ne OAuth kolačiće.** Autentifikacija svakog `/api/*` zahteva kroz Authentik bi onemogućila rad iOS aplikacije i bilo kog klijenta koji koristi Bearer token. Rešenje: drugi Traefik ruter za `Host(read.dzarlax.dev) && PathPrefix(/api)` koji zaobilazi SSO middleware i prosleđuje zahteve direktno Readeck-u. Readeck samostalno obrađuje Bearer autentifikaciju za te zahteve.
2. **Let's Encrypt mi je uveo rate limit.** Pokrenuo sam deployment pre nego što se DNS zapis propagirao. Pet brzih ACME neuspeha pokrenulo je blokadu „previše neuspelih autorizacija za `read.dzarlax.dev`, pokušajte ponovo nakon...“. Sačekao sam da prođe taj prozor, restartovao kontejner, i sertifikat je izdat iz prvog pokušaja. Lekcija: ne puštajte u rad rutu sa TLS terminacijom dok DNS zaista ne postane aktivan.

## Alat

Ovo je mesto gde je prestalo biti migracija i počelo biti projekat.

Stari pipeline Telegram→Karakeep koristio je [karakeepbot](https://github.com/madh93/karakeepbot), Go bot treće strane koji koristi Karakeep API. Koristio sam isti Telegram bot identitet u BotFather-u (i isti token), ali novi backend komunicira preko drugačijeg API-ja. Zato je morao da se napiše novi program koji će razgovarati sa njim.

Takođe sam želeo Readeck unutar Claude-a. Moji postojeći MCP serveri za ličnu memoriju i kalendar su već postali toliko korisni da je dodavanje komandi „pretraži moje obeleživače“ i „pročitaj ovaj članak“ delovalo očigledno vredno. Bilo je lakše to implementirati u okviru iste baze koda koja pokreće bota, pošto dele zajednički API klijent.

Repozitorijum je [Dzarlax-AI/readeck_toolkit](https://github.com/Dzarlax-AI/readeck_toolkit): jedan Go modul, dva binarna fajla (`cmd/bot`, `cmd/mcp`), jedna Docker slika. Oblik koji je nastao nakon nekoliko iteracija:

- **Bot** je višekorisnički (multi-tenant) preko `config.toml`. Svaki `[[tenants]]` blok mapira Telegram ID korisnika na Readeck API token. Dolazna poruka → pronađi ID pošiljaoca → iskoristi taj korisnički token za pozivanje Readeck-a → obeleživač završava na pravom nalogu. Nepoznati pošiljaoci se tiho ignorišu. Dodavanje novog korisnika (npr. za zajedničku upotrebu u domaćinstvu) ide ovako: kreira se Readeck API token u Podešavanjima → API tokeni, pošalje se poruka `/whoami` botu da se dobije numerički ID, i zatim se doda novi tenant blok u konfiguraciju i pokrene `docker compose restart bot`.
- **MCP** je suprotan: ne čuva stanje i nema kredencijale na serveru. Server poznaje samo osnovni URL Readeck-a. Svaki MCP klijent koji se povezuje dostavlja sopstveni Readeck token preko `X-API-Key` zaglavlja prilikom povezivanja; tool handler preuzima token iz konteksta zahteva i konstruiše Readeck klijenta za svaki poziv. Jedna MCP instanca se može bezbedno deliti: Readeck sprovodi kontrolu pristupa na nivou tokena. Nema konfiguracije korisnika na serveru, niti tajni na disku.

Ovde su takođe dva slepa kraja, vredna pomena:

- **Prvobitni dizajn MCP-a je koristio SSE transport.** `NewSSEServer` iz biblioteke `mcp-go` bio je najlakši podrazumevani izbor. Radio je lokalno. Međutim, iza Traefik-ovog `stripprefix` middleware-a, SSE događaj za `endpoint` je oglašavao `/message?sessionId=…` bez prefiksa `/readeck`, pa je klijent upućivao zahteve na pogrešnu rutu. Rešavanje ovoga je značilo uklanjanje `stripprefix` pravila i obaveštavanje servera o punoj javnoj putanji. Zatim sam ponovo proverio specifikaciju i otkrio da se **SSE sada smatra zastarelim**. Moderni MCP serveri bi trebali da koriste Streamable HTTP (jedan POST endpoint, uz opcioni chunked streaming odgovor). Na kraju je `server.NewStreamableHTTPServer(s, server.WithStateLess(true), server.WithEndpointPath("/readeck/mcp"))` bio i čistije i jednostavnije rešenje za multi-tenant arhitekturu.
- **Prvobitni `config.toml` je imao zaseban `[mcp]` odeljak sa `tenant` poljem** kako bi MCP mogao da odabere u ime kog korisnika deluje. Nakon prelaska na `X-API-Key` po zahtevu, ceo taj odeljak je obrisan. MCP-u je sada potreban samo `[readeck].base_url`; identitet korisnika se određuje na osnovu zaglavlja.

Konačna površina alata (devet funkcija):

```
readeck_save           save URL, optional title + labels
readeck_search         full-text search
readeck_list_recent    last N bookmarks
readeck_get_article    extracted article, HTML→Markdown server-side
readeck_mark_read      flip is_archived
readeck_add_labels     append labels, preserve existing
readeck_remove_labels  drop specified labels
readeck_delete         permanent delete
readeck_list_labels    every label with bookmark count
```

`readeck_get_article` je funkcija koja zaista pokazuje svoju vrednost unutar Claude-a. Prirodan prompt je nešto poput „pronađi moj sačuvani članak o Postgres `shared_buffers` i sažmi njegove konkretne preporuke“. Claude poziva `readeck_search` sa upitom, bira najrelevantniji ID sa vraćene liste, poziva `readeck_get_article` i pravi sažetak. Sa moje strane, ja čak i ne otvaram web interfejs. Povežite ovo sa `readeck_add_labels` i dobijate BYO-LLM tagger koji rešava nedostatak Karakeep-ovih automatskih oznaka iz prethodnog odeljka.

## Gde je završilo

Bot i MCP zajedno koriste svega **7 MB** RAM-a u stanju mirovanja. Karakeep, koji sam zaustavio ali zadržao na disku dve nedelje za svaki slučaj, zauzimao je 818 MB. To je 47 puta veći otisak po servisu, u zamenu za nedostatak vizuelnih snimaka stranica, nešto manje ispoliran iOS doživljaj i oko tri popodneva rada.

Uklanjanje Karakeepa je zakazano u Todoist-u za dve nedelje, dovoljno dugo da otkrijem šta mi nedostaje. Do sada je odgovor "automatski AI tagovi, povremeno", što je tačno ta rupa koju MCP može popuniti čim sednem i napišem Claude prompt za to.

## Šta je sledeće

Očigledan korak za v2 jeste save-hook u botu. Trenutno bot samo poziva `POST /api/bookmarks` i odgovara. Ako ga proširim da šalje i `POST {id, url, manual_labels}` na `save_hook_url` konfigurisan za svakog korisnika ponaosob, bilo šta na prijemnoj strani (Claude rutina, n8n workflow ili jednostavan skript sa API ključem modela) može preuzeti članak preko MCP-a, generisati AI tagove i sažetak, i vratiti ih nazad preko `readeck_add_labels` uz ažuriranje opisa. Građevni blokovi su već tu: bot se uredno aktivira pri čuvanju, a MCP može da čita i piše sve što je potrebno. Nedostaje samo webhook koji bi to povezao. To je otprilike jedno veče posla i rešava automatski deo nedostatka AI oznaka, bez ugrađivanja LLM-a u sam alat. Pošto je poenta bila BYO-LLM, hook treba da ostane hook.

Repo: [github.com/Dzarlax-AI/readeck_toolkit](https://github.com/Dzarlax-AI/readeck_toolkit). Licenciran je pod MIT-om, a multi-arch Docker imidž se nalazi na `ghcr.io/dzarlax-ai/readeck-toolkit`. Čak i za jednog korisnika bot opravdava svoje postojanje: iOS share sheet šalje URL direktno njemu u jednom tapu, bot ga čuva sa opcionalnim `#hashtag` oznakama i odgovara sa linkom ka Readeck-u, tako da nikada ne morate da otvarate web interfejs samo da biste sačuvali link. Multi-tenant konfiguracija je tu u slučaju da želite da podelite instancu sa partnerom ili malim timom. MCP server je namenjen svima koji koriste Claude (ili bilo koji drugi MCP-kompatibilan klijent) sa sopstvenim Readeck-om.
