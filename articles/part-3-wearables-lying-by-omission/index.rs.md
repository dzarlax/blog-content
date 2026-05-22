---
title: "Kontrolna tabla zdravlja, Deo 3: Moji nosivi uređaji su lagali izostavljanjem"
description: "Deo 3 mog dnevnika izgradnje Mojeg zdravstvenog kontrolnog panela: kako se tri uređaja iste noći ne slažu u vezi sa onim što su merili, zašto je kolona pod nazivom `sleep_core` godinama bila laž, i mali skup pravila koja odlučuju koji izvor sistem veruje svake noći."
date: 2026-05-18
lastmod: "2026-05-21"
draft: true
tags: ["build-logs", "pet-projects", "systems-automation"]
series: "health-dashboard"
series_part: 3
cover: ""
toc: true
---

Nakon Časa 2, sloj za unos deluje čisto. Server prihvata payload-ove, nativni iOS klijent sarađuje sa Health Auto Export, šema zna za spavanje po-segmentima, kontrolna tabla prikazuje pet faza spavanja. Izgleda da je završeno. Nije.

Sledeća klasa problema postala je vidljiva tek kada su podaci tehnički bili tačni. Svake noći imam **tri uređaja** koji mogu da kažu nešto o mom snu: Apple Watch na mojoj ruci, RingConn[^ringconn] na prstu, i iPhone pored kreveta koji koristi Apple-ovu procenu Sleep Schedule. Svaki od njih zna nešto što ostali ne znaju. Nijedan od njih se ne slaže oko toga šta su merili.

Ovaj deo je o usklađivanju: malom skupu pravila koja odlučuju izvor za svaku noć, i zašto je kolona sa sasvim razumnim imenom lagala godinama pre nego što je iko primetio.

## Tri izvora, ukratko

Svaki uređaj odgovara na malo drugačije pitanje sa malo drugačijim vokabularom:

| Uređaj | Šta izveštava o snu | Šta ne izveštava |
|---|---|---|
| Apple Watch S7+ | faze po segmentima: duboki, REM, jezgro, budan | budi se ako nije nosen; propušta dremke ispod ~15 min |
| RingConn | ukupno vreme spavanja + nekoliko sažetih polja | nema razlaganja po fazama; izveštava o dnevnom sažetku u ponoć |
| iPhone (Raspored spavanja) | procenjeni vreme za odlazak na spavanje / buđenje | nema stvarnih podataka sa senzora; samo zaključci iz ekrana / pokreta |

Srčani ritam je sličan. Apple Watch i RingConn uzorkuju HR tokom celog dana, ali sa različitim ritmom i različitim post-procesiranjem. HRV[^hrv] je najgori slučaj: Apple meri ga događajem (Breathe sesije, posle vežbe, povremeno noću); RingConn ga računa kontinuirano tokom sna koristeći svoju vlastitu RMSSD[^rmssd] metodologiju. Ova dva nisu isti broj sa greškom merenja. Oni su različiti fiziološki sažeci.

Problem nije u tome što je neki od ovih pogrešan. Problem je što baza podataka ima kolone nazvane `sleep_core`, `sleep_total`, `hrv_avg`, i te kolone tiho mešaju izlaze sa uređaja koji podrazumevano znače različite stvari istom rečju.

## Stupac koji je ležao

Pre-v2.3, mapiranje spavanja na iOS-u u `health-sync` bilo je tri vrednosti HealthKit u jednom imenu žice:

```swift
case .asleepCore, .asleepUnspecified, .asleep:  return "sleep_core"
```

To izgleda bezazleno. Na Apple Watch-u sa praćenjem faza, šalje prave "jezgre spavanja" u minutima (Apple-ov heuristički metod za lagano non-REM spavanje). Na RingConn-u šalje grubu "samo zaspao" vremensku traku bez ikakvih informacija o fazama. Na starijim firmverima Apple Watch-a koji nikada nisu naučili faze, isto. **Sve tri su završile u istoj `sleep_core` koloni.**

