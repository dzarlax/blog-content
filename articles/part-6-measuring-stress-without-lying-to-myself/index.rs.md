---
title: "Panel zdravlja, 6. deo: Merenje stresa bez samozavaravanja"
description: "6. deo mog dnevnika izgradnje panela zdravlja: zašto je jedinstvena „ocena stresa“ strukturno neiskrena, šta dostupni signali mogu i ne mogu da kažu, kako je kanonska formula zamenila očiglednu nakon pregleda sa šest LLM-a, i rubrika validacije koja sprečava sistem da se automatski prilagodi na šum."
date: 2026-05-18
lastmod: "2026-05-21"
draft: true
tags: ["build-logs", "pet-projects", "systems-automation"]
series: "health-dashboard"
series_part: 6
cover: ""
toc: true
---

U 5. delu, redizajn EnergyBank-a je ostavio privremeno rešenje: `drain = α · active_kcal + β · sustained_hr_load`, sa `β = 0` dok rubrika validacije za svakog korisnika ne vrati `validated`. Taj član jednačine, potrošnja na autonomno opterećenje, deo je verzije v2.2. Takođe, to je i parametar prema kojem sam želeo da budem najoprezniji, jer je „stres“ najviše precenjena metrika u potrošačkim zdravstvenim uređajima.

Ovaj deo se bavi time šta stres zapravo znači fiziološki, šta moji podaci mogu, a šta ne mogu da kažu o tome, zašto je očigledna formula bila pogrešna i čemu služi rubrika validacije.

## Šta "stres" nije

