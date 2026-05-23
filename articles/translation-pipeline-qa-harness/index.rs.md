---
title: "Pokušao sam da napravim prevodilac za blog. Na kraju sam napravio sistem zaštitnih provera."
description: "Praktični postmortem o automatizaciji prevoda bloga na ruski i srpski: lokalni modeli, GPT-4.1 nano preko API-ja, pokidane fusnote, curenje ćirilice i konačna odluka da alati čuvaju strukturu, a finalni glas ostane urednički."
date: 2026-05-23
lastmod: "2026-05-23"
draft: true
tags: ["build-logs", "systems-automation", "product-ai", "pet-projects"]
cover: ""
toc: true
---

Počeo sam sa jednostavnom željom: imao sam engleske članke na dzarlax.dev, i želeo sam rusku i srpsku verziju bez da svaki post pretvorim u projekat za vikend.

Oblik je delovao automatski izvediv. Izvor je već bio u Markdown formatu. Sajt je već imao rutiranje prilagođeno jeziku. Pišem u Obsidian vault-u. Kolekcije članaka su predvidljive:

```text
articles/<slug>/index.md
articles/<slug>/index.ru.md
articles/<slug>/index.rs.md
```

Tako je početno pitanje zvučalo tehnički: koji model prevođenja da koristim?

Ispostavilo se da je to bilo pogrešno pitanje. Pravo pitanje je bilo: **koje delove prevođenja treba automatizovati, a koje zadržati kao urednički?**

Konačni odgovor nije herojski end-to-end prevodilac. To je mnogo manje romantično: generator nacrta okružen determinističkim QA. Model prevodi. Alatni lanac štiti Markdown, linkove, fusnote, kodne opsege, jezičke ograničenja, budžete za izvršenje i stanje pregleda. Finalni prolaz teksta dešava se u ChatGPT aplikaciji i u mom uređivaču, jer je tamo tekst zaista dobar.

Ovo je put koji me je doveo do toga.

## Prevodilac za koji sam mislio da mi treba

Prva verzija je bila očigledna: poslati članak lokalnom LLM-u sa glosarijem i glasovnim promptom. Već sam imao Ollamu. Moguće je bilo pokrenuti `aya-expanse:32b`. Bio je dovoljno velik da deluje uverljivo i dovoljno višejezičan da bude izazovan.

Za ruski jezik, često je bio prihvatljiv. Za srpski latinicu, nije bio.

Neuspesi nisu bili dramatični na način na koji obično jesu kod benchmark neuspeha. Nije štampao besmislice svaki put. Štampao je tekst koji je bio dovoljno blizu da bude opasan: slovenski izgledajuća proza sa češkim, poljskim, hrvatskim ili bosanskim ostacima na mestima gde mi je bio potreban srpski latinica. Tečno čitanje bi to primetilo. Nisam dovoljno tečan u srpskom da bih sve to pouzdano uočio.

Zatim sam probao klasični dvostepeni dizajn:

1. Koristiti OPUS-MT / Marian za sirovi prevod.
2. Koristiti veći LLM kao fazu dorade.

To je delovalo privlačno na papiru. Specijalizovani NMT model trebao je da zna gramatiku; LLM je trebao da poznaje stil.

U praksi, granica je bila nejasna. NMT faza je odbijala brendove i oštećivala inline Markdown. Faza dorade ponekad je popravila ton, ali je takođe izmišljala strukturu. Jedan prolaz je dodao fantomski vrhunski naslov. Drugi je promenio pravila interpunkcije koja su mu bila eksplicitno data za očuvanje. LLM se nije ponašao kao mehanički lektor. Ponašao se kao pisac.

To je korisno kada želite pisca. Skupo je kada želite zakrpu.

## Prvi korisni baseline bio je dosadan

TranslateGemma je promenila osnovni model.

Run `translategemma:12b` nije bio savršen, ali je odradio važne dosadne stvari dobro: sačuvao brendove, sačuvao inline kod, održao Markdown oblik, izbegao srpsku salatu i završio brzo.

