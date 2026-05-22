---
title: "Kontrolna tabla zdravlja, Deo 5: Problem sa bankom energije"
description: "Deo 5 mog dnevnika izgradnje Mojeg zdravstvenog kontrolnog panela: kako je dnevni skor energije koji je na papiru funkcionisao, pao kada je drugi korisnik pristupio sistemu, zašto se redizajn oslanja na 14-dnevnu konvergentnu mapu, i šta znači 'graduisano poverenje' kada sat otkače sa ruke."
date: 2026-05-18
lastmod: "2026-05-22"
draft: true
tags: ["build-logs", "pet-projects", "systems-automation"]
series: "health-dashboard"
series_part: 5
cover: ""
toc: true
---

U delu 4, revizija je poništila formulu za spremnost i iznela paralelnu nalaz: EnergyBank v1 je bio pogrešno potpisan u odnosu na HRV[^hrv] (r=−0.149) sledećeg dana i RHR[^rhr] (r=+0.212) sledećeg dana tokom 387 uparenih dana.

Pogrešno potpisan je snažna tvrdnja. To znači da je koncept netaknut, ali je cilj pogrešno definisan: ono što je v1 merio verovatno je *produktivni napor*, a ne *nedostatak oporavka*. Dva se koreliraju na mnogim danima i razilaze se tačno na danima koji su važni, poput mirnog, ali anksioznog dana, bolesti, ili kada je sat uklonjen sa zgloba.

Ovaj deo se odnosi na redizajn koji je proizašao iz tog nalaza. Tehnički centar je mali: stanje mašine, konverziona funkcija, i skup stanja poverenja. Zanimljiv deo je šta svako od njih postoji da bi sprečilo.

## Moment koji je pokrenuo redizajn

Prvi konkretan artefakt bio je snimak ekrana moje sopstvene kontrolne table. Ujutru 2026-05-12, hero blok je prikazivao traku na 59%, a direktno ispod nje, tekst "Ostalo je samo 25% kapaciteta nakon današnjeg opterećenja, održavajte intenzitet laganim." Dva broja nisu odgovarala jer su poticali iz dve različite formule. Traka je već bila na verziji 2, dok je tekst još uvek bio na verziji 1.

Ovo je bio polu-prelazni režim koji sam namerno isporučio. Brojevi verzije 2 i sparkline prikazani u hero bloku; verdict pragovi verzije 1 (`rest` / `active_recovery` / `moderate` / `push_hard`) i tekst koji ih objašnjava ostali su aktivni jer su pragovi verzije 1 imali pravu kalibraciju u produkciji, dok pragovi verzije 2 još nisu. Plan je bio da verzija 2 akumulira sedam dana distribucije i da se recalibriše.

Posle pet dana, proverio sam osnovne brojeve:

| datum | v2 jutarnji kapacitet | v2 EOD bank | v1 kapacitet | v1 verdict |
|---|---|---|---|---|
| 05-08 | 37 (bootstrap) | 27 | 83 | rest |
| 05-09 | 77 | 36 | 92 | rest |
| 05-10 | 80 | 48 | 94 | rest |
| 05-11 | 79 | 31 | 85 | rest |
| 05-12 | 80 | 59 | 83 | rest |

Verdikt verzije 1 bio je `rest` svaki dan, jer je `current = readiness − allostatic_drain` verzije 1 proizvodio ≤25 gotovo svakog dana za nekoga sa umereno aktivnim navikama. Preporuka formule bila je identična bez obzira na unos. Jutarnji kapacitet verzije 2 kretao se od 37 do 80; EOD bank verzije 2 od 27 do 59. Postojali su pravi signali u koloni v2. Kolona v1 govorila je "rest" na način na koji je pokvaren sat tačan dva puta dnevno.

Polu-prelazni plan je implicitno pretpostavljao da je v1 validna osnova na koju ću kalibrisati v2 *protiv*. Podaci su pokazali da je v1 degenerisan. Plan čekanja sedam dana promenio se u *popunjavanje v2 na osnovu istorijskih podataka i dozvoljavanje istoriji da kalibriše pragove*. Otprilike 630 EOD tačaka od 2024-07 do 2026-05, dovoljno za iskreno postavljanje bendova.

