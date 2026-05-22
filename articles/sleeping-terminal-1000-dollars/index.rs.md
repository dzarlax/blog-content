---
title: "Kako me je usnuli terminal koštao 1.000 dolara preko noći"
description: "Post-mortem za Claude Code o pozadinskim demonima, keširanju upita i beskonačnim petljama agenata — i kako strogo ograničenje potrošnje nije uspelo da sačuva moj račun."
date: 2026-05-08
lastmod: "2026-05-21"
draft: true
tags: ["product-ai", "systems-automation", "claude-code"]
cover: ""
toc: true
canonical: "https://dzarlax.substack.com/p/how-a-sleeping-terminal-cost-me-1000"
---

Zamislite ovo: radite na projektu, koristite Claude Code da refaktorišete masivni monorepo. Veče dolazi, zatvarate poklopac laptopa, i ujutru se budite sa API računom od **$1.025** — iako ste imali stroga ograničenja potrošnje postavljena na kontrolnoj tabli za naplatu.

To se upravo meni desilo. Nakon dubokog zaranjanja u logove, rekonstruisali smo vremensku liniju i pronašli uzrok. Spoiler: krivci su bili pozadinski demoni, beskonačne petlje agenata, i — ironično — sam mehanizam za keširanje upita.

## Podešavanje

Radio sam na projektu sa ogromnom bazom koda. Svaki zahtev ka Klodu je povlačio otprilike **250.000 tokena** konteksta.

Kao omotač za Claude Code, koristio sam **AgentDeck** — zgodan alat koji deluje kao most i kreira sopstveni PTY terminal kojim upravlja pozadinski demon. U tom demonu ova priča i počinje.

## Zamka keširanja upita

Mnogi ljudi misle da su čitanja keširanih tokena u suštini besplatna. Nisu.

Keš je radio onako kako je dizajniran. Dnevnici sesija su pokazali tačno ono što biste očekivali:

- `input_tokens`: 1
- `cache_read_input_tokens`: 242,304

Ali čitanje iz keša i dalje nosi trošak po tokenu. Za Claude 3 Opus, čitanje 1M keširanih tokena košta 1,50 $. To znači da je svaki pojedinačni odgovor u ovoj sesiji koštao otprilike **0,37 $** — pre bilo kakvih izlaznih tokena.

Popust od 90% na 250.000 tokena i dalje se brzo sabira kada nešto udara model u petlji.

## "Duhovska" sesija

Uobičajeno, kada zatvorite prozor terminala, ubijate proces. Ali sa AgentDeck demonom u sredini, Claude proces je umesto toga ostao živ u pozadini.

Kada je laptop otišao u stanje mirovanja, sesija je pauzirana. macOS, međutim, periodično budi mašinu za pozadinske zadatke (Power Nap). Demon je savesno oživljavao sesiju svaki put — u logovima, ovo se pojavljivalo kao `System wake detected`.

U nekom trenutku, agent je zaglavio u petlji. Pokušavao je da završi zadatak i konstantno ponovo proveravao status.

Preživeli fragment loga ispričao je ostatak priče:

- `messageCount`: 330
- `durationMs`: 929,873 (~15.5 minuta)

Agent je pravio **jedan zahtev svake ~3 sekunde**. Svaki zahtev je koštao ~$0.37 u čitanju iz keša.

**Ukupna stopa potrošnje: ~$1.50 po sekundi, ili $120–$140 po satu** — za terminal za koji sam mislio da je zatvoren.

## Antropikova granica se nije aktivirala

Najfrustrirajući deo: imam **Claude for Work (Team) pretplatu** sa strogom Hard Limit konfiguracijom u veb konzoli organizacije. Nije se aktivirala.

Podrška je kasnije potvrdila da je postojala greška gde su API limiti za naplatu bili ignorisani za Claude Code zahteve.

Pored toga, unutar same `claude` CLI, `extraUsage` zastavica je bila postavljena na `true`, efektivno dajući agentu blanko ček protiv moje kartice.

## Zaključci

Ako koristite autonomne kodirajuće agente, ovo je kontrolna lista koju sada primenjujem:

1.  **Ne verujte demonima.** Ako koristite omotače kao što su AgentDeck ili Warp Agent, proverite da li oni zaista ubijaju sesije kada se prozor zatvori. Ja sam deinstalirao AgentDeck.
2.  **Eksplicitno završavajte sesije.** Ne ostavljajte terminal da visi. Kucajte `/exit` ili `Ctrl+D`.
3.  **Postavite stroga ograničenja tamo gde se zaista primenjuju.** Trenutno je to veb konzola, a ne Claude Code konfiguracija. Ako ustanovite da se ograničenje ne aktivira — pretpostavite da se to ne dešava i postupite u skladu s tim.
4.  **Revizija podagenata.** Komanda `/subagents` pokazuje da li ste ostavili tihog agenta da radi u pozadini.
5.  **Budite oprezni sa `--auto`.** Beskonačna autonomija na velikom monorepu može da potroši mesečni budžet za sat vremena ako se agent zaglavi u petlji ispravljanja grešaka.

Jedina stvar koja je konačno zaustavila ovu potrošnju od 1.000 dolara bila je odjava sa CLI-ja. To je tanka linija odbrane za alat koji može da troši novac tako brzo.