Arhiva ranih eksperimenata u `_meta/translation-experiments` završila je ovako:

| Run | Pipeline | Result |
|---|---|---|
| Aya 32B | jednostepeni lokalni LLM | Prihvatljiv RU, nepouzdan srpski latinica |
| OPUS-MT -> Aya 32B | NMT plus dorada | Bolja gramatika, ali šteta na brendu i Markdown-u plus izmišljena struktura |
| TranslateGemma 12B | jednostepeni model za prevođenje | Najbolja strukturalna osnova, dovoljno brzo za stvarnu upotrebu |
| TranslateGemma 12B -> Aya 32B | prevođenje plus dorada | Pogoršana struktura i interpunkcija, nije pouzdano ispravila pojmove u glosaru |

Iznenađujući rezultat nije bio da je TranslateGemma bio najbolji pisac. Nije bio. Rezultat je bio da je bio najbolji **producent nacrta**. To je uži posao, i mnogo lakši za pouzdano obavljanje.

U ovom trenutku još sam mislio da ću dodati drugi model za doradu. Benchmark run je uništio većinu te ideje.

## Benchmark je odgovorio na drugo pitanje

Obavio sam širu poređenje na dva članka:

- kratak, sa mnogo brendova post: `sleeping-terminal-1000-dollars`;
- duži, sa mnogo termina post na Health Dashboard-u: `part-4-readiness-stopped-being-one-number`.

Kandidati su bili porodica TranslateGemma, Gemma 3, Aya 32B i NLLB. Probe su bile namerno neprivlačne: naslovi, inline kodovi, tokeni brendova, em-dashovi, formatiranje brojeva, curenja ćiriličnog pisma, i očigledni ostaci češkog/poljskog/bosanskog/hrvatskog.

Tabela latencije sama je bila dovoljna da resetuje očekivanja:

| Model | Kratak članak, RU+RS | Duži članak, RU+RS | Napomene |
|---|---:|---:|---|
| TranslateGemma 4B | 29s | 47s | Brz, upotrebljiv nacrt kvaliteta |
| TranslateGemma 12B | 54s | 89s | Najbolji podrazumevani kompromis |
| TranslateGemma 27B | 536s | ~870s | Ponekad bolji, mnogo sporiji |
| Gemma 3 12B | 47s | 116s | Dobar prozni tekst, veći rizik od formatiranja |
| Gemma 3 27B | 521s | ~1700s na jednom RS delu | Spor, mešoviti rezultati |
| Aya 32B | 863s | ~1880s | Spor i strukturno rizičan |
| NLLB 1.3B | 2022s na kratkom testu | diskvalifikovan | Nije pouzdano preživeo Markdown |

Bilo je primamljivih detalja. Gemma 3 ponekad odabere bolji srpski termin. TranslateGemma 27B ponekad je zahtevao manje ručnih ispravki u glosaru. Ali svako poboljšanje donosilo je i novu regresiju: formatiranje valuta u zapadnom stilu, padeži engleskih imenica u srpskim sufiksima, ili mnogo duže vreme izvršavanja.

Najvažniji rezultat benchmarka bio je u vezi sa onim **šta** ne treba automatizovati.

Glosar je imao uslovna pravila poput: zadržati `readiness` na engleskom kada se odnosi na konkretan rezultat oporavka; u suprotnom ga prevesti. Nijedan model to nije dosledno radio. Tabela u poređenju učinila je zaključak nemogućim za izbegavanje: ovo nije bio problem modela za prevođenje. To je bila urednička odluka sa lokalnim kontekstom. Trebalo je da je donese recenzent.

To je bio prvi princip dizajna:

> Ne trošiti budžet za automatizaciju na sudske odluke koje i dalje zahtevaju ljudsku procenu.

## Zatim je masovni prolaz pukao na staromodan način

Sledeći neuspeh nije bio lingvistički. Bio je mehanički.

Masovni prolaz preko osam delova Dashboard-a za zdravlje koristio je ograničenje izlaza koje je bilo previše malo za duže članke. Model nije bacio grešku. Samo se zaustavio.

