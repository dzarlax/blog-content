---
title: "Kontrolna tabla zdravlja, Deo 8: Pitanje pre nego što kažem"
description: "Deo 8 mog dnevnika izgradnje Panoa za zdravlje: najnoviji deo sistema, jutarnja provera jednim tapom putem Telegrama. Još uvek nije dokazana kao korisna, i dalje je pod nadzorom, sa eksplicitnim neupotrebama kako bi se zaštitilo od neispravnih režima na koje je upozoravao deo 6."
date: 2026-05-18
lastmod: "2026-05-21"
draft: true
tags: ["build-logs", "pet-projects", "systems-automation"]
series: "health-dashboard"
series_part: 8
cover: ""
toc: true
---

Deo 6 je rekao: subjektivni unos ne može da potvrdi formulu za stres. Ta pravila važe. Formula koja se automatski podešava u odnosu na korisnikovo samoporočanje postaje zatvoreni krug bez spoljnjeg referenta. Korisnik racionalizuje post-hoc, formula se ažurira prema racionalizaciji, a sledeći krug samoporočanja je pristrasan prethodnim ishodom formule. Lek za to je da se rubrika drži spoljašnja: HRV sledećeg jutra, RHR pomak, arhitektura sna. Brojevi koje korisnik svesno ne zapisuje.

Zašto sam, nekoliko nedelja kasnije, poslao jutarnju proveru jednim tapom koja pita korisnika kako se oseća?

Zato što se pravilo primenilo na kalibraciju. Nije se odnosilo na sve što bi subjektivni unos mogao da radi, bar u teoriji. Ovaj deo je o tome šta bi te druge uloge mogle biti, i iskrena napomena na početku: **ovo je najnovija funkcija u celokupnoj seriji i ona koja još uvek nije dokazala svoju vrednost.** Nekoliko dana upotrebe u produkciji nije presuda. Provera se posmatra, a ne proglašava se uspešnom. Sve što sledi je dizajn kakav je danas i hipoteze koje stoje iza njega, a ne retrospektiva na rešeno pitanje.

## Šta je check-in, mehanički

Svako jutro, na istom tick-u raspoređivača koji bi poslao jutarnje izveštaje, server šalje Telegram poruku:

```text
How do you feel today?
[ Great ] [ OK ]
[ Meh   ] [ Sick ]
```

Četiri dugmeta na inline tastaturi[^inline-keyboard]. Dodirnite jedno, poruka se ažurira na "Sačuvano", jutarnji izveštaj se šalje nekoliko sekundi kasnije. Ako ne dođe dodir pre jutarnjeg ograničenja (`MorningCapHour`, obično 11:00 po lokalnom vremenu), red se označava `expired`, izveštaj se ipak šalje sa jednom linijom meke napomene ("Danas nema jutarnjeg check-ina"), a dodir koji stigne kasnije tog dana se beleži kao `late_answered` samo za analitiku.

Oblik žice je Telegram callback. `callback_data`[^callback-data] je `checkin:<answer>:<YYYY-MM-DD>`. Najgori slučaj od 26 bajta, ispod Telegram-ovog limita od 64 bajta. Kada korisnik dodirne, Telegram POST-uje callback na `/api/telegram/webhook/<secret>`[^webhook] na serveru. Server validira tajni put, validira `X-Telegram-Bot-Api-Secret-Token` zaglavlje, traži zakupca po `chat_id` (tako da validan Telegram-potpisan callback usmeren na pogrešnog zakupca bude odbijen), parsira payload i zapisuje red.

Ceo funkcionalitet je nekoliko stotina linija u Go jeziku, jedna tabela, dve hook funkcije raspoređivača i jedan webhook handler.

## Zašto ova četiri dugmeta

