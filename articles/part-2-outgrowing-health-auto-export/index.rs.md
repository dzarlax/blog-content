---
title: "Kontrolna tabla zdravlja, Deo 2: Prevazilaženje automatskog izvoza podataka o zdravlju"
description: "Deo 2 mog dnevnika izgradnje Health Dashboard-a: zašto je generički Apple Health eksportér prestao biti dovoljan samostalno, koliko je dodavanje nativnog iOS klijenta izazvalo regresija, i kako se `sleep_core` pokazao da laže godinama. Health Auto Export i dalje radi uz nativnog klijenta. Ovo je o prevazilaženju njegovih granica, a ne o njegovom penzionisanju."
date: 2026-05-18
lastmod: "2026-05-21"
draft: true
tags: ["build-logs", "pet-projects", "systems-automation"]
series: "health-dashboard"
series_part: 2
cover: ""
toc: true
---

U delu 1, server je naučio da prihvata zapažanja bez gubitka istih i da ponovo gradi svaku izvedenu tabelu od sirovih podataka. To je bilo dovoljno da napraviti kontrolnu tablu korisnom. Nije bilo dovoljno da podaci budu pošteni.

Ovaj deo je o trenutku kada je treća strana izvoznika prestala biti dovoljan put za unos podataka sama po sebi, i o dve regresije koje su usledile kada sam dodao svog iOS klijenta pored nje. Health Auto Export i dalje radi na serveru danas. `/health` krajna tačka prihvata oba proizvođača, a putanja koda koja parsira HAE teretne poruke je održavana. "Prelaziti granice" u naslovu odnosi se na njegove limite, a ne na njegovo penzionisanje.

## Zašto je Health Auto Export bio pravi početni korak

Health Auto Export mi je dao funkcionalnu površinu za unos uveče. JSON payload-i putem HTTP-a, konfigurisani raspored, lista imena metrika koja se već poklapaju sa onim što je server želeo da skladišti. Nema Xcode-a, nema ovlašćenja, nema provisioning profila. Oblik payload-a koji je emitovao je isti onaj kojim danas govori server:

```json
{"data": {"metrics": [{"name": "...", "units": "...", "data": [...]}]}}
```

Za prvu fazu projekta ("pokaži mi broj ujutru") to je bio pravi kompromis. Hteo sam da naučim šta je serveru potrebno da postane, a ne da pišem iOS aplikaciju za sistem koji još uvek nije imao svrhu.

## Gde je prestalo da se uklapa

Eksporterski sistem je dizajniran kao generički. Svaka stvar o kojoj je server naučio da brine, pretvorila je tu opštu funkcionalnost u problem.

- **Identitet izvora.** Server je morao da zna da li je red za spavanje došao od Apple Watch-a (staged) ili RingConn-a (gruba suma). Health Auto Export je slao string izvora, ali je slao oba reda kada je ista noć bila pokrivena dva puta, i nije imao način da suzbije jedan u korist drugog.
- **Vreme sinhronizacije.** Jutarnji izveštaj se aktivira samo kada su podaci o snu prethodne noći "uspostavljeni": poslednji segment je završio ≥45 minuta ranije, nema fragmenata u poslednjih 20 minuta. Sa generičkim eksportom na sopstvenom rasporedu, server nije mogao da razlikuje da li je tišina znak "nema podataka još" ili "nema povezan Watch".
- **Delimični dani.** Neuspešna sinhronizacija u sred dana ostavila je server da razmišlja o datumu koji je bio delimično realan, a delimično nedostajao. Bez `HKQueryAnchor`[^hkqueryanchor] na klijentskoj strani, oporavak je značio ručno ponovo eksportovanje opsega datuma iz aplikacije.
- **Trening.** Prvobitno nije bio podržan ni od jednog od puteva. Server nije imao endpoint za treninge, a podrazumevani šematski prikaz HAE ne šalje ih. Ovaj je rešio sam sebe drugačije od ostalih, kako opisuje odeljak ispod.
- **Faze sna.** Eksporter je prolazio kroz sve što je HealthKit vratio, uključujući grubu `.asleepUnspecified` sloj koji Apple Watch na iOS 26 emituje pored finih faza. Server nije imao način da zna da li je jedan duplikat drugog.

Poslednja stavka je mesto gde je trošak kasnije narastao. Više o tome u nastavku.

## Dodavanje nativnog klijenta pored HAE