Taj popunjavanje postalo je `cmd/energy_backfill`. Takođe, to je bio trenutak kada je počela priča o višetenant sistemu, jer je jednom kada je v2 morao da radi na retrospektivnim podacima, "radi na mom laptopu" prestalo biti dovoljno.

## Šta je v1 radio

`internal/health/energy.go` (datoteka v1, još u repozitorijumu) računa dnevni snimak:

```text
drain   = strain · (1 + 0.5 · stress / 100)
restore = sleep_quality_units
bank    = clamp(restore − drain, 0, 100)
```

Stres je *množitelj* na napor. Dan sa niskim aktivnim kalorijama, skaliranim bilo kojim faktorom stresa, ostaje mali. Miran, sedeći, autonomno opterećujući dan, poput onog kada sam šetao psa kao i obično, ali je imao alergijsku epizodu i ceo dan sam brinuo o njemu, proizvodi gotovo nultu potrošnju jer je množioc množio gotovo nultu osnovu. Banka se ne pomera. Grafik kaže "svjež", telo se ne slaže.

Drugi problem v1 bio je strukturni: banka se resetuje svakog dana. Ostatak od juče ne prenosi se u danas. Trodnevni niz lošeg sna ne povlači progresivno početnu tačku ujutru naniže; svaki dan je nezavisni snimak. To je pogrešno za stvar koja treba da uhvati trajni oporavak.

Brojevi revizije su učinili metodološki problem konkretnim. r=−0.149 u odnosu na HRV sledećeg jutra nije "slab signal u očekivanom pravcu". To je signal koji ukazuje na pogrešnu stranu. Formula je hvatao nešto stvarno, ali ono što je hvatao (visokoaktivni produktivni dani troše više) ne predviđa autonomni oporavak (koji zavisi od drugačijeg skupa faktora).

## Redizajn u jednoj jednačini

EnergyBank v2 je mašina stanja:

```text
bank[t] = bank[t−1] + restore(t−1 → t) − drain(t−1 → t)
```

Ista ideja kao Garmin Body Battery, sa dva mišljenja o tome kako to uraditi:

1. **Nema dnevnog resetovanja.** Banka prenosi preko dana. Loš noć povlači početnu tačku ujutru naniže. Dobra noć dopunjava prema plafonu, ali nikada ne drži na njemu.
2. **Iscrpljenost je aditivna, a ne multiplikativna.** `drain(Δt) = α · active_energy_kcal + β · sustained_hr_load`. Samo kalorije pokrivaju većinu dana. `β · sustained_hr_load` termin hvata stresne sedentarne dane koje kalorije propuštaju. Šalje se na `β = 0` i postaje nenultno samo po korisniku kada prođe validacioni rubrik (Teritorija Part 6).

Tri svojstva proističu iz asimptotskog oporavka koji je bio dovoljno važan da se dizajnira oko njih:

**Višednevni deficit sna se akumulira.** Restore je `capacity_today = bank_yesterday + (100 − bank_yesterday) · sleep_quality`. Što je bliže potpunosti, to je manja doza. Jedna loša noć (5.4h, 9. april u validacionom skupu podataka) drži banku ograničenom na 73/100 sledeće jutro, čak i nakon normalnog sna od 7.1h koji sledi.

**Kapacitet nikada ne drži plafon.** Tokom 31 simuliranog dana, aditivna varijanta je držala na 100 u 28 slučajeva. Asimptotska varijanta je držala nulu puta. Donji kraj banke takođe dobija pravi raspon (p10 od 17 u poređenju sa 35 u aditivnom obliku), tako da grafikon zapravo sadrži informacije.

**`structure_factor` samo kažnjava, nikada ne nagrađuje.** Asimptota pruža gornju granicu. Bonus težine bi samo jurile plafon koji već postoji. Faktor ostaje u `[0.5, 1.0]`.

## Problem bootstrap i kontrakcijsko mapiranje

Formula sa stanjem ima pitanje hladnog starta: gde počinje banka kada nema juče?