Originalna ideja bila je skala od 1 do 5, na način na koji Whoop i Oura prikupljaju subjektivne unose. Odbacio sam je. Razlozi su isti kao i oni koje je deo 6 izložio za validaciju stresa, i oni se jednako odnose na bilo koju subjektivnu površinu, bez obzira na to za šta se podaci koriste u daljem toku:

- Kontinuirana skala poziva na potvrdu predrasude. "Danas sam imao rok, pa sam sigurno bio pod stresom, zapis 4." Diskretne kategorije bez implicitnog poređenja između "nizak" i "srednji-nizak" smanjuju iskušenje da se pronađe odgovor koji potvrđuje rezultat.
- Skale od 1 do 5 podrazumevano postavljaju "3" u zauzetim jutrima, a većina jutra je zauzeta. Tri od četiri diskretna dugmeta mogu se smestiti u jedan red na Telegram mobilnom, i nijedno od njih nije očigledno opcija "ne razmišljam".
- Dalji podaci idu u kategorije. "Bolest" je poseban znak, a ne 4 na skali. Akcija se razlikuje (potpis bolesti u delu 6, preporuka AI se okreće ka odmoru), i ne želite to izgubiti u pomeranju od 1 piksela na skali.

Četiri kategorije na koje sam došao približno odgovaraju: "iznad mog normalnog" (Odlično), "na moj normalan" (U redu), "ispod mog normalnog" (Mah), "ne osećam se dobro" (Bolest). Asimetrija tri dugmeta za dan koji je prilično normalan i jednog za bolest je namerna. Bolest je slučaj u kojem sistem najviše treba jasan signal koji ne može izvući samo iz fiziologije (podatak o temperaturi zgloba važi od oktobra 2025, RHR je zakašnjenjem, HRV je retka), i gde se ponašanje u daljem toku najviše menja. Davanje posebnog dugmeta je jeftinije nego da korisnik bira između "Mah" i "Bolest" na skali od 5 poena.

Naslovi su kratke engleske reči namerno izabrane. Telegram klijent prikazuje dugmad u unutrašnjoj tastaturi u uskom horizontalnom rasporedu, a duži prevodi bi se neugodno preklopili. Lokalizacija se odvija negde drugde (tekst poruke iznad dugmadi je potpuno lokalizovan), ali sama dugmad ostaju koncizna.

## Za šta odgovor nije namenjen

Tri eksplicitne neupotrebe, svaka od njih je bila iskušenje kojem sam morao da odolim:

**Odgovor ne podešava β u formuli stresa.** Rubrika dela 6 zahteva četiri objektivna kanala (HRV sledećeg jutra, RHR sledećeg jutra, arhitektura sna, stabilnost test-rezultat) i prijava se ne pretvara u peti. Dodavanje kanala sa samoprijavom bi ponovo otvorilo tačno petlju povratnih informacija za koju rubrika postoji da bi je zatvorila.

**Odgovor ne obučava ponovo podskore spremnosti.** Deo 4 je zatvorio Fazu 1 na naivnim osnovama jer linearni i stablo modeli nisu prešli unapred određeni prag. Dodavanje funkcije "korisnik je rekao meh danas" modelima je vrsta stvari koja *bi* podigla AUC, a taj podsticaj bi bio artefakt. Korisnikov dodir je visoko koreliran sa ulazima koje model već vidi (dodir "Meh" korelira sa jučerašnjim snom, koji model već čita). To bi bilo predviđanje samog sebe.

**Odgovor ne menja izračunate brojeve na kontrolnoj tabli.** Spremnost ostaje onakva kakvu je server izračunao. Prijava se pojavljuje kao zasebna potvrda u jednom redu na kontrolnoj tabli ("Vaš jutarnji odgovor: Meh"), postavljena pored brojeva, nikada ne mešajući se sa njima.

Svaka od ovih neupotreba je konkretan komad koda koji *ne* postoji. Red prijave u `subjective_checkins` je pročitan tačno na dva mesta u kodnoj bazi: scheduler jutarnjeg izveštaja (za ograničavanje slanja) i renderer kontrolne table (za štampanje potvrde u jednom redu). Ništa drugo.