Većina potrošačkih nosivih uređaja isporučuje „ocenu stresa“ (stress score). Garmin Body Battery, Whoop strain (napor), Fitbit Stress Management. Oni su praktični, ali, kako kaže Marko Altini (doktor fiziologije, tvorac HRV4Training), to su [izmišljeni skorovi](https://the5krunner.com/2025/08/19/garmin-body-battery-slammed-indirectly-by-altini-made-up-scores/): zatvoreni algoritmi, bez stručnih recenzija i sa rezultatima koji variraju između fiziološki sličnih dana. Literatura o validaciji nosivih uređaja je jednoglasna po ovom pitanju:

> Sirovi HRV[^hrv] i RHR (puls u mirovanju) pokazali su značajnu povezanost sa validiranim merama stresa. Vlasnički složeni algoritmi nisu transparentni i nemaju nezavisnu validaciju. Kompozitne ocene donose sumnjivu vrednost u poređenju sa sirovim signalima.

Metodološki problem nije u poslovnoj tajni. Problem je u tome što „stres“ nije jedno jedinstveno stanje, već spektar bioloških markera sa različitim vremenskim skalama i manifestacijama:

| Tip | Uzorak markera | Vremenski okvir | U mojim podacima? |
|---|---|---|---|
| Akutni simpatički skok (nagli strah, kofein, uzbuđenje pre deploja) | HR↑, HRV↓, EDA↑ | sekunde–minuti | HR — da; HRV — delimično; EDA — ne |
| Ustaljeno autonomno opterećenje (briga o bolesnom psu ceo dan) | HR pomeren za +5–10 bpm, smanjen HRV, ubrzano disanje | sati | cilj v2.2 |
| Alostatsko opterećenje / hronični stres (pregorevanje, dugotrajni deficit sna) | bazni RHR raste, HRV opada | nedelje–meseci | da, kroz trendove od 30–90 dana |
| Reakcija na bolest (grip, početni simptomi COVID-a) | RHR ↑ 5–10 bpm, temperatura na zglobu ↑ 0,3 °C, HRV ↓↓ | dani | delimično (temperatura na zglobu tek od oktobra 2025) |
| Dug oporavka (naporan trening juče) | noćni HRV ↓, blagi porast RHR-a | sledeće jutro | da |

Spajanje svih ovih stanja u jedan broj zamagljuje informaciju o tome koji je proces zapravo opterećen. „Ocena stresa“ od 67/100 ne govori mi ništa o tome da li sam anksiozan, da li se borim sa virusom ili vučem tri noći lošeg sna. A akcije koje bih morao da preduzmem potpuno su različite u svakom od ovih slučajeva.

Zato dizajn v2.2 počinje od jasnog ograničenja: **više signala, više klasifikovanih zastavica, bez kompozitne ocene.** Svaka zastavica pokreće drugačiji scenario ponašanja sistema.

## Kojim podacima raspolažem, a kojim ne

Broj uzoraka u bazi podataka na dan 12. 5. 2026:

```text
heart_rate              1 916 248 samples   2015-01-11 → present   high-density (every few min)
respiratory_rate           35 954 samples   2021-09-24 → present   ~daily aggregates
blood_oxygen_saturation    32 830 samples   2020-12-31 → present
heart_rate_variability     13 373 samples   2018-04-29 → present   sparse (~5/day, event-triggered)
wrist_temperature             191 samples   2025-10-08 → present   nightly only, Apple Watch S8+
```

Tri signala koja nedostaju:

- **EDA / GSR**[^eda-gsr]. Apple Watch ga ne meri. Fitbit Sense i Whoop 4.0+ mere.
- **Kortizol.** U 2026. godini i dalje ne postoji neinvazivni potrošački nosivi uređaj koji ga meri.
- **Kontinuirani HRV.** Apple meri HRV samo tokom specifičnih događaja (sesije disanja, odmah posle treninga, i periodično tokom noći). On ne računa kontinuirani noćni prosek, čak i kada senzor ima sirove podatke. Whoop i Oura to rade.

Praktična implikacija je da je **puls (HR) jedini gust kontinuirani signal.** Metodologija se prvenstveno mora oslanjati na puls, dok HRV, frekvencija disanja i temperatura služe kao potvrdni kanali kada su dostupni. Svaki dizajn koji se oslanja na obilje HRV očitavanja prosto ne može funkcionisati na mojim podacima.

## Individualne bazne linije i donji prag varijanse

Ista konvencija o ličnim baznim linijama iz 5. dela (klizni 30-dnevni prozor, bez trajnog čuvanja u bazi, stanja `cold` / `warmup` / `steady` na mašini stanja) prenosi se i ovde. Ključni dodatak se odnosi na varijansu:

```text
sd_hr_awake[d] = max(MAD-based SD[^mad-sd] of last 30 days, SD_FLOOR_HR)
```

`SD_FLOOR_HR = 3.0 bpm`. Bez ovog donjeg praga, korisnici sa veoma stabilnim dnevnim pulsom mogu imati MAD-devijaciju od svega 1,5–2 bpm. U tom slučaju, uobičajeno aktivan dan sa pulsom povišenim za +5 bpm bio bi protumačen kao z-vrednost od ≈ 2,5 — odnosno lažna „anomalija“. Prag od 3 bpm je empirijski odabran na osnovu mojih ličnih 90-dnevnih podataka; N=1 je dokumentovano ograničenje koje planiram da revidiram čim više od tri korisnika počne da koristi istu metodologiju.

## Tri blokatora pre nego što β postane veći od nule

Plan predviđa tri preduslova koja moraju biti ispunjena pre nego što β počne da množi vrednosti:

**1. Kolona `daily_scores.rhr_avg` nije pravi RHR (puls u mirovanju).** To je prosta prosečna vrednost svih merenja pulsa tokom dana, a ne puls u stanju mirovanja. Verzija v2.2 ne sme da koristi ovu kolonu kao `RHR_baseline`. Rešenje je ili da se logika te kolone promeni tako da meri puls isključivo tokom noćnih prozora sa najnižim vrednostima, ili da se zasebno koristi `baseline_hr_overnight` (medijana pulsa tokom poslednja 3 sata glavnog segmenta sna, uz prozor `03:00–06:00` kao rezervnu varijantu kada su podaci o snu interpolirani ili zastareli). Moramo izabrati jedan put, a ne gurati oba paralelno.

**2. Prozor budnog stanja mora se računati na osnovu `sleep_analysis`, a ne fiksnog satnog okvira.** Prvobitni nacrt v2.2 je koristio `07:00–22:00` kao privremeno rešenje. To prestaje da radi kod popodnevnih dremki (siesta), noćnih smena, džet-lega ili prosto kada se legne u 02:00 ujutru. Rešenje je algoritam koji pronalazi najduži neprekidni segment sna čija je sredina unutar ±6 sati od lokalne ponoći za datum `d`, postavlja vreme buđenja na njegov kraj, a početak sna na početak sledećeg kvalifikovanog segmenta. Rezervni fiksni prozor se aktivira samo ako glavni segment sna nije pronađen, što postavlja zastavicu `imputed_awake_window`.

Postojeća pomoćna funkcija `internal/storage/typical_wake.go::GetTypicalWakeTime(days)` vraća *tipično* (prosečno) vreme buđenja. To nam ne odgovara u ovom slučaju; ta funkcija je namenjena isključivo za `MorningCapTime`. Potrebna nam je nova funkcija: `WakeTimeForDate(date)`.

**3. Prag pokrivenosti podacima.** Dan sa manje od 8 sati budnog stanja pokrivenog merenjem pulsa (kada je sat na punjaču ili postoji prekid u sinhronizaciji) ne sme da računa `sustained_hr_load`. Bez ovog praga, dani kada sat nije na ruci npr. od 10:00 do 16:00 bi sistematski prikazivali manji rashod nego što zapravo jeste. Ovaj filter postavlja zastavicu `stale_stress` i vraća potrošnju tog dana na staru formulu iz v2.0 (samo na osnovu kalorija).

Nijedan od ovih tehničkih detalja ne menja samu formulu, ali oni direktno utiču na to da li formula računa ono što bi zapravo trebalo da meri.

## Formula koja je zamalo otišla u produkciju

Prvobitni nacrt v2.2 je nudio vrlo jednostavno rešenje:

```text
drain_hr = β · ∫ max(0, HR(t) − RHR) dt   # bpm·hours
```

Integrisati površinu na kojoj je puls (HR) iznad pulsa u mirovanju (RHR). Pomnožiti sa β i dodati na rashod (drain). Uz `β ≈ 0.12` u odnosu na bpm·hours[^bpm-hours], cilj je bio oko ~10–15 poena rashoda tokom „stresnog, ali neaktivnog dana“. Izgledalo je elegantno. To je rešenje koje bi verovatno svako na brzinu implementirao.

Dana 12. 5. 2026. uradio sam nešto što nikada pre nisam na ovom projektu. Ubacio sam nacrt v2.2, kanonski `STRESS_MEASUREMENT.md` i okolni kontekst u **šest različitih LLM modela** zaredom (Gemini Flash, ChatGPT, Manus, Grok, Gemini Pro i GLM 5.1) i zatražio od svakog nezavisnu recenziju. Zatim sam sve te recenzije vratio u svoju standardnu Claude Code sesiju i zatražio da ih sintetizuje: u čemu se slažu, gde se razilaze i šta koji model nudi kao jedinstvenu ideju.

Sinteza je bila vrlo jasna. Svi modeli su se, bez obzira na arhitekturu, složili u šest tačaka: kolona `daily_scores.rhr_avg` je loše nazvana i nesigurna za korišćenje; podrazumevani prozor budnog stanja od 07:00–22:00 ne pokriva rad u smenama i džet-leg; bolest ne bi smela da uvećava rashod energije; konstanta β ima neusklađene merne jedinice u dokumentima; nacrt i kanonski dokument su u konfliktu; mehanizam asimptotskog oporavka i bootstrap konvergencija su stabilni i ne treba ih dirati. Međutim, modeli su se podelili na tri tabora oko same formule za rashod: jedni su preferirali sirovu razliku `HR − RHR` u bpm·hours (Gemini Flash), drugi dnevnu z-vrednost (raniji nacrt `STRESS_MEASUREMENT`), a treći satni stabilni z-teret (Manus).

Sinteza je ukazala na tri ključna problema sa prvobitnim nacrtom v2.2:

**Oslanjanje na kolonu `daily_scores.rhr_avg`, koja uopšte nije RHR.** To je blokator (1) iznad. Formula je zamalo iskoristila kolonu čije se značenje u praksi tiho udaljilo od onoga što joj ime sugeriše.

**Mešanje fizičke aktivnosti i položaja tela (posturalne komponente) sa stresnim signalom u jedinstvenu sirovu delta vrednost pulsa.** Puls u stojećem položaju je oko ~10 bpm viši nego u ležećem. Dan u kom se više stajalo bi stoga generisao prividno povišen rashod koji zapravo nema veze sa vegetativnim stresom. Integracija sirovih podataka ne može da razdvoji ova dva faktora.

**Gubitak vremenske strukture dana na nivou dnevnog proseka.** Četiri sata neprekidnog rada pod stresom i jedan kratak, oštar skok pulsa praćen sa 14 sati mira daju potpuno isti dnevni prosek odstupanja. A fiziološki, to su sasvim različita stanja.

Taj nacrt je sačuvan u repozitorijumu pod nazivom `ENERGY_BANK_V2_2_DRAFT.md` sa oznakom SUPERSEDED. Čuvam ovakve fajlove iz istog razloga kao i procene izvodljivosti iz Faze 1: formula koju sam danas odbacio ponovo će mi izgledati sasvim logično za tri meseca, kada zaboravim konkretne razloge zašto ne radi.

Napomena o samom pregledu pomoću više modela, jer je taj proces dovoljno neobičan da ga pomenem. Posle petog modela predlozi su počeli da se ponavljaju; šesti (GLM 5.1) je dodao svega četiri zaista nove i primenljive tačke, nakon čega sam se zaustavio. Svaki sledeći krug bi verovatno doneo samo sitne stilske ispravke i gomilu teksta. Taj šablon je dovoljno jasan da ga zabeležim kao heuristiku: pregled na 3–4 modela je koristan, 5–6 donosi opadajuće rezultate, a preko toga je gubljenje vremena na sitnice (bikeshedding). Pravi korak nakon što se dostigne tačka zasićenja jeste prelazak na implementaciju ili konsultaciju sa stručnjakom, a ne traženje mišljenja od još jednog modela.

## Formula koja ga je zamenila

Kanonska formula v2.2 jeste **časovna održana z-vrednost pulsa iznad praga na osnovu individualne bazne linije budnosti**:

```text
sustained_hr_load[d] = Σ_h max(0, hr_z_hour[h] − Z_THRESHOLD)
                       for h ∈ awake_window[d]
                       only if hr_coverage_hours ≥ MIN_COVERAGE

hr_z_hour[h] = (hour_hr[h] − baseline_hr_awake[d])
             / sd_hr_awake[d]    # MAD-based, floored

hour_hr[h] = median of 5-min minima within hour h
```

Svaki deo ove formule rešava jedan od tri nalaza revizije:

**Medijana 5-minutnih minimuma za svaki sat, a ne prosek.** Minuti provedeni stojeći se odražavaju na maksimumima, pa medijana minimuma čuva osnovni nivo vegetativnog opterećenja za svaki sat. Posturalni šum prestaje da izgleda kao stres.

**Z-smeštaj (z-score) u odnosu na ličnu bazu, a ne sirovi bpm.** Puls od npr. 75 otkucaja u minuti znači potpuno različite stvari u zavisnosti od nivoa kondicije. Z-score normalizuje individualni bazni nivo, dok donji prag MAD-a (3 bpm) sprečava da z-vrednost ode u beskonačnost kod korisnika sa prirodno uskim opsegom pulsa.

**Počasovni integral, a ne dnevni prosek.** Dnevni prosek bi izjednačio četiri sata kontinuiranog napora od +10 bpm sa jednim kratkim skokom praćenim sa četrnaest sati odmora. Počasovni integral čuva vremensku strukturu: računaju se samo oni sati koji su zaista odstupili od norme. Početna vrednost `Z_THRESHOLD = 0.5` je konfigurabilni parametar (`settings.energy.z_threshold`), a ne hardkodovana konstanta. Kod kognitivno zahtevnog rada za stolom, puls može sistematski biti u opsegu z = 0,5–0,8 a da to ne predstavlja vegetativni stres, pa je fino podešavanje ovog praga stvar kalibracije, a ne izmene koda.

Dve vrednosti se upisuju u `components` JSONB radi transparentnosti. U formuli rashoda koristi se samo `sustained_hr_load_z`, ali revizijski log čuva i `hr_overshoot_bpm_hours = Σ max(0, hour_hr[h] − baseline_hr_awake)` u sirovim jedinicama. Ova druga brojka je pogodna za prikazivanje korisniku u vidu razumljive rečenice: „Puls vam je bio oko 8 bpm iznad normale tokom 4 sata.“ Ove dve vrednosti su povezane, ali nisu redundantne.

## Klasifikovane zastavice umesto jedinstvene ocene

Pet zastavica se računa na osnovu z-transformisanih kanala, i svaka ukazuje na specifičan fiziološki proces:

```text
acute_stress[d]       = exists window <2h where hr_z_hour > +2
sustained_load[d]     = hr_z_hour > +1 sustained ≥4h consecutive
illness_signature[d]  = (temp_shift > +1) AND (resp_shift > +1) AND (hrv_drop > +1)
recovery_debt[d]      = overnight (hrv_drop > +1) AND (rhr_shift > +0.5)
parasympathetic_rebound[d] = (hr_shift > +1) AND (hrv_drop < −1)
```

Svaka zastavica utiče na različite delove sistema:

- **`acute_stress`** → bez akcije. Kratkotrajno stanje, nema potrebe da se zamara korisnik.
- **`sustained_load`** → napaja EnergyBank rashod (drain) kroz gorenavedenu formulu.
- **`illness_signature`** → **ne** uvećava rashod. Povišeni puls koji ova zastavica detektuje već je uračunat kroz `sustained_hr_load`; dodavanje faktora bolesti bi dovelo do dvostrukog računanja. Zastavica se prosleđuje na nivo donošenja odluke: ona prepisuje konačni tekst preporuke („telo se bori protiv infekcije, odmor je adekvatna reakcija“) i blokira AI predloge tipa „potrudi se više“ (push harder).
- **`recovery_debt`** → utiče na sledeću baznu spremnost za naredni dan (tema 4. dela).
- **`parasympathetic_rebound`** → isključivo interpretativna zastavica. Istovremeni skok pulsa i HRV-a je realan fiziološki fenomen: vagalni odskok[^vagal-rebound] nakon dugotrajnog stresa ili iscrpljujućeg treninga. Povišeni puls je ovde realan vegetativni trošak i ostaje zabeležen u rashodu, dok zastavica dodaje kontekst za interpretaciju („mešovito autonomno stanje, visok puls, visok HRV, najverovatnije faza oporavka“).

Razgraničenje između rashoda (drain) i interpretacije (preporuke) je ključno. Rashod je fiziološka cena dana. Preporuka je savet šta korisnik treba da radi sutra na osnovu te cene i tekućih trendova. Njihovo mešanje bi veštački naduvalo rashod tokom dana bolesti (jer je povišeni puls usled virusa već uračunat u formuli rashoda).

## Zašto u validaciji nema mesta subjektivnim ocenama

Pravilo koje je definisano u ovom dokumentu („subjektivni unos ne može da validira formulu za stres“) nije doneto kao dekret. Ono je nastalo tokom kratke petominutne diskusije.

Prvobitni plan za validaciju verzije v2.2 je uključivao svedene subjektivne izveštaje. Moja prva ideja, dok sam pravio nacrt sa asistentom, bila je da bi svakodnevno ocenjivanje na skali od 1 do 5 unelo previše šuma, ali da bi *ciljane* referentne tačke (sidra) mogle da funkcionišu: jedno dugme u Telegramu za „danas je bilo baš naporno“ i drugo za „danas je bilo neobično mirno“, korišćena svega nekoliko puta mesečno. Smatrao sam da bi 5–10 takvih visoko pouzdanih referentnih tačaka trebalo da imaju veću težinu u Pearsonovoj korelaciji nego 28 jednoličnih trojki na dnevnom slajderu. To je delovalo kao razuman kompromis između potpunog odsustva subjektivnih ocena i pretrpanog dnevnog dnevnika.

Pregledao sam taj nacrt i rekao asistentu otprilike sledeće: *„Ne dopada mi se ideja da ispitujemo korisnika. Ljudi lažu.“*

Prva reakcija asistenta bila je da predloži druge referentne tačke koje ne zahtevaju kucanje: događaje iz kalendara („let“, „intervju“, „lekar“), skokove temperature na zglobu (potvrđena bolest), treninge zabeležene u HealthKit-u (potvrđeno fizičko opterećenje), HRV sledećeg jutra (vegetativni ostatak koji korisnik ne može svesno da kontroliše) i latenciju uspavljivanja (fiziološki odgovor van svesne kontrole). Argument je glasio: ako ne možemo verovati ljudima da objektivno procene sebe, hajde da koristimo podatke koje senzori već beleže.

Odgovorio sam da kalendar ne rešava stvar. Apple Calendar se ne izvozi preko Health Auto Export-a, a uvođenje Google Calendar integracije samo radi kalibracije stresa bila bi loša i nepotrebna zavisnost za projekat zdravstvenih podataka. Time su otpale dve od pet referentnih tačaka. Preostale tri su upravo ove koje se danas nalaze u dokumentu `STRESS_MEASUREMENT.md`: odstupanje HRV-a sledećeg jutra od bazne linije kao primarni kanal, pomeraj RHR-a kao sekundarna provera i arhitektura sna kao tercijarni faktor.

Dakle, odluka da se izbace subjektivne ocene nije bila a priori stav. To je rezultat kratkog dijaloga koji je počeo od „hajde da dodamo jedno dugme za brzu ocenu“, a završio se sa „koristićemo isključivo signale koje korisnik ne može svesno da generiše“. Mehanizam koji je preživeo sastoji se od četiri objektivna kanala i stroge rubrike za donošenje odluka.

Razlozi za ovakav pristup zaslužuju da se eksplicitno navedu:

Subjektivni dnevnici stresa su metodološki neupotrebljivi *kao kalibracioni signal*. Ljudi zaboravljaju da ih popune. Po automatizmu biraju ocenu „3“. Racionalizuju stvari unazad: „danas je bio rok za projekat, sigurno sam bio pod stresom, upisaću 4“. To je klasična pristrasnost potvrđivanja (confirmation bias) koja veštački uvećava Pearsonov koeficijent korelacije[^pearson-r] u smeru koji formula već predviđa. Formula koja se kalibriše na osnovu subjektivnih ocena, koje se pak prilagođavaju toj istoj formuli, predstavlja zatvorenu petlju bez spoljnog objekta provere.

Ovo pravilo važi strogo za **validaciju fizioloških formula**. Ono ne znači da subjektivni unos uopšte nema mesto u sistemu. Ono znači da subjektivni unos ne može da odlučuje o tome kolika će biti vrednost koeficijenta β. U 8. delu ćemo videti gde subjektivne ocene zapravo pripadaju: filtriranje jutarnjeg izveštaja, formiranje zdravih navika, označavanje specifičnih dana za kasniju analizu. Nijedna od tih funkcija ne kalibriše formulu. Ankete i validacija stresa žive u istoj bazi podataka, ali nikada ne utiču jedna na drugu.

Sistem validacije koristi isključivo objektivne signale koji već postoje u bazi. Nema ručnog unosa. Četiri kanala su rangirana po kvalitetu signala:

1. **Odstupanje HRV-a sledećeg jutra (HRV residual) (primarni kanal).** Pearsonov koeficijent korelacije (`sustained_hr_load[d]`, `overnight_HRV[d+1]`) u kliznom 30-dnevnom prozoru. HRV sledećeg jutra nije pod svesnom kontrolom. Na njega mogu uticati ponašanja (alkohol, kasni trening), ali pošto korisnik ne unosi vrednost ručno, post-hoc racionalizacija ne može da iskrivi rezultat. Očekivana vrednost: `|r| ≥ 0.3` sa **negativnim** predznakom (visoko stresno opterećenje → pad HRV-a sledećeg jutra) da bi se formula smatrala validnom za tog korisnika.
2. **Sledeće-morning RHR pomeraj (sekundarni).** Provera usaglašenosti sa kanalom 1. Ograničenje: RHR može fiziološki da promeni smer. Vagalni odskok nakon ekstremnog napora može doneti *niži* puls sledećeg jutra. Koristi se isključivo za proveru konzistentnosti smera korelacije, a ne kao samostalan kriterijum prolaza.
3. **Degradacija arhitekture sna (tercijarni).** Dnevno vegetativno opterećenje predviđa duže vreme uspavljivanja (latenciju), više buđenja tokom noći i smanjen procenat dubokog sna u prvoj trećini noći. Tri podkorelacije glasaju za usaglašenost smera korelacije.
4. **Stabilnost pri ponovljenom testu (sanity check).** Pokretanje iste formule za isti istorijski datum danas (dan d+1) i nakon nedelju dana (dan d+7). Rezultat `sustained_hr_load` ne bi smeo da se razlikuje za više od ≤1 z-jedinice, a vrednost banka za najviše ≤2 poena. Veća odstupanja znače da su ulazni podaci nestabilni ili da se formula prebrzo prilagođava nedavnom kontekstu (overfitting). Ovo je kodirano u Go testu (`TestBankConvergence`) kako tvrdnja o stabilnosti ne bi tiho pukla prilikom podešavanja parametara.

Za kanal 3 postoji specifičnost u vezi sa Apple Watch uređajima: poznato je da Apple Watch precenjuje trajanje dubokog sna (meša nepomičnost sa sporotalasnim snom). Za noći kada je Apple Watch odabran kao izvor podataka, težina parametra `deep_pct_first_third` se smanjuje, a pri glasanju za kanal 3 računaju se samo `sleep_onset_latency` and `sleep_awake`. Za noći kada se koriste Oura ili drugi uređaji istraživačke klase, glasaju sva tri podsignala. Ovo sprečava da poznata hardverska specifičnost senzora odbaci inače validnu kalibraciju.

## Rubrika validacije i odbijanje kalibracije

Validacija se pokreće pozivom na `/api/admin/stress-validation`. Nema tela zahteva, nema uvoza CSV fajlova. Čisto čitanje postojećih tabela. Operacija je idempotentna.

| Kanal 1 (HRV) | Usaglašenost kanala 2+3 | Akcija |
|---|---|---|
| `r ≤ −0.3` | Barem jedan od {RHR, san} se slaže u smeru korelacije | **Validirano**, β se može konfigurisati za tog korisnika |
| `−0.3 < r < −0.1` | Barem dva kanala se slažu u smeru korelacije | **Slab signal**, β ostaje na placeholder-u, postavlja se zastavica `calibration_weak`, provera se ponavlja nedeljno |
| `\|r\| < 0.1` na kanalu 1 | n/a | **Neodređeno**, najverovatnije usled nedostatka HRV podataka; β ostaje 0, postavlja se `data_quality_warn` |
| `r > 0` na kanalu 1 | n/a | **Pogrešan smer**, formula ne odgovara fiziologiji ovog korisnika; β se blokira, šalje se na ručnu proveru |

Unutar ove tabele važe tri ključna zaštitna pravila:

**Provera gustine HRV podataka.** Kanal 1 zahteva minimalni broj uzoraka. Apple Watch meri HRV na osnovu specifičnih događaja ili trigera. Korisnik koji nema naviku da radi vežbe disanja može imati svega 0–2 noćna merenja nedeljno. Ako je broj uzoraka (`count(overnight HRV samples)`) u 30-dnevnom prozoru manji od 15, kanal 1 se označava kao `cold` i algoritam se oslanja na kanale 2+3+4, zahtevajući usaglašenost 2 od 3 kanala. Bez ove zaštite, računanje Pearsonovog r na tri ili četiri tačke generisalo bi statistički šum koji bi sistem mogao pogrešno protumačiti kao validan signal.

**Tretiranje neslaganja.** Sam kanal 1 nije dovoljan. Ako kanal 1 kaže `r ≤ −0.3`, ali se i kanal 2 (RHR) i kanal 3 (arhitektura sna) ne slažu u smeru korelacije, status se spušta na `weak` bez obzira na vrednost r. Rezultat gde jedan kanal ima jaku korelaciju ali mu dva druga kanala direktno protivreče najverovatnije je posledica statističke anomalije ili greške u merenju, a ne realne fiziologije.

**Pogrešan smer korelacije.** Vrednost `r > 0` se tretira kao „formula meri pogrešnu stvar za ovog korisnika“, a ne kao znak da treba „jače zategnuti parametre dok r ne postane negativan“. Slučajevi sa pogrešnim smerom korelacije se preusmeravaju na ručnu proveru.

Svrha ove rubrike je da sistem **odbije automatsku kalibraciju** kada je signal slab ili kontradiktoran. Podrazumevano ponašanje je `β_effective = 0`, dok se `sustained_hr_load_z` i dalje beleži u `components` radi audita. Prebacivanje na `settings.energy.stress_drain_enabled = true` se vrši isključivo nakon što rubrika vrati status `validated`.

## Šta nam JSONB komponente omogućavaju da dokažemo kasnije

Dizajn verzije v2.2 upisuje dve vrednosti u `components`, iako formula za rashod koristi samo jednu: `sustained_hr_load_z` (kanonski unos) i `hr_overshoot_bpm_hours` (ulaz iz odbačenog nacrta, sačuvan za ručnu analizu i poređenje kohorti). Obe vrednosti ostaju u bazi sve dok analiza na nivou kohorti ne pokaže da je jedna od njih sasvim dovoljna.

Kroz šest meseci, kada treći ili četvrti korisnik nakupi dovoljno podataka da formira upotrebljivu distribuciju, moći ćemo na osnovu podataka sa diska da odgovorimo na pitanje: „Da li je kanonski signal trebalo da bude zasnovan na z-pomeraju ili na bpm·satima?“ Trenutna arhitektura ne nameće odgovor unapred; njen jedini zadatak je da obezbedi da obe brojke ostanu tačne i dostupne za analizu.

Upravo to u praksi znači princip „bez netransparentnih ocena“. To ne znači odsustvo konačne brojke na ekranu. Brojka postoji i ona varira. Suština je u tome što iza svakog broja stoji jasan revizorski trag koji bilo koji drugi istraživač može ponovo da rekonstruiše i izračuna.

## Šta nedostaje u ovom članku

Vredi iskreno istaći dva nedovršena zadatka, umesto da ih prećutimo.

**Nadzor formule u produkciji.** Specifikacija opisuje kako izračunati `sustained_hr_load`, kako ga validirati i filtrirati, ali skoro uopšte ne govori o tome šta treba nadgledati nakon što koeficijent β postane veći od nule. Bez brojača za dane sa nedovoljnom pokrivenošću podacima, praćenja statusa kalibracije po kanalima, tekuće vrednosti Pearsonovog r i distribucije aktiviranih zastavica, nemoguće je razlikovati situaciju u kojoj formula radi ispravno i ćuti jer korisnik stvarno nema stresne dane, od situacije gde formula tiho ignoriše većinu dana zbog nedovoljne pokrivenosti podacima. Ovaj zadatak se nalazi u backlog-u i još uvek nije implementiran, jer koeficijent β trenutno nije aktiviran ni za jednog korisnika.

**Mišljenje nezavisnih stručnjaka.** U ovom članku se pozivam na Marka Altinija ([HRV4Training](https://hrv4training.com)) kao fiziologa čije su kritike uticale na odluku da se izbegavaju netransparentne ocene. Sledeći logičan korak, nakon analize pomoću šest LLM modela, jeste slanje ove kanonske formule profesionalnom fiziologu sa direktnim pitanjem: da li počasovna z-vrednost pulsa u odnosu na individualni MAD prag budnosti ima smisla kao proksi za vegetativnu potrošnju energije, s obzirom na dostupne signale? Imam kreiran zadatak u Todoist-u za ovo, ali ga još uvek nisam realizovao. Delom iz oklevanja, a delom i zato što će pitanje postane jasnije i zrelije kada koeficijent β bude preliminarno kalibrisan na realnim podacima.

## Prava lekcija

Stres je metrika koja se najčešće pogrešno interpretira na potrošačkim nosivim uređajima, a ujedno i metrika za koju najviše želim da bude apsolutno tačna u ovom sistemu. Ovaj redizajn je napravljen kako bi se eliminisala tri tipična načina kvara koji su prisutni u ovoj oblasti: sažimanje celokupnog fiziološkog spektra u jednu ocenu, kalibracija na osnovu subjektivnih dnevnika i tiho generisanje vrednosti kada nema dovoljno ulaznih podataka.

Prethodni članak se bavio poverenjem u tišinu formule. Ovaj se bavi poverenjem u *odluku* sistema. U to da znamo šta svaka zastavica znači, gde se usmerava i na kakvim dokazima sistem zasniva svoje tvrdnje.

Do sada je ovaj serijal pratio kako server uči da formira svoja mišljenja: o ulaznim podacima, kolonama, ciljevima, formulama i odlukama koje te formule smeju da donesu. Sledeći članak nastavlja tamo gde smo stali. Kada server jednom stekne pravo na sopstveno mišljenje, šta je iOS klijentu dozvoljeno da uradi sa njim? Kratak odgovor glasi: znatno manje nego što bi programersko iskušenje moglo da sugeriše.

[^hrv]: Varijabilnost srčanog ritma (Heart Rate Variability). Fluktuacije u milisekundama između uzastopnih otkucaja srca. Paradoksalno, *veća* varijabilnost je bolja: ujednačen rad srca poput metronoma ukazuje na dominaciju simpatičkog nervnog sistema (stres, bolest, umor), dok srce koje slobodno prilagođava tempo ukazuje na dominaciju parasimpatikusa i uspešan oporavak. HRV je kanonski marker vegetativnog stanja u savremenim istraživanjima nosivih uređaja.
[^mad-sd]: Standardna devijacija procenjena preko medijanskog apsolutnog odstupanja (Median Absolute Deviation), umesto klasične formule (koren prosečnog kvadratnog odstupanja od aritmetičke sredine). Klasična standardna devijacija je izuzetno osetljiva na ekstremne vrednosti (outliers); samo jedna anomalija je može dvostruko uvećati. SD zasnovana na MAD-u uzima medijanu apsolutnih odstupanja od medijane i množi je sa 1,4826 kako bi se procenila standardna devijacija pri normalnoj distribuciji. Otporna je na ekstremne skokove kakve senzori nosivih uređaja redovno generišu (greške u merenju, specifični izolovani događaji).
[^vagal-rebound]: Autonomno stanje nakon stresa u kojem je puls i dalje povišen, ali je *istovremeno* i HRV povišen iznad baznog nivoa. Vagusni nerv prekomerno reaguje pokušavajući da uspostavi kočnicu nakon dužeg perioda simpatičke aktivnosti. Fiziološki je realan fenomen, čest nakon intenzivnog treninga ili dugotrajnog mentalnog napora, i lako se može pogrešno interpretirati ili kao „još uvek pod stresom“ (zbog visokog pulsa) ili kao „potpuno oporavljen“ (zbog visokog HRV-a) ako se analizira samo jedan od tih signala pojedinačno.
[^pearson-r]: Pearsonov koeficijent korelacije. Standardna mera linearne zavisnosti između dve numeričke promenljive, sa opsegom od −1 (potpuna inverzna korelacija) preko 0 (nema linearne veze) do +1 (potpuna direktna korelacija). Za fiziološke podatke, vrednost `|r| ≥ 0.3` se konvencionalno smatra „stvarnim signalom vrednim pažnje“, dok je `|r| < 0.1` najverovatnije statistički šum.
[^eda-gsr]: Elektrodermalna aktivnost (takođe poznata kao galvanska reakcija kože). Provodljivost znojnih žlezda merena propuštanjem blagog napona između dve elektrode na koži. Direktan marker aktivnosti simpatičkog nervnog sistema: pošto su znojne žlezde stimulisane isključivo simpatičkim vlaknima, EDA prati uzbuđenje bez uticaja parasimpatikusa koji inače komplikuje merenje stresa na osnovu pulsa. Apple Watch nema ovaj senzor; Fitbit Sense, Whoop 4.0+ i specijalizovane istraživačke narukvice ga imaju.
[^bpm-hours]: Jedinica integrisanog povišenog pulsa: otkucaji u minuti pomnoženi sa satima trajanja. Ako je vaš puls bio 80 otkucaja u minuti dok je bazni RHR bio 60, akumulirali ste 20 bpm·sati za jedan sat takvog povišenog pulsa. Iako je mera intuitivno jasna, metodološki je problematična jer meša fizičke i posturalne skokove pulsa sa autonomnim stresom, zbog čega je kanonska formula prešla na z-ocenjeno počasovno opterećenje (vidi `[^mad-sd]`).