Vzorac štete bio je vrlo specifičan:

- definicije fusnota su nestale, jer su bile na kraju izvora;
- završni odeljci su nestali u dužim člancima;
- neki blokovi koda su nestali;
- srpska ćirilica je procurila u izlaz na latinici.

Ovo je bilo korisno jer je razjasnilo drugo pravilo dizajna:

> Izlaz prevoda nije validan jer izgleda kao proza. Validan je samo nakon što prođu strukturne provere.

To je potisnulo pipeline ka chunkovanju, zaštiti zamenskih oznaka, ponovnim pokušajima i budžetima.

Alat je počeo da štiti ograđene blokove koda, inline kod i fusnote pre slanja delova modelu. Počeo je da beleži profile prolaza. Dobio je čvrste granice poput `TRANSLATION_MAX_MODEL_CALLS` i `TRANSLATION_MAX_CHUNK_RETRIES`, jer je petlja za ponovni pokušaj bez budžeta samo budući incident naplate sa lepšim zapisima.

Vrata kvaliteta takođe su prestala da budu provera vibra. Morala su da ne uspeju ako je zamenska oznaka nestala, definicija fusnote ostala bez vlasnika, ili ako je srpska latinica sadržavala ćirilicu van dozvoljenih citiranih primera.

## GPT nano preko API-ja učinio je ekonomiju dosadnom

Nakon eksperimenata sa lokalnim modelom, pokušao sam `openai/gpt-4.1-nano` putem OpenRouter-a.

Prvi rad u proizvodnom okruženju bio je namerno ne potpuno završen. Obuhvatio je sve članke osim već objavljenog posta o spavanju-terminalu, na ruskom i srpskom.

Rezime je bio nezgrapan, ali informativan:

| Metrika | Rezultat |
|---|---:|
| Pokušanih poslova | 18 |
| Završenih poslova | 9 |
| Neuspešnih ili prekinutih poslova | 9 |
| Primećeni profilisani trošak | $0.048265 |
| Zbir trajanja finalizovanih poslova | 30.8 min |

Važna linija nije trošak, iako je trošak bio dovoljno nizak da prestane biti glavni problem. Važna linija je da su neuspešni poslovi obično neuspevali **nakon** prevođenja blokova, na lokalnom kontrolnom prolazu kvaliteta.

Većina ruskih poslova prošla je. Srpski poslovi su više puta stali na `Serbian Latin output contains Cyrillic outside code blocks`. Jedan ruski posao je neuspeo zbog nedostajuće placeholder za fusnotu. To nisu bili razlozi za odustajanje od hostovanog modela. To su bili razlozi za poboljšanje okvira.

Sledeći radovi su dodali strože zahteve za ponovni pokušaj, normalizaciju na srpskom, ponovne pokušaje specifične za placeholder, artefakte prekontrole pod `_meta/translation-precheck` i izlaz za debug koji nije zatrpavao direktorijume članaka.

Preostali srpski rad v2 sa strogim pravilima završio je nedostajuće delove:

| Članak | Jezik | Status | Sekunde | Najsporiji blok |
|---|---:|---|---:|---|
| Deo 2 | RS | završen | 72.9 | odeljak, 11.7s |
| Deo 3 | RS | završen | 66.8 | fusnote, 11.8s |
| Deo 5 | RS | završen | 80.8 | fusnote, 12.5s |
| Deo 6 | RS | završen | 112.6 | fusnote, 18.6s |
| Deo 7 | RS | završen | 133.3 | odeljak, 33.4s |
| Deo 8 | RS | završen | 220.7 | odeljak, 72.9s |

Ovo je bio trenutak kada je izbor modela postao manje interesantan od sistema oko njega.

GPT nano je bio dovoljno jeftin. TranslateGemma je bila dovoljno lokalna. Ni jedan od njih nije uklonio potrebu za završnim uređivanjem. Oboje su postali prihvatljivi kao alati za izradu nacrta ako alatni lanac oko njih može da mi kaže kada su prekinuli strukturu.