## Šta bi odgovor trebalo da bude za

Tri namerne uloge, nijedna od kojih ne liči na "kalibraciju". Svaka je hipoteza da će narednih nekoliko nedelja rada ili podržati ili tiho opovrgnuti. Pišem ih ovde kao *dizajnersku nameru*, a ne kao rezultate:

**Ograničavanje jutarnjeg izveštaja.** Ovo je primarna hipotetička svrha. Jutarnji izveštaj se ne aktivira dok korisnik ne pritisne dugme ili dok kap ne prođe. Ulog je da ova jedina pravila obavi većinu posla u izgradnji navike: korisnik otvara Telegram ujutru, prvo vidi pitanje, pritisne, zatim vidi svoje brojeve. Čin odgovaranja postaje ulazna tačka. Brojevi stižu *nakon* male subjektivne obaveze, a ne pre toga. To invertsuje uobičajeni odnos "uređaj ti kaže kako se osećaš." Da li ta inverzija zaista usidruje naviku kod mene, ili sam samo naučio da svakog jutra automatski pritisnem "OK", ostaje otvoreno pitanje na koje je namenjena proizvodna serija da odgovori.

**Senzor pokrivenosti na kontrolnoj tabli.** Hero blok na `/` prikazuje linijski "Vaš jutarnji odgovor: …" kada postoji odgovor. Kada dan istekne a odgovor ne postoji, kontrolna tabla ne prikazuje ništa. Nije CTA "Tapnite da zabeležite!", već jednostavno odsustvo. Odsustvo je signal: redovi dana sa `expired` statusom pored dana sa `answered` statusom predstavljaju mapu pokrivenosti same navike, odvojenu od mapa pokrivenosti za san i HRV.

**Budući pregled narativa.** Deo 4 je označio skok strogosti događaja u 2022. kao "moguće klaster bolesti vredan ručne recenzije pre nego što se unese u obučene modele." Ta fraza je bila zamena za "nemam ništa za upoređenje." Sa logom za proveru koji se akumulira, za dve godine ću moći da pogledam bilo koji anomalni klaster i pitam: da li su ti dani označeni kao "bolestan"? Da li je pre njih postojao trajni "meh" period? To nije trening podaci. Nije na čemu model da trenira, ni formula da kalibriše. To je vrsta dokaza koja mi omogućava da odlučim da li je anomalni klaster bio fiziološki ili instrumentacioni, sa bar jednim nezavisnim kanalom koji nije video izlaz formule.

Treća tačka je razlog zašto `late_answered` postoji kao poseban status. Pritisak koji stigne sat vremena nakon kap nije deo primarnog skupa za validaciju. Previše dana je prošlo, odgovor više nije "pre jutarnjeg izveštaja"; već "u retrospektivi, nakon što sam video brojeve". Mešanje u `answered` bi dozvolilo da kašnjenje u odgovoru tiho kontaminira kasnije analize kohorti. Zato oba statusa postoje, kontrolna tabla može prikazati bilo koji ("Vaš jutarnji odgovor: …" / "Zabeleženo kasno: …"), a analitička upitivanja mogu odabrati koji skup žele.

## Državni stroj

Četiri stanja, sa eksplicitnim prelazima kodiranim u čistom Go pomoćnom programu koji postoji prvenstveno da bi politika bila auditabilna na jednom mestu:

```go
nextCheckinStatus(current, action, expiresAt, now)

// actions:
//   "tap"    : user pressed a button
//   "expire" : scheduler decided the cap has passed
```

- `prompted` → `answered` kada korisnik tapne pre `expires_at`
- `prompted` → `expired` kada scheduler pokrene `ExpireCheckin` nakon `expires_at`
- `prompted` → `late_answered` kada tap stigne nakon `expires_at`
- `expired` → `late_answered` kada tap na kraju stigne
- `answered` → `answered` na ponovni tap (idempotent[^idempotent], zatvoreni skup štiti od duplog brojanja)