Sledeći korak bio je nativna iOS aplikacija, `health-sync`. Swift 6, iOS 26+, bez zavisnosti treće strane. To je drugi proizvođač koji šalje na isti `POST /health` endpoint, a ne zamena za Health Auto Export. HAE i dalje radi ono u čemu je dobar; nativni klijent preuzima slučajeve do kojih HAE ne može doći. Oba proizvođača dele put izvora istine opisan u Deo 1: sirovi payload najpre u `health_records`, zatim izvedene tabele.

Zašto uopšte brinuti o nativnom klijentu ako HAE radi za većinu metrika? Zato što je telefon uređaj sa direktnim HealthKit[^healthkit] pristupom, i samo nekoliko odluka ima smisla na toj strani veze. Dijagram ispod koristi Apple-ove sopstvene tipove upita[^hk-queries]:

```
HKObserver (all metrics) → wakeup
    ↓
SUM metrics  → HKStatisticsCollectionQuery (hourly buckets)
AVG metrics  → HKSampleQuery (raw samples, minutely)
Workouts     → HKWorkoutQuery + HKWorkoutRoute + HR samples
    ↓
Merge into single payload
    ↓
POST /health  (one request)
```

Tri pravila dizajna proizašla iz SPEC-a i ostala su na snazi:

1. **Jedan zahtev po ciklusu sinhronizacije.** Nema zahteva po metrikama, nema deljenja na vitalne znakove/satne. Klijent grupiše svaku izmenjenu metriku u jedan `POST /health`. Server već prihvata mešovite payload-ove.
2. **`HKQueryAnchor` po metrikama.** Svaki sinhronizacija preuzima samo uzorke od poslednje uspešne isporuke. Sidra žive u SwiftData[^swiftdata], ključana po imenu metrike.
3. **Filtriranje izvora na klijentu, pre slanja.** Ako Apple Watch podaci postoje za određeni datum, klijent preskače RingConn ponoćne sažetke za taj datum. Server i dalje vrši sopstvenu međukontrolu, ali klijent uklanja očigledni šum na vrhu, tako da serverovi dnevnici ostaju čitljivi.

Server ostaje izvor istine. Nativna aplikacija nema bodovanje, nema agregacije, nema deduplikacije spavanja, nema prioriteta izvora. Sve to živi iza `/api/health-briefing`, `/api/metrics/data`, `/api/readiness-history`. Klijent se bavi samo unosom i prikazom grafikona. Kada nove metrike ili kopije stignu, nije potrebna ažuriranje aplikacije.

Ovaj razdvojeni pristup deluje jasno na papiru. Koštalo je dve vidljive regresije da bi se došlo do stanja u kojem su podaci bili u saglasnosti sa sobom.

## Vežbe su se vratile drugim putem