## Sramni deo: aplikacija je i dalje bolje pisala prozu

Posle svega toga, finalno doterivanje članka i dalje je često bolje funkcionisalo u ChatGPT aplikaciji.

To bi moglo zvučati kao neuspeh. Ne mislim da jeste.

Lokalni pipeline je pokušavao da obavi dva posla odjednom:

1. proizvede strukturno sigurnu prevod;
2. proizvede završnu, objavljivu prozu u mom stilu.

Prvi posao je inženjerski problem. Drugi je urednički.

Kada sam oba posla spojio u isti automatizovani prolaz, dobio sam loše kompromisne rezultate. Jači modeli za prepisivanje poboljšavali su neka rečenice, ali su oštećivali Markdown ili su driftali terminologiju. Modeli fokusirani na prevod očuvali su strukturu, ali su ponekad proizvodili tekst koji je zvučao kao tačan mašinski prevod. Deterministički skript može da detektuje nedostajući fusnotu. Ne može da proceni da li ruski naslov deluje kao fraza koju bi čovek zaista napisao.

Najproduktivniji radni tok, stoga, nije bio end-to-end automatizacija. Bio je to podela posla:

```text
English canonical article
   -> draft translation
   -> structural QA
   -> ChatGPT app editorial pass
   -> post-edit structural QA
   -> draft:false + mark-reviewed
```

Aplikacija sme da bude urednik proze. Repozitorijum je odgovoran da ta izmena bude sigurna za lepljenje nazad.

## Konačni alat je zaštitni okvir

Trenutni `blog-translator` nije magični prevodilac. To je pojasevi sa oštrim granicama.

On radi sledeće stvari:

- generiše nacrte prevoda za `index.ru.md` i `index.rs.md`;
- štiti Markdown strukture pre poziva modela;
- deli duge članke i zapisuje profile po delu;
- sprovodi ograničenja za ponovni pokušaj i pozive modela;
- arhivira pokrete pod `_meta/translation-runs` i `_meta/translation-experiments`;
- prati stanje prevedeno/recenzirano/ zastarelo u `_meta/translation-registry.json`;
- sprovodi deterministički QA nad člancima i stranicama serija prevedenih sadržaja.

Najnoviji deo je `translation-qa.py`. Namerno je dosadan. Proverava frontmatter, `draft` stanje na zahtev, reference i definicije fusnota u odnosu na izvorni engleski tekst, Markdown URL-ove, sirove URL-ove, code fence-ove, pokvarene bold/kod artefakte, curenje srpske ćirilice i `git diff --check`.

Takođe zna da su članci i stranice serija različitih oblika:

```bash
python bin/translation-qa.py --vault /path/to/blog --slug part-8-asking-before-telling --lang rs
python bin/translation-qa.py --vault /path/to/blog --kind series --slug health-dashboard
python bin/translation-qa.py --vault /path/to/blog --kind all --expect-draft false
```

Ta poslednja komanda je važna jer stranica koju sam skoro zaboravio nije bio članak. To je bila stranica prevedene serije.

## Šta bih ponovo automatizovao

Apsolutno bih automatizovao nacrt.

Automatizovao bih zaštitu kod blokova, zaštitu inline-koda, provere fusnota, provere linkova, provere skripti, pokretanje manifestacija, ponovne pokušaje, sažetke troškova i stanje pregleda. Svako od toga bih zadržao.

Ne bih pokušavao da napravim isti tok za odgovornost za konačni glas.

Bolja lekcija je uža: koristite modele tamo gde su jeftini i korisni, a zatim gradite determinističke sisteme oko načina na koji oni zaista mogu da otkažu.

Za moj blog, to znači da izvorni sadržaj ostaje na engleskom. Ruski i srpski počinju kao nacrti generisani modelom. Alatni lanac hvata strukturna oštećenja. ChatGPT aplikacija i ja se brinemo o prozi. Zatim alatni lanac ponovo proverava pre nego što se prevod označi kao pregledan.

Manje je magično nego što sam mislio da želim.

Takođe, to je prva verzija kojoj verujem.