{{< details summary="Prikaži `nextCheckinStatus` u celosti (Go, 22 reda)" >}}

```go
// nextCheckinStatus computes the target status for a row given its
// current state, the action applied, the row's expires_at, and the
// current wall clock. Pure function, exercised by tests without a
// DB so the policy stays explicit and trivially auditable.
func nextCheckinStatus(current, action string, expiresAt, now time.Time) (string, error) {
    switch action {
    case "tap":
        if current == CheckinStatusAnswered {
            return CheckinStatusAnswered, nil // idempotent re-tap
        }
        if now.Before(expiresAt) && current == CheckinStatusPrompted {
            return CheckinStatusAnswered, nil
        }
        // expired / prompted-past-cap / late_answered all collapse here
        return CheckinStatusLateAnswered, nil
    case "expire":
        if current != CheckinStatusPrompted {
            return "", errors.New("can only expire a prompted row")
        }
        if now.Before(expiresAt) {
            return "", errors.New("expires_at not reached yet")
        }
        return CheckinStatusExpired, nil
    }
    return "", fmt.Errorf("unknown action %q", action)
}
```

Dvanaestred. Celokupni državni stroj funkcije prijave. Svaki grana je jedan test slučaj u tabelom vođenom testu.

{{< /details >}}

`nextCheckinStatus` je kanonski dokument politike. To je čista funkcija (bez baze podataka, bez sata, bez Telegrama) i tabela vođeni test koji pokreće svaku tranziciju radi u milisekundama. Baza podataka `ExpireCheckin` i `SaveCheckinAnswer` ponovo kodiraju ista pravila u SQL-u sa `FOR UPDATE`[^for-update] zaključavanjem redova i uslovnim UPDATE-ovima, jer politika mora biti sprovedena atomskim kada se desi trka između isteka schedulera i korisničkog tap-a u istoj milisekundi.

Ta trka je vrsta stvari koje ne uhvatite u prvom PR-u. PR #121 je prošao otprilike šest rundi pregleda i ispravki pre nego što je usvojen. Redom: jaz u funkciji zastavice (kontrola ulaza je aktivirala kapiju ujutru čak i kada nije bilo konfigurisanog webhook tajne, pa bi korisnici bez podešavanja prijave čekali neograničeno na tap koji nikada ne bi stigao); trka u prvoj verziji `ExpireCheckin` između čitanja zatim ažuriranja sa dve izjave i dolaznog tap-a (složeno u jedan uslovni UPDATE u `7a50aa1`); zaboravljeni prikaz napomene za istekli dan u jutarnjem izveštaju (ključ i18n je dodat, ali nikada nije povezan sa putanjom kapije, `983125f`); zastareli slučaj povratnog poziva gde tap na jučerašnjem podsticaju može izmeniti jučerašnji red odgovora (odbijen pre čuvanja u `4e45212`); momenat neusklađenosti tajni gde je scheduler kapija pročitala izvor drugačiji od putanje registracije (`60e4a34`); i na kraju, delimični POST slučaj u endpoint-u administratorskih podešavanja koji bi mogao slučajno `deleteWebhook` za instalacije zasnovane na okruženju.

Šest rundi, na funkciji koja izgleda mala u shemi. Svaka runda je bila druga *vrsta* baga. Trka je bila o konkurentnosti, zastavica o integraciji pri pokretanju, napomena o isteku je ugovorna kopija proizvoda koja je lako promašiti jer živi u putanji kapije koja nije srećni put, povratni poziv o idempotentnosti, neusklađenost tajni o redosledu lazy-init, a delimični POST o API interfejsu. Ni jedan od njih nije uhvaćen jedinicnim testovima komponenti u izolaciji. Pojavili su se u pregledu koda na integraciji između komponenti.