Dosadni odgovor je da se sačuva seme. Dosadni odgovori u ovom tipu sistema obično postaju dugoročne obaveze. Svaki skok verzije formule, svaka migracija, svako "izmenili smo kako se računa sleep_quality" postaje razgovor o tome kako koja seme migrira.

Asimptotsko obnavljanje pokazuje se kao kontrakcijsko mapiranje[^contraction-mapping]. Svako seme je eksponencijalno zaboravljeno kroz `(100 − bank) · sleep_quality` faktor. Empirijski, na pravim podacima, tri semena {10, 50, 90} konvergiraju na unutar **0.005 do 7. dana** i postaju bitno identična do 9. dana.

To znači da uopšte nije potrebno sačuvati stanje semena. Svako ponovno računanje prolazi napred kroz poslednjih 14 dana od hard-kodiranog `bank = 50`:

```text
function compute_today_bank():
    bank = 50.0
    for day in metric_points.last_14_days:
        sq = sleep_quality(day.sleep_metrics)
        bank = (bank + (100 - bank) * sq) - drain(day.activity_metrics)
    return bank
```

Do trenutka kada iteracija stigne do "danas", seme je matematički nestalo. 14 dana je otprilike duplo od prozora konvergencije.

{{< details summary="Prikaži `computeBankFromDays` (Go, ~20 linija)" >}}

```go
// Pure iteration: 21 days of daily inputs in, today's bank out.
// Extracted so unit tests exercise imputation and trust-state
// logic without a database.
func computeBankFromDays(days []dailyInputs, cfg EnergyConfig) BankResult {
    if len(days) != energyWindowDays {
        return BankResult{State: "stale", FormulaVersion: cfg.FormulaVersion}
    }

    bank := 50.0 // contraction-mapping seed; forgotten by day 9

    for i := 0; i < energyWindowDays; i++ {
        sq, sqImputed := sleepQualityOrTrailingAvg(days, i)
        drain, drainImputed := drainOrTrailingAvg(days, i, cfg)
        // ... imputation flag bookkeeping omitted ...
        bank = (bank + (100.0-bank)*sq) - drain
        bank = clamp(bank, -50.0, 100.0)
    }
    return BankResult{
        Bank:           int(math.Round(bank)),
        FormulaVersion: cfg.FormulaVersion,
        // ... flags, state derived from imputation count ...
    }
}
```

Prava verzija (sa svakodnevnim nil-proverama, dvostrukom imputacijom i derivacijom stanja poverenja) živi u `internal/storage/energy_compute.go`. Ovo je njen čitljiv oblik.

{{< /details >}}

Jedan mehanizam pokriva svaki rubni slučaj koji bi inače zahtevao eksplicitne kodne puteve:

| Scenario | Ponašanje |
|---|---|
| Novi korisnik posle zagrevanja | Napredna iteracija od seed=50; seme od pre 14 dana umire pre nego što današnji prikaz bude gotov |
| Postojeći korisnik na v2 lansiranju | Ista, ne treba migracioni put |
| `formula_version` skok | Ponovno iteriranje 14 dana pod novom formulom; kontrolna tabla se glatko prebacuje u toku nedelje |
| Nedostatak podataka ispod 14 dana | Samostalno se leči: nedostajući dani doprinose `sq=0, drain=0`, banka opada ka 0, prvi novi noćni unos se asimptotski dopunjava |
| Nedostatak podataka preko 14 dana | Pokreće ponovni ulazak u starenje na `warmup`, banka se ne prikazuje dok ne bude svež |

Ovo je vrsta dizajna koja izgleda očigledno u retrospektivi i rezultat je pokušaja tri druga oblika najpre. Ranije verzije su imale sačuvano seme sa "EMA stanje mašinom zagrevanja" koja je zahtevala sopstvenu migracionu logiku za svaki skok formule. Svojstvo konvergencije je to eliminisalo.