Grafikon na kontrolnoj tabli koji prikazuje slojeve faza prikazivao ih je sve kao "Jezgra". Dnevni agregator ih je sabrao u `daily_scores.sleep_core_hours`. Rejting spremnosti (onaj o kojem je Part 1 bio) je taj zbir koristio kao ulaz za efikasnost spavanja. Za izvore bez praćenja faza, to je značilo nešto poput "imao si 7,5 sati jezgrastog spavanja", rečenicu koja nikada nije odgovarala nijednom merenju. Izvor je rekao *zaspan*, tačka. Sistem je izmislio fazu.

Ovo je ono što u praksi znači "laganje putem izostavljanja". Podaci su tehnički bili prisutni i tehnički tačni s obzirom na ono što je mereno. Laž je bila u naslovu kolone: `sleep_core` je imao dva značenja u zavisnosti od uređaja koji je uneo red, i ni šema ni grafikon nisu imali način da kažu koje je u efektu.

Rešenje je bilo stručno malo i metodološki veliko: uvesti petu faznu metriku, `sleep_unspecified`, i zahtevati od iOS klijenta da pregleda sesiju HealthKit pre emitovanja. Mapiranje je postalo:

```swift
case .asleepCore:                          return "sleep_core"          // stages present, real measurement
case .asleepUnspecified, .asleep:          return "sleep_unspecified"   // coarse "just asleep", no stages
```

Nakon implementacije (Part 2 pokriva wire-kontrakt i migraciju), noći koje su bile samo za RingConn ili samo za iPhone prestale su da se pojavljuju u `sleep_core` i počele su da se pojavljuju u `sleep_unspecified`. Kontrolna tabla je dodala peti sloj faza između REM i budnog sa alatkom "Nema detalja po fazama iz ovog izvora". Čitalac sada može da vidi kada je noć merena po fazama i kada je samo evidentirana satom.

![Grafikon slojeva spavanja sa pet slojeva: duboko, jezgra, REM, neodređeno, budno](sleep-stages-five-bands.png)
*Grafikon od pet slojeva faza nakon rollout-a sleep_unspecified. Sivi-plavi sloj između REM i budnog je kategorija "nema detalja po fazama iz ovog izvora" koja je nekada tiho završavala u 'jezgra'.*

## Pet paralelne SQL kopije koje su se odvojile

Jednom kada dve izvora mogu opisati istu noć, serveru je potrebno pravilo za koji od njih da veruje po metrikama. Prva verzija tog pravila bila je SQL fragment ugrađen unutar upita koji je proizveo `daily_scores`. Drugi poziv je kopirao taj fragment. Treći je kopirao drugu kopiju. Do PR #10 postojalo je **pet paralelnih kopija** SQL-a za cross-validaciju sna, od kojih je svaka živela pored svog upita.

Počeli su identično i odvojili se tokom sledećeg meseca. Svaki PR koji je dotakao slučaj sa ivicom sna ispravio je *jednu* kopiju. Ostale četiri su zadržale staru logiku. Određena noć je mogla proći kroz različita pravila u zavisnosti od toga iz kojeg čitaoca je upit došao: dnevni zbir, grafikon, brief payload, razlaganje po izvoru, eksport.

Pravilo za usklađivanje samo nije komplikovano. Preferirajte Apple Watch nad RingConn, uzmite izvor sa granularnijim fazama, ali zahtevajte minimalni ukupni san pre nego što poverujete u izbor jednog izvora. Tačno pravilo, u obliku koji je preživeo nakon deduplikacije u jedan pomoćni `sleepCrossValidationPickExpr`:

> Ako dva izvora oba prijave san za istu noć i njihovi ukupni brojevi odstupaju za više od 1.4×, uzmite **najmanji** (duža je verovatno dvostruko prebrojana). Ako ni jedan nije, preferirajte Apple Watch kada njegov ukupan broj prelazi 1 sat (filtrira lažne polučasovne blipse); u suprotnom se vratite na RingConn.