## Bezbednosna strana webhook-a

Provera prijema je prva funkcija u ovom projektu koja prihvata dolazni HTTP od treće strane usluge (Telegram). Sve ostalo je odlazno: server vuče iz HealthKit-via-iOS-aplikacije, šalje Telegram poruke, upituje Gemini. Dolazni webhook-ovi imaju drugačiji model pretnji.

Četiri sloja validacije na povratnom pozivu:

1. **Tajna putanje.** URL webhook-a je `/api/telegram/webhook/<secret>`, gde je `<secret>` vrednost po-tenant-u koja se rotira nezavisno od tokena bota. Iscureli Telegram bot token ne daje napadaču pristup putanji webhook-a.
2. **Tajna zaglavlja.** `X-Telegram-Bot-Api-Secret-Token` se postavlja prilikom registracije webhook-a i validira pri svakom dolaznom zahtevu. Ovo je Telegram-ov sopstveni mehanizam protiv spoofinga.
3. **Pretraga `chat_id`.** Čak i važeći Telegram potpisani povratni poziv za pogrešan chat je odbijen. Handler prolazi kroz multi-tenant pool map tražeći tenant-a čija je konfiguracija `TELEGRAM_CHAT_ID` usklađena sa chat-om u povratnom pozivu. Nema podudaranja → odbijanje.
4. **Samo HTTPS pri pokretanju.** Server odbija da se pokrene ako URL webhook-a nije HTTPS. Telegram zahteva HTTPS za isporuku webhook-a u svakom slučaju, ali pogrešno konfigurisan deployment koji je pao na HTTP bi tiho izgubio svaki povratni poziv. Startni zaštitnik ističe problem pre nego što se prvi jutarnji podsetnik pokrene.

Kombinacija (1) i (3) je ona koja nosi teret. Tajna putanje zaustavlja opšteg napadača koji je iskopirao obrazac URL-a webhook-a. Pretraga `chat_id` zaustavlja napadača koji nekako zna putanju, ali ne zna koji tenant-ov `chat_id` odgovara kojoj putanji, i sprečava napadača koji kontroliše *bilo koji* Telegram nalog da se predstavlja kao bilo koji tenant na validnoj putanji.