Stavka "vežbe nisu podržane" na listi ograničenja iznad rešila se na način koji nisam planirao. U maju 2026. godine, spoljašnji saradnik, [makvitaly](https://github.com/makvitaly), otvorio je [PR #17](https://github.com/Dzarlax-AI/health_dashboard/pull/17) na serveru dodajući `POST /health/workouts` krajnu tačku i pomoćne funkcije za skladištenje iza nje. Ta krajna tačka prima JSON oblik "Workouts" automatizacije Health Auto Export-a (trajanje, udaljenost, energija, vremenska linija srčanog ritma, ruta) i zapisuje ga u novu `workouts` tabelu pored `metric_points` strima za svaku metriku. Od 13.02.2026. nadalje, ta krajna tačka je bila izvor svakog strukturiranog vežbanja u bazi podataka. Svi 102 unosa šetnje koje je Part 4-ova revizija pronašla, svi su stigli putem ovog HAE puta, a ne putem nativnog klijenta.

Taj ishod je rad dvostrukih proizvođača kako je i zamišljeno. "Pogrešna" stvar nije bila "HAE ne može da radi vežbe". Bila je "server nije imao krajnu tačku za njihovo primanje, pa ni jedan proizvođač nije mogao da ih pošalje". Kada je krajna tačka postojala, HAE je postao put koji je danas za mene zaista popunjava. Nativni klijent bi mogao da poveća svoju sinhronizaciju vežbi (a to je planirana funkcija u SPEC-u), ali nije bilo razloga da se to prioritizuje dok HAE već isporučuje.

Zato projekt navodi HAE kao podržan put unosa u README-u, a ne kao staru kompatibilnost. Neko ko želi vežbe, ali ne želi da gradi iOS klijent, dobija ih putem koda koji je spoljašnji saradnik dodao bez ikakve moje pomoći.

## Runda 1: per-segment zapisi sna nestali

Na dan 2026-03-24, dan kada je `health-sync` počeo da unosi podatke o snu u `metric_points` uz HAE, zapisi po segmentima su prestali da se pojavljuju za noći koje je native klijent posedovao. Baza podataka je i dalje dobijala noćni `sleep_total`, ali duboka / REM / jezgro analiza je nestala za te noći.

Uzrok: prva verzija `HealthKitManager.fetchSleep` je spojila svaki `HKCategorySample` u sesiji u jednu `Accum` strukturu, a zatim emitovala jedan red po fazi po noći. Sa stanovišta servera, svaka noć je dolazila već pre-aggregirana. Per-segment vremenske serije koje pokreću grafikon slojeva jednostavno više nisu postojale.

Popravka je stigla kao health-sync PR #3 (`feat(sleep, workouts): ship per-segment sleep + workouts`). Svaki `HKCategorySample` sada se emituje kao sopstveni red sa `metric_name ∈ {sleep_deep, sleep_rem, sleep_core, sleep_awake}` i stvarnim početkom/krajem segmenta. `extractPoints` servera je već znao kako da proširi `sleep_analysis` payload u pet metrika, tako da nije bilo potrebe za promenom na serveru.

Zanimljiv deo je šta je ova regresija učinila vidljivim. Sa Health Auto Export, nikada nisam proveravao kako izgleda red za per-segment san; eksportovao ih je i server ih je čuvao, a grafikon ih je prikazivao, i ceo lanac je radio slučajno zbog kompatibilnosti. Prvi put kada sam preuzeo stranu proizvođača, ugovor je odmah pukao. To je cena opštosti: ona skriva protokol.

## Drugi krug: 17-časovne noći od 8-časovnog sna

PR #3 je ponovo prikazao faze na kontrolnoj tabli. Takođe je učinio da izgledaju nepravilno grafikon sa slojevima faza. Noći za koje sam znao da su oko 8 sati sna prikazivane su kao 12–17 sati slojevitih traka.

Razlog je trajao da se pronađe jer su oba sloja izgledala legitimno kada su se čitala odvojeno. Na iOS 26, Apple Watch emituje uzorke sna u dva sloja za isti interval pojasa vremena:

1. Grub `.asleepUnspecified` (ili nasleđeni `.asleep`) opseg koji pokriva celu noć.
2. Detaljniji `.asleepDeep` / `.asleepREM` / `.asleepCore` segmenti slojevito postavljeni jedan na drugi. Ovo je isti raspored koji Health.app prikazuje.

PR #3 je emitovao oba. Sakupljač `metric_name='sleep_core'` na serveru je uradio jedinu stvar koju je mogao: sabrao ih je. Okrugla noć od 8 sati sa `deep=1.5h + rem=2h + core=4.5h` postala je `core ≈ 4.5h + unspecified-routed-to-core ≈ 8h ≈ 12.5h` u "jezgru" u `daily_scores`.

Jednostavna provera zdravog razuma od tada:

```sql
SELECT sleep_total, (sleep_deep + sleep_rem + sleep_core + sleep_awake) AS stages_sum
FROM daily_scores;
```

`stages_sum` treba da približi `sleep_total` unutar male granice budnosti/u krevetu. 2× odstupanje znači da je greška preklapanja ponovo tu.

Ispravka je stigla kao health-sync PR #10 (`fix(sleep): skip coarse asleepUnspecified when stages exist`). Po sesiji, klijent proverava da li je prisutan bilo koji detaljniji marker. Ako jeste, grubi sloj se odbacuje iz oba agregatnog sakupljača i emitovanja po segmentu. Ako nije, što znači stariji Apple Watch, RingConn ili procene raspored sna iPhone-a, grubi sloj se zadržava kao jedini dostupan signal. `asleepHours()` je dobio istu zaštitu kako bi klasifikacija glavnog/dremeža ostala u skladu sa emitovanim podacima.

Nakon deploja, postojeći "prljavi" datumi na serveru su ponovo preuzeti preko istog puta: povećajte relevantni `HKQueryAnchor`, dozvolite da sledeći posmatrač ponovo emituje, serverski `UpsertRecentCache` rekonstruiše pogođene datume iz `metric_points`.

## Šta je `sleep_core` zapravo govorio

PR #10 je zaustavio duplo brojanje, ali osnovna laž je ostala: kolona nazvana `sleep_core` mešala je dve fiziološki različite stvari.

- Za Apple Watch sa praćenjem faza: pravi minut "jezgre sna", Apple-ov heuristički pristup za lagani non-REM san.
- Za RingConn, iPhone Sleep Schedule, stariji Apple Watch: grub period "samo spavanje" bez ikakvih informacija o fazama.

Grafikon faza na kontrolnoj tabli prikazan je kao "Jezgra". Čitalac nije mogao da utvrdi iz kolone da li je noć zaista merena na nivou faza ili je izvor samo rekao "spavanje, nemam pojma kakvo".

Rešenje je bilo uvođenje pete metrike faza, `sleep_unspecified`. Ugovor o žici:

```json
{
  "name": "sleep_unspecified",
  "units": "hr",
  "data": [{"date": "2026-05-14 23:00:00 +0200", "qty": 7.5, "source": "RingConn"}]
}
```

iOS 2.3 emituje `sleep_unspecified` samo kada sesija nema `.asleepDeep` / `.asleepREM` / `.asleepCore` oznake bilo gde. Izvori koji izveštavaju o fazama i dalje emituju `sleep_core` kao pravo merilo. Nakon implementacije, noći koje su bile isključivo za RingConn i iPhone prestale su da se pojavljuju u `sleep_core` i počele su da se pojavljuju u `sleep_unspecified` umesto toga.

Promene na serveru bile su male i redosledom prilagođene da ostanu unazad kompatibilne na svakom koraku:

1. Dodajte `sleep_unspecified` u dnevni agregator tako da `sleep_total = deep + rem + core + unspecified` postane nova invarianta.
2. Dodajte metriku u `/api/metrics` sa lokalizovanim prikaznim imenom i opisom na en/ru/sr.
3. Kontrolna tabla dodaje 5. zonu na grafikon faza između `rem` i `awake`, sa alatkom "Nema po-faznom razlaganju iz ovog izvora".
4. Istorijska migracija (`cmd/migrate_sleep_unspecified`) pomera pre-v2.3 `sleep_core` redove koji nemaju braću `sleep_deep` / `sleep_rem` unutar ±1 kalendarskog dana u `sleep_unspecified`, zatim ciljno rekreira te datume putem istog `UpsertRecentCache` puta koji koristi novi unos. ±1 dan prozor štiti Apple Watch fazne noći koje prelaze ponoć od pogrešne klasifikacije.

Migracija ima poznat slučaj lažno negativnog rezultata: ako je izvor ikada emitovao bilo kakve faze, `±1 day` oko tih noći ostaje u `sleep_core` bez obzira na to da li su te specifične redove zaista grubog nivoa. Prihvatljivo za moju instalaciju, dokumentovano za svakoga ko klonira repozitorijum.

## Šta je zapravo promenilo posedovanje klijenta

Dve regresije nisu interesantni rezultat. Bile su predvidljive: svaki put kada zamenite generičkog proizvođača sa prilagođenim, implicitni ugovor se pojavljuje kao bagovi. Interesantan rezultat je ono što je postalo izražljivo nakon promene.

- **Filtriranje izvora kod proizvođača.** Klijent može odlučiti "Apple Watch je ovde za ovaj datum, nemoj slati RingConn-ov rezime u ponoć." Sa Health Auto Export, svako tumačenje izvora za noć dolazi na server i server je morao da se raspravlja sam sa sobom o tome kome da veruje.
- **Faze vs grubo kao odvojeni koncepti.** `sleep_unspecified` postoji samo zato što klijent može da pregleda sesiju HealthKit-a i odluči u koji džepić spadaju podaci. Razlikovanje na serveru bi zahtevalo pogađanje na osnovu imena izvora.
- **Trening (drugi proizvođač).** Nativni klijent je takođe razvio sopstvenu sinhronizaciju treninga. HR vremenske linije po treningu, GPS rute, raspodela koraka i kalorija preko vremena. Uglavnom između PR #4 i #9 na iOS strani. Postavlja se na isti `/health/workouts` endpoint PR #17 dodat na serveru, tako da oba proizvođača mogu isporučiti treninge i tabela ne mari koji je zapisao red. U praksi, pošto je HAE već pouzdano popunjavao tu tabelu od 2026-02-13 nadalje, putanja treninga nativnog klijenta ostala je dostupna, ali uglavnom neiskorišćena za živi unos. Korisno osiguranje, još uvek ne nosi teret.
- **Oporavak od praznina.** Kada sinhronizacija zakaže, sledeće buđenje posmatrača ponovo preuzima podatke sa `HKQueryAnchor`, neuspeli payload sedi u `RetryQueue`, a serverov `UpsertRecentCache` rekonstruiše pogođene datume kao da je u pitanju novi unos. Nema manuelnog koraka za ponovni izvoz.

Postoji i jedna stvar koju još uvek ne radim, namerno. Aplikacija ne proverava u skladu sa HealthKit-om šta je trenutno na uređaju u odnosu na ono u šta veruje server. Ta funkcija je označena u SPEC-u kao van opsega za v1, jer menja model poverenja: danas je uređaj proizvođač, a server čuvar; proveravanje bi učinilo uređaj i revizorom. Želim da svaki put bude jedna uloga.

## Prava lekcija

Health Auto Export nije bio pogrešan izbor i nije nestao. Još uvek je pravi oblik za većinu stvari koje radi. Zakazani JSON preko HTTP, bez Xcode-a, bez provisioning-a. Server ga i dalje prihvata, a parser koji obrađuje njegove payload-ove održava se u istom kodnom putu koji obrađuje payload-ove nativnog klijenta.

Ono što se promenilo je da je HAE prestao biti *dovoljan samostalno* za mene. U trenutku kada je server počeo imati mišljenja o podacima, o tome koja je izvor autoritativan, o tome da li je jedan HealthKit sloj duplikat drugog, o tome šta je zapravo merilo kolone, ta mišljenja su morala biti izraživa na nekom mestu. Opšti eksportar ne može imati ta mišljenja u moje ime. On može samo proći kroz ono što mu je HealthKit dao. Nativni klijent je mesto gde ta mišljenja žive; HAE nastavlja da radi ostalo.

Lično, sada pokrećem nativni klijent. On je ono što svakodnevno hrani moju sopstvenu kontrolnu tablu. Ali projekat je samostalno host-abilan, a HAE put ostaje prvi razred opcije za one koji kloniraju repo i ne žele da grade iOS aplikaciju iz izvora. Arhitektura sa dva proizvođača nije samo zaostavština; to je podržan način za nekoga drugog da pokrene sistem sa putanjom bez TestFlight-a. Svako ko želi filtriranje izvora i upravljanje fazama opisano iznad, može sam sastaviti `health-sync`. Ko ne želi, dobija funkcionalnu kontrolnu tablu od HAE samostalno, uključujući treninge zahvaljujući PR #17, i nasleđuje iste kompromisne odluke.

Prethodni članak bio je o poverenju u podatke. Ovaj je o poverenju u kolone. Sledeći će biti o poverenju u izvore iza tih kolona: Apple Watch, RingConn i iPhone se ne slažu oko toga šta su merili, i sistem mora odlučiti kome da veruje svakog određenog večeri pre nego što ostatak cevi može učiniti bilo šta korisno sa rezultatom.

[^hkqueryanchor]: Kursor inkrementalne sinhronizacije HealthKit-a. Neprozirni token koji vraća `HKAnchoredObjectQuery`, a koji omogućava sledećem upitu da preuzme samo uzorke dodate od poslednjeg uspešnog poziva. Čuva se po metrikama u SwiftData, tako da klijent nikada ne ponovo čita starije podatke; ako sinhronizacija ne uspe, sidro se ne pomera, a sledeće buđenje posmatrača pokušava ponovo od iste tačke.
[^swiftdata]: Apple-ov okvir za upravljanje podacima, predstavljen 2023. godine, kao Swift-native naslednik Core Data. Šema-iz-izvora-istinite (`@Model` klase), automatska migracija za jednostavne promene šeme i uska integracija sa SwiftUI-jem.
[^healthkit]: Apple-ov okvir za čuvanje i pretraživanje podataka o zdravlju i fitnesu na iOS-u. Svi podaci sa senzora sa Apple Watch-a, uređaja treće strane za praćenje sna poput RingConn-a, i ručno uneti podaci prolaze kroz HealthKit na uređaju pre nego što bilo kakav izvoz stigne do servera.
[^hk-queries]: HealthKit otkriva nekoliko tipova upita prilagođenih za različite pristupne obrazce. `HKObserverQuery` budi aplikaciju kada stigne novi podatak određenog tipa (čak i u pozadini, sa `enableBackgroundDelivery`). `HKSampleQuery` vraća neobrađene pojedinačne uzorke unutar opsega datuma. `HKStatisticsCollectionQuery` vraća unapred agregirane vrednosti u džepovima (sumari po satu, proseci po danu, itd.), što je jeftinije od preuzimanja neobrađenih uzoraka i agregiranja na strani klijenta. `HKWorkoutQuery` i `HKWorkoutRoute` vraćaju strukturirane sesije treninga sa njihovim povezanim rutama i uzorcima srčane frekvencije.