Pravilo minimalnog uzimanja kada postoji odstupanje zvuči unazad dok ne vidite šta hvata. RingConn povremeno emituje 0.x-satni "uspani" dnevni sažetak u ponoć (skraćenica iz njegovog sinhronizacijskog procesa, a ne mera). Bez granice od 1 sata, ta skraćenica plus Apple Watch noć od 7 sati zadovoljila bi uslov "MAX > MIN × 1.4" i kontrolna tabla bi ponosno prikazala broj u 0.x sati kao noćni san. Granica od 1 sata dodata je nakon što je baš ta greška isporučena u produkciju.

Sada postoje tri poziva za pravilo:

- `sleepCrossValidationPickExpr(valCol)`: value-twin, koristi se u čitačkim putevima (`metricDataDayFromHourly`, `metricDataRaw`, `briefing.go::fetch`)
- `sleepCrossValidationPickSourceExpr(table, valCol)`: source-twin, koristi se u `upsertDailyForDate` za odabir JEDNOG izvora po noći tako da svih pet sleep_* faza dolazi sa istog uređaja
- `buildDailySleepBlock`: višednevna verzija za popunjavanje unazad, ugrađena jer oblik GROUP BY ne odgovara pretpostavci pomoćnog tabele sa ravnom strukturom

Pragovi (1.0h podnožje, 1.4× odstupanje) i konstante prioriteta izvora dokumentovani su kao nosivi u komentaru unutar `buildDailySleepBlock`. Svaka promena mora biti implementirana na sva tri mesta. Deduplikacija je bila rešenje. Ranije odvajanje bilo je lekcija.

## Vrata svega ili ničega

Izbor izvora je neophodan, ali nije dovoljan. Kada odaberete izvor za noć, morate se obavezati na njegov potpuni raspored stanja. U suprotnom, dobićete red u kojem `sleep_deep` dolazi od Apple Watch-a, a `sleep_core` od RingConn-a, i ukupni rezultati neće se poklapati sa bilo čim što se ikada dogodilo.

`upsertDailyForDate` to sprovodi pomoću vrata `sleep_picked_complete`: odabrani izvor mora doprineti svim pet metrics za san (*sleep_*) (ili, za grube izvore, `sleep_total + sleep_unspecified`), ili red će biti sačuvan u svom prethodnom stanju. Ili potpuna promena ili nikakva.

Vrata imaju drugu granu za izvore koji su samo grubi. Bez nje, noć sa više izvora gde MIN-izbor pada na uređaj koji prijavljuje samo `sleep_unspecified`, pala bi na NULL zapise, a prethodna fazirana noć bi opstala kao "istina": pogrešna, ali nevidljiva. Obje grane se održavaju u sinkronizaciji između `upsertDailyForDate` i `buildDailySleepBlock`.

Postoji poznat slučaj gde je ovo namerno konzervativno. Ako budući izvor ikada emitira **samo** `sleep_total` (bez faza, bez `sleep_unspecified`), vrata će se zatvoriti i prethodni red `daily_scores` će biti sačuvan. Doprinos novog izvora će biti tiho odbačen za tu noć. Ovo je dizajnirano tako: prihvatanje izbora sa jednim metric-om bi omogućilo neispravnom trećem licu da obriše pravu faziranu noć tako što će upisati samo `sleep_total`. Podrazumevani podaci ne mogu dostići ovaj ugao; klijent iOS verzije 2.3 uvek parira `sleep_total` sa `sleep_unspecified` za grube izvore, a uvoznik Apple Health XML mapira i `AsleepUnspecified` i običan `Asleep` na `sleep_unspecified`. Ako budući izvor nametne ovaj slučaj, rešenje je da se ažurira izvorišće emitera, a ne da se olabavi vrata.

## Tri sloja kvaliteta oko svega ovoga

Izbor izvora rukovodi se "koji uređaj da veruje". Druga polovina usklađivanja je "šta da se radi sa vrednostima koje nijedan uređaj ne bi trebalo da meri." To je pipeline za validaciju kvaliteta, sa tri sloja koji rade nezavisno od toga koji je izvor proizveo red:

```text
Layer 1 (ingest):   filterImpossible drops out-of-range values
Layer 2 (schema):   quality column flags 'ok' / 'impossible' / 'suspect'
Layer 3 (daily):    z-score sweep marks autonomic outliers as 'suspect'
```