Automatska registracija pri promeni tokena (PR #122) rešava operativni slučaj kada se token bota rotira. Server detektuje promenu, poziva Telegram-ov `setWebhook` sa novom tajnom, i ažurira registar. Neuspešna registracija se pojavljuje u administracionom UI kao obeležje u boji ("Webhook · failed · …") tako da tiha rotacija ne prekida tiho prijem.

## Telegram-prvo, po dizajnu sa prostorom za kontrolnu tablu

Pre bilo kakvog koda, dokument za brainstorm je uporedio tri ulazne tačke:

- **A. Telegram-prvo.** Jedan tap na mestu gde već stiže jutarnji izveštaj. Navika se formira na postojećoj površini obaveštenja.
- **B. Kontrolna tabla-prvo.** Nativni widget na hero-ju kontrolne table. Zahteva svakodnevno otvaranje kontrolne table, što ja ne radim pouzdano.
- **C. Hibridni MVP.** Oba, sa zajedničkim backend-om i jednim redom po (najmodavcu, datumu). Najbolji dugoročni oblik, najveći prvi PR.

Odluka iz brainstorma je bila "A za prvi komad, dizajniran tako da je C lakši sledeći." Šema to odražava. Primarni ključ na `subjective_checkins` je `(date, source)`, a ne samo `date`. Enum `source` trenutno ima jednu vrednost (`telegram`); budući `dashboard` izvor može koegzistirati na istom datumu bez prepisivanja Telegram odgovora. Čista pomoć za tranziciju je izvor-agnostička. Handler webhook-a ne pretpostavlja da je Telegram jedini proizvođač.

Razlog zašto hibrid nije u prvom PR-u je princip iz Dele 7: stvar je dozvoljeno da postoji čim može postojati korisno sama. Telegram put je koristan sam za sebe (navika, kapija, zapisnik, narativ). Put kontrolne table bi bio dodatak, a ne obaveza. Slanje oba u PR #1 značilo bi da se površina kontrolne table napiše pre nego što sloj skladišta ima bilo kakvu proizvodnu upotrebu da bi se osporila njegova pretpostavka.

## Putanja istekao-obilježene

Kada kap prođe bez odgovora, jutarnje izveštavanje ipak šalje. Korisnik i dalje ima pravo na svoje brojeve. Ali, izveštaj nosi jednostavnu napomenu, lokalizovanu prema `report_lang` korisnika:

> Danas nema jutarnjeg prijavljivanja. Dodirnite "Kako se osećaš?" u jučerašnjem podsticaju da biste zabeležili retrospektivno.

Napomena postoji iz dva razloga. Prvo, tišina ne bi trebalo da bude nevidljiva. Signal pokrivenosti na kontrolnoj tabli mora odražavati da danas nije kalibrisan za subjektivni kanal. Drugo, tišina ne bi trebalo da bude kazna: izveštaj i dalje stiže, brojevi su i dalje čitljivi, dan korisnika nije uzet kao taoca za dodir.

Ova odluka je istog oblika kao i kapije kvaliteta podataka u Delovima 5 i 6. Kada nedostaju podaci senzora, banka se ne prikazuje; kada je pokrivenost stresa nedovoljna, drain se vraća na v2.0; kada je prijavljivanje istekao, izveštaj šalje sa napomenom. Svaki slučaj ima svoj UI u degradiranom režimu koji iskreno priznaje jaz umesto da fabricira rezervnu opciju.

`render checkin_expired_note in morning report cap-path` je commit koji je ovo implementirao (`983125f`). Takođe je to commit koji me je naterao da zastanem i potvrdim sam sa sobom da tekst napomene nije urednički. Nije "Propustio si to!", nije "Seti se da se prijaviš sutra", već samo suštinska činjenica da danas nije kalibrisan i link nazad na podsticaj. Poenta je signal pokrivenosti, a ne podsticaj.

## Šta je dozvoljeno da se pita, šta nije

Jednostavan okvir koji je proizašao iz izgradnje ovoga: sistem je dozvoljeno da **pita** korisnika kako se oseća. Sistem nije dozvoljeno da **prikaže da je to pitanje promenilo bilo koji od njegovih drugih brojeva.** To su različite radnje sa različitim metodološkim posledicama.

Pitanje je UX površina. Ono osnažuje jutarnju naviku, proizvodi signal pokrivenosti, generiše trag revizije za budući pregled narativa. Pitanje je takođe oblik potvrde da korisnik ima percepcije koje senzori ne mogu u potpunosti da uhvate, da na danima kada formule kažu "spremnost 73, dobro si" korisnik i dalje može legitimno da tapne na "Bolestan".

Prikazivanje-da-li-je-pitanje-izmenilo-šta-šta je kalibracija. Kalibracija u odnosu na samoprijavu je zatvoreni petlja, deo 6, koji je proveo 2000 reči objašnjavajući kako izbegnuti. Sistem može da pita bez promene. Red za prijavu sedi pored brojeva dana u bazi podataka, nikada unutar njihove računarske obrade.

Iskušenje da se premoste te ("korisnik je rekao 'Bolestan', smanjimo današnju spremnost sa 73 na 50") je najveći skriveni poluga u ličnom sistemu zdravlja. Neću je povući. Brojevi koje prikazujem moraju biti brojevi koje su formule proizvele. Korisnikov tap je sopstveni nezavisni zapis. Ako se ne slažu, ta neslaganja su interesantni signali, i želim da ih ostavim vidljivim, a ne da ih prikrivam.

## Šta još uvek nije dokazano

Sve u ovom delu je dizajn i kod. Ništa od toga nije presuda.

Check-in je poslat dovoljno nedavno da nemam iskreno mišljenje o tome da li zaslužuje svoje mesto. Pet stvari su otvorene, i svaka je razlog zašto ovaj deo zapisnika o izgradnji nije zatvoren:

1. **Da li gating zaista osigurava naviku, ili ja autopilotiram kroz nju?** Jutro kada tapkam "OK" a da ne čitam pitanje nije ništa drugačije od jutra bez check-in-a uopšte, osim što sada postoji red u `subjective_checkins` koji tvrdi da je bio. Signal se tiho degradira. Nemam instrumentovan način da razlikujem refleksivne tapove od razmišljanih još uvek, i verovatno neću imati. Korisnik je jedini senzor za tu razliku.
2. **Da li iskreno tapkam na dane koji su važni?** Dugme Sick je ono sa najviše posledica (potpis bolesti, AI preporuke pivotiraju). Takođe je i dugme koje je najmanje verovatno da ću pritisnuti na marginalni dan kada nisam siguran. Ako ga nedovoljno koristim, signal pokrivenosti je gori od ničega. To implicira "nije bolestan" kada je istina "neodređeno".
3. **Da li drži dizajn sa četiri kategorije?** Plausibilno je da ću u praksi koristiti samo dva od četiri dugmeta, u kom slučaju je diskretna skala uglavnom dekorativna. Još gore, plausibilno je da "OK" pojede "Meh" jer tapkanje "Meh" deluje samosažaljivo na normalno-nizak dan. Asimetrija za koju sam dizajnirao može se srušiti na pogrešnu stranu.
4. **Da li je pool sa kasno odgovorima zaista koristan?** Dodao sam stanje `late_answered` jer mešanje post-hoc tapova u validacioni pool je bilo očigledno pogrešno. Da li pool sa kasno odgovorima ima *svoju* analitičku svrhu, ili je samo malo ljubaznija verzija "izgubljeno", biće potrebno meseci akumulacije da se utvrdi.
5. **Da li je tvrdnja o narativnom pregledu stvarna?** "Za dve godine ću moći da se osvrnem na klastere anomalija i pitam da li su se poklapali sa 'bolesnim' tapovima" pretpostavlja da će tapovi biti čist zapis. Ako su odgovori na (1)-(3) loši, zapis je kompromitovan i argument za buduću arheologiju pada u vodu.

Iskrena odluka je da nastaviš sa posmatranjem još jedan kvartal, a zatim postavi ista pitanja sa podacima umesto pretpostavki. Šema i četiri stanja su namerno postavljeni tako da se odgovori mogu proveriti bez daljih izmena koda. `status`, `answer`, `prompted_at` i `answered_at` nose dovoljno informacija za računanje latencije odgovora, distribucije po dugmetu i pokrivenosti tokom vremena.

Ako podaci kažu "check-in je uglavnom šum", pravi potez je da ga ukloniš, a ne da pregovaraš o metodologiji dok ne postane koristan. Odbijanje Parta 6 da prilagodi β na slab signal važi i ovde: funkcija mora da pređe svoju sopstvenu granicu pre nego što zasluži da ostane u sistemu. Privatno imam zadatak da ovo ponovo razmotrim na jesen.

## Prava lekcija

Ovo je bila prva funkcija u zapisniku izgradnje gde pitanje arhitekture nije bilo "šta formula treba da računa" već "šta korisnik treba da bude u mogućnosti da kaže". Oba pitanja su stvarna i oba imaju pažljivo odgovore. To su različita pitanja. I za razliku od ostalih u ovoj seriji, odgovor na ovo još uvek se posmatra. Dizajn postoji, kod radi, podaci za proizvodnju tek počinju da se akumuliraju.

Prvi članak je bio o poverenju u podatke. Drugi je bio o poverenju u kolone. Treći je bio o poverenju u izvor svake kolone. Četvrti je bio o poverenju u cilj. Peti je bio o poverenju u tišinu formule. Šesti je bio o poverenju u presudu. Sedmi je bio o poverenju u granicu između servera i klijenta. Ovaj je o poverenju u *pitanje*. Biti jasan o tome šta sistem sme da pita korisnika, šta je odgovor i zašto, i biti iskren da odgovor na pitanje "da li je pitanje samo vredno postavljanja" još uvek nije stigao.

Zapisnik izgradnje se ovde približava trenutku. Pet pod-ocena, banka, zastavice, validacioni rubrik, tanak iOS klijent i jutarnja provera nisu završeni. Oni su sistem koji će proizvoditi više podataka, otkrivati više anomalija i forsirati više redizajna. Provera posebno je na ivici te liste: najnoviji deo, najmanje dokazan, i najverovatnije da bude na probnom roku kada ga ponovo pogledam za nekoliko meseci. Cilj pisanja ove serije nije bio da se odredi odredište. Bio je da se prikaže redosled u kojem je sistem prestao da bude lep grafikon i počeo da bude nešto u šta verujem da mogu da pročitam prvi ujutru, i da budem jasan o tome koje delove verujem jer su ih zaslužili i koje delove još uvek testiram.

[^inline-keyboard]: Prilog poruci na Telegramu: mreža tastera koje možete dodirnuti, prikazana direktno ispod sadržaja poruke. Kada korisnik dodirne jedan, Telegram šalje POST zahtev na webhook bota sa podacima koji identifikuju koji taster je pritisnut i na kojoj poruci. Za razliku od "odgovarajuće tastature" (koja zamenjuje tastaturu korisnika); inline tastature ostaju povezane sa određenom porukom.
[^callback-data]: Neprozirni niz koji Telegram bot pridružuje svakom dugmetu inline tastature. Kada korisnik dodirne dugme, ovaj niz je ono što Telegram šalje nazad na webhook bota. Ograničeno na 64 bajta po dugmetu. Obično kodira "koju radnju i koji kontekst"; ovde je `checkin:<answer>:<date>` dovoljno za identifikaciju koji je dugme pritisnuto i kojem danu pripada prompt.
[^webhook]: Šablon u kojem server registruje HTTPS URL kod spoljnje usluge i ta usluga šalje POST zahtev na taj URL kad god se dogodi događaj. Obrnuto od periodičnog proveravanja: server je obavešten kada se nešto dogodi, umesto da se stalno pita. Za Telegram botove, alternativa je "dugo proveravanje" (klijent bota pita Telegram za ažuriranja u petlji). Webhook-ovi su jeftiniji i imaju nižu latenciju, ali zahtevaju da server ima javni HTTPS krajnik.
[^idempotent]: Svojstvo operacije: njena primena jednom daje isti rezultat kao i njena primena bilo koji broj puta. `UPDATE foo SET status='X' WHERE status='X'` je idempotentno (ne menja stanje pri drugoj primeni). `UPDATE foo SET counter=counter+1` nije. Ključno za sigurnu logiku ponovnog pokušaja u distribuiranim sistemima, jer mreža može dostaviti isti zahtev dva puta.
[^for-update]: Klauza Postgres na `SELECT` koja uzima zapisni blok na nivou reda za svaki vraćeni red tokom trajanja transakcije. Druge transakcije koje pokušaju da ažuriraju iste redove blokiraju se dok prva transakcija ne potvrdi ili ne vrati. Standardni alat za „pročitaj ovaj red i zatim ga ažuriraj bez da se bilo ko drugi meša“. Bez toga, dve istovremene transakcije mogle bi svaka da pročita isti status `prompted` i obe ga promene, što dovodi do neusaglašenog stanja.