Postoji i privlačna optimizacija koja **nije** usvojena. Tokom pregleda dizajna, jedna sugestija je bila da se kešira prethodno današnje EOD stanje u bazi i da se svaka iteracija dana počne od te keširane vrednosti, umesto da se ide napred od `seed = 50` kroz 14 dana. Na papiru, to štedi ~13 dana računanja po ponovnom računanju. U praksi, to bi povuklo aritmetiku prethodne nedelje i verziju formule unapred kroz vreme, a svaka tiha greška u tome bi se beskonačno kumulirala. Svojstvo konvergencije-od-semena garantuje da je svako ponovno računanje *idempotentno nad izvornim podacima*: drift ne može akumulirati jer nema ničega u šta bi se akumulirao. Skupa iteracija izgleda skupo, ali je u dugom roku jeftina opcija. Prava optimizacija performansi koja je zaista realizovana je drugačija: prozor za ponovno računanje je ograničen na poslednja 24 sata po unosu, a ne na celokupnu istoriju.

## Test preko najma koji je pokvario v2

Prva verzija v2 radila je na mojim sopstvenim podacima i preživela je backfill. Pala je u roku od 24 sata od pokretanja protiv drugog najma.

Postavka je važna. Projekat je samostalno hostabilan i pravi drugi korisnik ga je pokretao: nalog moje žene na istom serveru, sa njenim Apple Watch-om, njenim RingConn-om, njenim načinom nošenja. Do ovog trenutka sistem je već imao jedan dokaz da će se susresti sa drugim korisnicima na neočekivane načine. Drugi deo pokriva [PR #17 od makvitaly](https://github.com/Dzarlax-AI/health_dashboard/pull/17), eksterni doprinosioc koji dodaje endpoint za vežbe. Drugi najam bio je drugačiji dokaz: ne "neko želi da šalje podatke na moj način", već "dnevna stvarnost nekoga drugog ne liči ni na šta od mojih."

Najam je bio isti kod sa drugom osobom i drugačijom šablonom nošenja sata. Podaci o snu nedostajali su u 21 od 90 dana. Otprilike 23% procenat praznina. Sat na punjaču, sinhronizacija preskočena, normalan život: telefon ostavljen kod kuće, punjač zaboravljen na putovanju, nekoliko noći bez prstena. Prva verzija formule primenjivala je `sq=0` (bez oporavka) na tim danima, ali je zadržavala aktivan drain, integrirajući se u begajući negativni potpisani banku. Interna vrednost dostigla je **−54**.

Svi pet "najgori dani" tog najma u dashboard-u bili su praznine u podacima, a ne stvarno iscrpljenje. Sistem je govorio nekome da je iscrpljen jer nije nosio sat. Slučajno sam imala njen telefon na nekoliko sati: zamolila me je da pogledam zašto joj dashboard stalno govori da se odmori. Gledajući red koji sam napisala jednog popodneva i sada morala da objasnim pravoj osobi, bilo je kvalitativno drugačije nego gledati isti red na svom nalogu.

Ovo je bio trenutak kada je dizajn dobio dva dela koja prvobitno nisu postojala. Oba su proizašla iz gledanja na neispravno ponašanje produkcijski oblikovanog rada za pravog drugog korisnika, a ne iz teorije.

**Imputacija proseka sa strogom zabranu povratne informacije.** Kada nedostaju metri za san na dan, `sq[d]` se vraća na prosečno kvalitet sna u poslednjih 7 dana važećih, **ne-imputiranih** podataka. Isto važi za aktivnost. Imputirani dani su označeni (`imputed_sleep`, `imputed_activity`), ali što je još važnije, oni su **isključeni iz narednih prozora za trailing**. Ako dozvolite da imputirane vrednosti utiču na sledeći dan, praznina tiho povlači formulu ka onome kako je praznina izgledala, a ne ka stvarnoj osnovi korisnika.

Ako u prozoru za gledanje unazad postoji manje od 3 važeća (ne-imputirana) dana, fallback je medijana svih vremena korisnika, a stanje eskalira.

**Tri stepena poverenja.** "Imputirano ili ne" je binarno i skriva ono što korisnik mora da zna. Banka degradira kroz tri stanja sa eksplicitnim okidačima i eksplicitnim UI:

| Stanje | Okidač | Prikaz | Upotreba AI |
|---|---|---|---|
| `fresh` | ≤1 imputirani dan u poslednjih 7 | Banka normalna, bez oznake | Koristi se u preporukama |
| `estimated` | 2–4 uzastopna imputirana dana ILI 2–4 imputirana u 14-dnevnom prozoru | Tačkasta linija + "procena · nedostaju podaci senzora" oznaka | Koristi se sa zaštitom: "na osnovu 7-dnevnog obrasca, a ne direktnog merenja" |
| `stale` | ≥5 uzastopnih imputiranih dana ILI >7 u 14-dnevnom prozoru | Banka NE prikazana; "Nedavni podaci · proveri sinhronizaciju sata" | AI preusmerava od saveta za aktivnost na "sinhronizuj sat" |

![Sekcija EnergyBank sa trakom kapaciteta, trenutnom vrednošću banke i 30-dnevnim sparkline-om](energy-bank-hero.png)
*Hero EnergyBank v2.0.0. Sparkline prikazuje nošenje banke kroz dane; oznaka ispod broja, ako je vidljiva, je stanje poverenja: sveže / procenjeno / zastarelo.*

Dva paralelna okidača, `consecutive` i `proportion`, hvataju dva različita režima neuspeha: čist niz loše sinhronizacije vs rasute praznine koje se akumuliraju. Podaci preko korisnika pokazali su 23% rasutih praznina; pravilo `consecutive` samo bi ga propustilo.

Oporavak od `stale` nije trenutni `fresh`. Kada podaci ponovo stignu, banka ulazi u stanje od 3 dana `recovering` gde se ponovo pokreće iz `seed=50` tokom poslednjih 14 dana, ignorišući zamrznute pre-stare snimke. Više od pet dana bez podataka može značiti bolest, putovanje, sagorevanje ili mrtav sat. Primena stanja od pre praznine je vrsta tihe pretpostavke koja pretvara malu grešku u pogrešnu priču o telu korisnika.

Postoji i potpisani minimum na `−50`. Originalni nacrt je ograničavao samo iznad. Cross-tenant pokret učinio je simetrični minimum neophodnim; ispod −50 signal se zasićuje, a dalja integracija je šum.

## Skladište koje ne laže o verzijama formula

`energy_snapshots` izgleda malo u šemi:

```sql
CREATE TABLE energy_snapshots (
  ts_bucket       TIMESTAMPTZ NOT NULL,
  date            TEXT NOT NULL,
  bank            INTEGER NOT NULL,
  drain_delta     INTEGER NOT NULL,
  restore_delta   INTEGER NOT NULL,
  formula_version INTEGER NOT NULL,
  components      JSONB,
  flags           TEXT[] NOT NULL DEFAULT '{}',
  computed_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (ts_bucket)
);
```

Tri detalja zaslužuju svoje uključivanje. Nije nijedan pametan; svaki sprečava određenu vrstu tihe greške.

**`date` se računa u Go, a ne generiše se od strane Postgres-a.** Izraz kolone `GENERATED`[^pg-generated] mora biti `IMMUTABLE`[^pg-immutable], što forsira hardkodovano vremensku zonu u DDL-u. To je pogrešno za sistem sa više zakupaca. TZ zakupca dolazi od `REPORT_TZ`; datum se računa pri pisanju:

```go
loc, _ := time.LoadLocation(tenantTZ)
dateStr := tsBucket.In(loc).Format("2006-01-02")
```

Snimak napravljen u Beogradu nosi `date = '2026-05-08'` čak i ako se korisnik kasnije preseli u Njujork. Budući snimci koriste novu TZ kada se podešavanje promeni. Prošli podaci ostaju onakvi kakvi su bili, što je ispravno, jer *tada je* bio taj dan u trenutnoj vremenskoj zoni korisnika.

**`components` i `flags` su odvojene kolone, namerno.** `components` je audit trail ulaza formule (JSONB[^pg-jsonb]). Proseci HR-a, korišćena RHR osnova, kcal, raspored faza sna. Čitanje pre svega. "Šta je formula videla?" `flags TEXT[]` je metapodaci stanja: status imputacije, nivo poverenja, markeri kalibracije. Mešanje ih znači da bi promena prikaza zastavice mogla da izmeni audit trail. GIN indeks[^pg-gin] na `flags` čini upite članstva (`WHERE 'imputed_sleep' = ANY(flags)`) jeftinim.

**`formula_version` je po redu, nikada ne prepisuje preko verzija.** Redovi popunjeni iz v2.0 verzije ostaju v2.0 čak i nakon što v2.2 bude objavljena. Grafik prikazuje najnoviju verziju po datumu. Poređenja nedelju za nedeljom ostaju validna unutar verzije formule, a UI jasno prikazuje granice kalibracije. Ova pravila pretvaraju "ponovno pokretanje popune promenilo prošlosedmične brojeve" iz ponovljenog buga u namernu odluku.

## Šta v2.5 omogućava da se formula prilagodi

Ista višeslojna pokretanja koja su izazvala kolaps razmaka podataka takođe su izazvala pitanje kalibracije. Statički `α` za sve korisnike je pravi osnovni instrument, ali pogrešan dugoročni odgovor. Atletičar sa niskim RHR-om i visokim aktivnim kcal zaista ima drugačiju energetsku ekonomiju od sedentarnih korisnika. Neki korisnici će trebati `α` skalirati.

Naivni način da se to uradi je da se prilagodi `α` na osnovu toga koliko banka prati sama sebe. To je klasična zamka preprilagođavanja: podešavanje formule u odnosu na sopstvene predviđanja. Potreban vam je spoljašnji signal koji formula ne vidi.

Signal koji v2.5 koristi je **sledeće jutarnje HRV**. Pearson r između današnjeg `bank_eod` i sutrašnjeg noćnog HRV-a, izračunat na osnovu 30-dnevnog kliznog prozora:

```text
if r < 0.2:    formula does not explain this user, alert, do NOT auto-tune
elif r < 0.3:  narrow tune: alpha_factor ∈ [0.8, 1.2]
elif r < 0.5:  full tune: alpha_factor ∈ [0.5, 1.5]
else:          strong: alpha_factor ∈ [0.4, 1.7] (rare)
```

Dva zaštitna ograničenja su važna ovde. Uski opseg podešavanja je ključan: tokom 90-dnevnog prototipa, neograničeni optimum je završio na granici pretraživanja (faktor=0.5) za marginalno poboljšanje r. To je znak tipične pogrešne specifikacije, a ne personalizacije. Zaključavanje na [0.8, 1.2] u zoni marginalnog r sprečava da mali statistički signal izazove veliku promenu formule.

A ako `r < 0` (nizak bank povezan sa *visokim* HRV-om, što je suprotno od onoga što formula tvrdi) automatsko podešavanje je potpuno onemogućeno i slučaj se eskalira na pregled kalibracije. Potraga za pogrešnom korelacijom je način na koji sistem obučen na sopstvenim predviđanjima na kraju bude dalje od fiziologije nego što je bio na početku.

Originalni dizajn v2.5 je takođe planirao da koristi sledeće jutarnje RHR kao drugi signal. Ista 90-dnevna prototipska serija pokazala je da RHR menja znakove fiziološki: vagalni rebound nakon visokog opterećenja znači *niži* sledeće jutro RHR, a ne viši. RHR je uklonjen iz signala personalizacije. Sam HRV je čistiji preostali signal.

## Faza isporuke i šta ostavlja po strani

Plan se isporučuje u fazama sa eksplicitnim kapijama:

- **v2.0**: kostur. Šema, ponovno računanje vođeno događajima, obnova samo za spavanje, satni grafikon u heroju nadzorne table. `β = 0`. Konstantne tvrdo kodirane; kalibracija odložena. Stari v1 ostaje aktivan dok se v2.0 ne potvrdi.
- **v2.1**: kalibracija. Pokreće se na više od 7 dana, podešava `α` u odnosu na histogram lične banke, ponovo određuje pragove presude iz novih percentila distribucije.
- **v2.2**: autonomni tok opterećenja postaje različit od nule po korisniku, ograničeno validacionim rubricom u delu 6.
- **v2.3**: dnevno obnavljanje + UI za označavanje dana (`alcohol`, `caffeine_high`, `illness_confirmed`, `travel`, `menstrual`). Oznake ne menjaju odvod; one preoblikuju narativ presude.
- **v2.4**: akcione hvatače. Ograničavanje pravog ponašanja kao što je predlog tipa treninga u jutarnjem izveštaju, blokiranje kalendarskih termina.
- **v2.5**: personalizacija po korisniku `α` putem rubrici za preostali HRV.
- **v3.0**: presetovi profila (`athlete` / `sedentary` / `recovery-impaired`) koji podešavaju i `α` i `structure_factor` zajedno.

Tvrdi izbor u v2.5 je "transparentnost nad prepravkom". Nadzorna tabla prikazuje "kalibrisano automatski · `α_factor=0.85` · poslednje ažuriranje Pon 5. maj", a `/admin` ima dugme za "resetovanje na podrazumevano" za debugging. Nema korisnički dostupnog tastera. Merni instrument ne bi trebalo, po default-u, da izlaže kontrolu "učini moj broj boljim".

## Prava lekcija

EnergyBank v1 je bio pravi oblik za prvi pokušaj i pogrešan oblik za proizvodnju. v2 je mali u pogledu koda: napredna iteracija, asimptotsko pravilo ažuriranja, gruba mašina stanja za poverenje. Svaka linija toga postoji zato što je prethodni oblik proizveo priču koju podaci nisu podržavali.

Prethodni članak je bio o poverenju u cilj. Ovaj je o poverenju u tišinu formule. Znati kada banku uopšte ne treba prikazivati jer senzori ne snabdevaju, umesto da iz ulaza izvuče samouvereni broj koji nije postojao.

Sledeći članak nastavlja otvoreno pitanje koje ovaj ostavlja na stolu: šta je `sustained_hr_load`, zašto je sirovi `HR − RHR` integral ispao pogrešan oblik, i kako validacioni rubrik zaustavlja formulu da se automatski ne pretvori u besmislicu.

[^contraction-mapping]: Matematičko svojstvo iteriranih funkcija gde svaka iteracija približava vrednost jedinstvenoj fiksnoj tački, bez obzira odakle ste počeli. Klasičan primer: ako `x_new = (x + 100/x)/2`, ponovljena primena od bilo koje pozitivne početne vrednosti konvergira ka √100 = 10. Ovde to znači da, bez obzira s kojom bankovnom vrednošću započinjete iteraciju, odgovor nakon dovoljno dana je isti. Seme se eksponencijalno zaboravlja.
[^hrv]: Varijabilnost srčanog ritma. Fluktuacije na nivou milisekundi u intervalima između uzastopnih otkucaja srca. Veća varijabilnost je bolja: ukazuje na parasimpatički oporavak, a ne na simpatičku dominaciju.
[^rhr]: Osobni broj otkucaja srca u mirovanju. Broj otkucaja srca izmeren tokom mirovanja, idealno tokom poslednjih sati noćnog sna. Porast tokom dana je klasičan signal bolesti ili preopterećenja.
[^pg-generated]: Kolona u Postgresu čija je vrednost izračunata iz izraza, a ne uneta od strane aplikacije. Uvek odražava najnoviju procenu izraza; može biti `STORED` (materijalizovana pri unosu) ili `VIRTUAL` (izračunata pri čitanju, Postgres 17+).
[^pg-immutable]: Oznaka volatilnosti funkcije u Postgresu koja znači "dajući iste ulaze, uvek vraća isti izlaz i nema sporedne efekte." Potrebno za izraze koji se koriste unutar generisanih kolona ili indeksnih izraza, jer Postgres agresivno kešira njihove vrednosti. Funkcije poput `now()` ili `current_setting()` nisu tačno `IMMUTABLE` jer čitaju spoljašnje stanje.
[^pg-jsonb]: Postgres-ov binarni tip za skladištenje JSON-a. Kao `JSON`, ali se parsira u stablo pri unosu (sporije pisanje, mnogo brže čitanje), podržava indeksiranje po pojedinačnim ključevima i članovima niza, i odbacuje neispravan JSON pri unosu.
[^pg-gin]: Generalizovani inverzni indeks. Tip indeksa u Postgresu koji je optimizovan za upite "ova vrednost je jedna od mnogih unutar ovog reda". Klasičan slučaj upotrebe je članstvo u nizu (`'foo' = ANY(my_text_array)`) i pretraživanje punog teksta; unos indeksa usmerava sa jednog tokena na sve redove koji ga sadrže.