**Sloj 1**, strogo nemoguće odbacivanje pri unosu. `internal/health/quality.go` definiše fiziološke opsege po metrikama: HRV 4–300ms, RHR[^rhr] 28–150 bpm, SpO2[^spo2] 70–100%, temperatura zgloba unutar ±5°C od osnovne vrednosti, i tako dalje. `internal/handler/health.go::filterImpossible` odbacuje van-opsežne tačke pre umetanja sa ograničenim logovanjem. Metrike bez konfigurisanog opsega prolaze nevalidirane. Ovo je najjeftiniji prolaz i hvata najglasnije kvarove senzora, vrstu koja bi inače srušila grafikon.

**Sloj 2**, `quality` kolona na `metric_points`. `TEXT NOT NULL DEFAULT 'ok'`. Vrednosti: `ok`, `impossible`, `suspect`. Delimični indeks pokriva vrući put `WHERE quality='ok'`. Osnovni očitaji filtera se preusmeravaju na `ok` kako anomalije ne bi zagađivale klizni osnovni nivo na kojem se oslanja detekcija anomalija. `ScoreVersion` je povećan kada je ovaj filter povezan, jer je stari keširani `daily_scores` izračunat pod drugačijim pravilima poverenja.

**Sloj 3**, soft z-score[^z-score] provera. `internal/storage/quality_audit.go::MarkSuspectPoints` vrši z-score po metrikama u odnosu na 30-dnevni klizni lični osnovni nivo. Vrednosti iznad 3σ se označavaju `suspect`. Ključno, **samo autonomne metrike učestvuju**: HRV, RHR, SpO2, respiratorna frekvencija, temperatura zgloba, VO2[^vo2max], telesna masa. Ponašajne metrike (koraci, kalorije, minuti vežbanja) su izričito isključene. Njihova bimodalna distribucija odmor/aktivnost bi učinila z-scoreove bučnim i označila svako vikend planinarenje kao anomaliju.

Provera sloja 3 se vrši svake noći po najmu na 03:00 lokalno vreme. U trenutnoj produkcijskoj tabeli to je 15 redova od 4,7 miliona označenih kao `suspect` tokom istorije projekta. Primeri: `respiratory_rate=34.5` od 2026-05-02, `heart_rate_variability=186.22012` od 2026-05-10. Svaki je dovoljno uverljiv da ne bude nasumično obrisan, dovoljno neobičan da ne bude ubačen u osnovne nivoe bez pregleda.

## Kratka lista pravila koja su preživela

Niz pravila za usklađivanje pojavio se tokom iteracija, i ovo su ona koja zaista nose teret u trenutnom sistemu. Svako od njih postoji zato što je njegovo uklanjanje izazvalo specifičnu grešku:

- Keep `sleep_unspecified` odvojiti od staged sleep. (Uklanjanje ovog je originalna laž iz nekoliko odeljaka ranije.)
- Preferirati Apple Watch nad iPhone-om nad ostalim izvorima kada su oba prisutna i kada fiziologija to podržava. (Uklanjanje ovoga omogućava da RingConn-ov polubrižni rezime u ponoć pobedi na noćima sa više izvora.)
- Deduplicirati prikaze grafikona drugačije od dnevnog bodovanja. (Grafikoni mogu prikazivati preklapajuće opsege iz više izvora; dnevni rezultat mora biti posvećen jednom da bi se izbeglo duplo brojanje.)
- Sačuvati prethodni `daily_scores` red umesto da malformirani izvor sa jednim merilom obriše noć sa staged podacima. (Gata sve ili ništa iznad.)
- Pokrenuti soft z-score pretraživanje samo na autonomnim merilima. (Uključivanje ponašajnih merila izazvalo je klaster anomalija "vikend ratnika" koji je označio polovinu korisnikovih šetnji.)
- Filtrirati baseline čitanja na `quality='ok'`. (Bez ovoga, `impossible` vrednost označena u Layer 1 i dalje može hraniti baseline koji Layer 3 koristi za detekciju anomalija.)

To je oblik celog problema "laganja putem izostavljanja". Ni jedno od pojedinačnih pravila nije pametno. Pametan deo (deo koji je zahtevao više regresija da bi se naučio) je da usklađivanje mora biti **izričito i na jednom mestu**. Pet paralelnih SQL kopija ne ostaju konzistentne. Kolona sheme sa dva značenja ne ostaje iskrena. Z-score pretraživanje koje ne razlikuje autonomne od ponašajnih merila će tiho sakriti jedan signal ispod drugog.

## Stvarna lekcija

Podaci o zdravlju potrošača nisu skup podataka. To je pregovor između uređaja koji se ne slažu oko toga šta su merili. Ponekad se ne slažu zato što su senzori različiti. Ponekad se ne slažu zato što je firmware bio drugačiji u vreme merenja. Ponekad se ne slažu zato što je jedan uređaj bio na punjaču, a drugi izmislio dnevni sažetak u ponoć. Zadatak sistema nije da "spoji" izvore. Zadatak sistema je da **odluči kojem verovati svake noći, prema eksplicitnom pravilu, i da prizna kada to pravilo ne daje odgovor**.

Prethodni članak je bio o poverenju u kolone: imena metrika se poklapaju sa onim što sloj za skladištenje misli da znače. Ovaj je o poverenju u **izvor** iza svake kolone svake noći. Isti podaci, tri uređaja, jedno pravilo po metrikama, i kolona kvaliteta koja označava ostalo.

Sledeći članak nastavlja ono što postaje moguće kada je usklađivanje čvrsto. Sa jednim izvorom svake noći i eksplicitnom nevaljanošću za dane koje nije moguće uskladiti, konačno možete da pitate: da li je ovaj rezultat prognozirajući? Ili smo samo opisivali juče i zvali to sutra?

[^ringconn]: Pametni prsten (Kina, 2023+) koji kontinuirano meri HR, HRV, nivo kiseonika u krvi, temperaturu kože i faze sna. Jeftiniji i energetski efikasniji od Apple Watch-a, ali sa sopstvenom metodologijom merenja koja se ne slaže uvek sa Apple-ovom. Izveštava podatke putem Apple HealthKit-a, što je razlog zašto završava u istom toku podataka kao i merenja sa Apple Watch-a.
[^hrv]: Varijabilnost srčanog ritma. Fluktuacije na nivou milisekundi u intervalima između uzastopnih otkucaja srca. Paradoksalno, *više* varijabilnosti je bolje: stabilan metronomski srčani ritam ukazuje na dominaciju simpatičkog nervnog sistema (stres, bolest, umor), dok srce koje slobodno menja tempo ukazuje na parasimpatičku oporavak.
[^rmssd]: Koreni srednja kvadratna razlika uzastopnih razlika. Metrika HRV u vremenskom domenu: uzmite uzastopne R-R intervale (vreme između otkucaja), izračunajte njihove razlike, kvadrirajte ih, izračunajte prosek i uzmite kvadratni koren. Stabilno na kratkim snimcima (5 minuta je dovoljno) i standard kod potrošačkih uređaja za nošenje. RingConn koristi RMSSD; Apple Watch prikazuje blisko povezani SDNN.
[^rhr]: Osobni broj otkucaja srca u mirovanju. Broj otkucaja srca izmeren tokom mirovanja, idealno tokom poslednjih sati noćnog sna. Postepeni porast tokom dana je klasičan signal bolesti ili preopterećenja.
[^spo2]: Zasićenje krvi kiseonikom. Procenat hemoglobina koji nosi kiseonik, mereno optički kroz kožu. Zdrave vrednosti u mirovanju kreću se u opsegu od 95–100%.
[^vo2max]: Maksimalna stopa potrošnje kiseonika tokom vrhunca vežbanja. Apple Watch procenjuje to na osnovu trajektorija srčanog ritma tokom hodanja i trčanja, a ne direktnim merenjem.
[^z-score]: Broj standardnih devijacija od kojih se vrednost nalazi od osnovne sredine. Z-ocena od 2 znači "dva puta udaljenije od proseka nego što je uobičajena dnevna varijacija." Prag od 3σ u Sloju 3 odgovara vrednostima koje su dalje od osnovne sredine od 99,7% istorijskih opažanja.
