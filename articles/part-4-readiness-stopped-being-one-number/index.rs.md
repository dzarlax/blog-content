---
title: "Kontrolna tabla zdravlja, Deo 4: Kada spremnost prestane biti jedan broj"
description: "Deo 4 mog dnevnika izgradnje Mojeg zdravstvenog kontrolnog panela: kako je revizija pet godina ličnih podataka invalidirala originalnu formulu spremnosti, zašto je naivna osnova pobedila svaki linearni model koji sam pokušao, i šta 'bez zbirnog rezultata' znači u praksi."
date: 2026-05-18
lastmod: "2026-05-21"
draft: true
tags: ["build-logs", "pet-projects", "systems-automation"]
series: "health-dashboard"
series_part: 4
cover: ""
toc: true
---

U delu 1 opisao sam originalni skor spremnosti:

```text
readiness = HRV_score * 0.40 + RHR_score * 0.30 + Sleep_score * 0.30
```

Bio je to koristan broj. Govorio mi je, svakog jutra, da li je nešto u podacima od sinoć delovalo neobično u odnosu na moju ličnu osnovu. Takođe se ispostavilo da meri pogrešnu stvar.

Ovaj deo je revizija koja je to otkrila, redizajn koji je iz toga proizašao, i trenutak kada je Faza 1 zatvorena bez da je proizvela ijedan model koji je nadmašio svoju naivnu osnovu po kriterijumu koji smo unapred postavili.

## Empirijska činjenica koja je pokrenula redizajn

Pokrenuo sam originalni skor protiv buduće fiziologije na celokupnom istorijskom skupu podataka. Prozor: `2021-01-01 → 2026-05-15`, 1961 dan. Konkretno: uporedite današnji `readiness` sa sutrašnjim izmerenim HRV, RHR i efikasnošću sna, i pitajte da li skor ima bilo kakvu prognozu.

Ne. Današnja spremnost uglavnom nema korelaciju sa sutrašnjim HRV, RHR ili snom. Interna konzistentnost istog dana je u redu (komponente se slažu međusobno), ali prediktivna moć u budućnosti nije prisutna. Skor funkcioniše kao *opis trenutnog stanja*, a ne kao *prognoza spremnosti za opterećenje*.

Ovo nije greška. Formula je metodološki pogrešno nazvana. Redizajn se bavi tim nedostatkom, a ne težinama.

Paralelna saznanja proizašla su iz iste revizije, ova o EnergyBank v1 (tema dela 5): na 387 parovanih dana bila je **pogrešno potpisana** u odnosu na HRV sledećeg dana (r=−0.149) i RHR sledećeg dana (r=+0.212). Pogrešno potpisano znači da je koncept netaknut, ali njegov cilj je pogrešno definisan. Verovatno je ono što je v1 zapravo uhvatio bilo produktivno opterećenje, a ne deficit oporavka. Deo 5 to prepoznaje.

## Šta bi podaci zapravo mogli podržati

Kad sam prestao da pitam "kako da poboljšam rezultat" i počeo da pitam "za šta je ovaj podatak predvidiv", ograničenja su se znatno smanjila.

Dnevni AR(1)[^ar1] na kandidatskim ciljevima je nizak: 0.07–0.28 u zavisnosti od metrike. Na trodnevnom pokretnom prozoru iste metrike rastu na 0.50–0.58. Ta razlika nije kozmetičko ublažavanje. To je mesto gde počinje predvidivost. Ispod ~0.5 AR(1), većina varijanse je šum merenja, a model uglavnom pamti vibracije senzora.

Presek HRV + san + walking_hr dostupan istog dana je **889 dana, 45% kalendara.** To je osnovni trening skup. Revizija je takođe otkrila anomalije koje su zahtevale eksplicitno rukovanje:

- **2024. godina sa prekidom unosa.** `walking_heart_rate_average` nedostaje za celu godinu. Isto važi i za HRV. RHR je delimično prisutan. Ista osnovna uzrok: promena konfiguracije Auto Export za zdravlje koju nikada nisam primetio u to vreme. Ovo je sada kodifikovano kao sopstveni `source_epoch` kako modeli ne bi tretirali prekid kao fiziologiju.
- **San u 2021. bio je samo grubi.** 322 dnevne Recovery redove u 2021. i ranom 2022. nisu podobni za ciljeve efikasnosti sna jer su podaci došli iz RingConn / iPhone Sleep Schedule bez praćenja faza (Teritorija delova 2 i 3). Pisac ih ispravno razlikuje od pravih noći van opsega.
- **`minute_metrics` ne čuva `walking_speed`.** Putanja segmenta hodanja na minutu je zatvorena; projekat koristi Apple-ov dnevni `walking_heart_rate_average` zbirni podatak.

Revizija je takođe otkrila da **Apple Health XML uvoz ne parsira `<Workout>` elemente.** Predstavljao je `export.zip` (149 MB kompresovano, 2.4 GB nekompresovano) koji je sadržavao 800 strukturiranih treninga od 2019. do 2026. godine. Baza podataka je imala 11. Podaci o 102 unosa sa endpointa za žive treninge iOS aplikacije bili su jedini strukturirani podaci o treninzima ikada uneti. Preostali podaci o spremnosti za trening (kanal "prava sportska spremnost") nemaju proizvodne podatke za računanje. Pisac podskora je dodeljen i emituje `eligible=false, reason='importer_gap'` dok uvozni kod ne nauči da parsira `<Workout>`.

## Od "pripremljenost-prvo" do "oporavak-prvo"

Revizija je poništila originalni okvir. Na ovom skupu podataka, projekat ne može biti sistem *pripremljenosti*: strukturirana istina o vežbanju koja je potrebna za pripremljenost nije tu. Ono što podaci podržavaju, sa merljivim signalom, jeste **dnevni oporavak + pasivna efikasnost**.

Novi oblik je pet podskora u tri sloja:

```
Core daily layer:
  1. Recovery Stability      → 3d-rolling sleep_efficiency
  2. Passive Efficiency      → 3d-rolling walking_heart_rate_average

Risk layer (parallel signals, different time horizons):
  3. Acute Risk              → HRV/RHR/sleep tail events, t+1..t+3
  4. Chronic Load            → sustained deterioration in Recovery Stability

Optional athletic layer (dormant):
  5. Performance Readiness   → walking workout HR residual
```

Dve arhitektonske odluke koje su došle sa ovim oblikom i ostale:

**Nema agregatnog broja pripremljenosti.** Svaki podskor odgovara na drugačije fiziološko pitanje. Smanjivanje ih u ponderisani prosek bi ponovo uvelo tačno isti način neuspeha zbog kojeg postoji redizajn: jedinstveni skor bez definisane ciljne vrednosti. Korisnički interfejs prikazuje dimenzije i sloj zasnovan na pravilima.

**Ciljevi su 3-dnevne vrednosti u pokretu ili verovatnoće događaja u okviru perioda, a ne pojedinačni dnevni podaci.** Dnevni AR(1) je ispod nivoa buke za metrike koje posedujem. 3-dnevni pokretni prozor je sloj gde modeli, u teoriji, mogu poboljšati performanse u odnosu na glatki naivni pristup.

## Faza 0: skladištenje i podobnost

Pre nego što bilo koji model može biti obučen, pisci su morali da landiraju i proizvedu iskrene oznake za celokupnu istoriju. Dodate su tri nove tabele: `target_snapshots`, `feature_snapshots`, `naive_baselines`. Četvrta, `source_epochs`, sadrži katalog granica ingest/metoda na kojima bi se baze ponovo resetovale.

Svaki ciljni zapis nosi:

- `target_value` (NULL ako nije podoban)
- `eligible` (bool)
- `eligibility_reason`, enum: `ok`, `sleep_data_missing`, `coarse_only_source`, `no_walking_hr`, `baseline_warmup`, `event_window_data_missing`, …
- `data_coverage` JSONB sa pokrivenošću po izvoru koja je uticala na odluku
- `source_epoch` (`initial`, `source_2024_gap`, `source_2025_current`, …)

`unknown` je validan izlaz. Nedostajući podaci za dane se ne popunjavaju. Popunjavanje sistematski uvija evaluaciju upravo na danima koji su važni: putovanja, bolest, odmor. Model koji se ocenjuje na popunjenim oznakama je model sa udobnim skupom testova koji ne odražava stvarnost.

Nakon prolaska kroz celokupnu istoriju, brojevi izgledaju ovako:

| Sub-score | target_kind | podobno (`ok`) | nepodobno (glavni razlog) |
|---|---|---|---|
| Stabilnost oporavka | rolling_3d | 650 | sleep_data_missing 896 |
| Pasivna efikasnost | rolling_3d | 891 | no_walking_hr 1070 |
| Akutni rizik | event_t1_t3 | 1482 (27.5% pozitivno) | baseline_warmup 337 |
| Akutni rizik | event_strict_t1_t3 | 1482 (2.3% pozitivno) | baseline_warmup 337 |
| Hronično opterećenje | chronic_label | 469 (17.5% pozitivno) | baseline_warmup 1191 |
| Hronično opterećenje | chronic_acute_density | 386 (**76.4% pozitivno**) | baseline_warmup 1191 |

Dve stvari koje treba zapamtiti pre bilo kakvog modeliranja. Prvo, `baseline_warmup` dominira Hroničnim opterećenjem jer mu je potrebno ≥30 podobnih rolling-3d Recovery redova u trenutnoj epohi izvora; jaz 2024. je uništio većinu 2024. i prelio u Q1-2025. Drugo, `chronic_acute_density` od 76.4% pozitivno je pogrešno podešen konstrukcijom. Prag od ≥3 akutnih OR događaja u 14-dnevnom prozoru je ispod očekivanog broja događaja s obzirom na osnovnu stopu od 27.5% (14 × 0.275 = 3.85). Faza 1 je ovo podesila na viši prag pre nego što je bilo koji model to dodirnuo.

## Faza 1: prvo spratovi, zatim modeli

Stvar koju sam želeo da izbegnem bio je standardni ML obrazac "obuci model, pobedi sa 50% tačnosti, proglasi pobedu". Bez ne-trivijalne osnovne linije, gotovo svaki klasifikator izgleda dobro na autocorrelated vremenskim serijama podataka.

Tako je Faza 1 počela sa naivnim osnovama. One su izračunate i sačuvane kao njihove sopstvene redove u `naive_baselines`. Četiri kandidata za kontinuirane ciljeve: `persistence_yesterday`, `rolling_7d_mean`, `rolling_30d_mean`, `ewma_45d`. Jedan za klasifikatore: `event_base_rate` (90-dnevna pokretna prethodna verovatnoća).

Kriterijum uspeha je postavljen pre nego što je bilo koji model pokrenut:

- **Kontinuirani ciljevi.** Model MAE[^mae] na primarnom hronološkom test[^chronological-split] od 70/30 mora nadmašiti **donju granicu CI** najboljeg naivnog osnovnog modela, sa bootstrap[^block-bootstrap] blokovima od 14 dana (čuva autocorrelation). Nadmašiti tačku procene nije dovoljno. To je statistički šum.
- **Klasifikatorski ciljevi.** Preciznost@recall=0.5[^precision-at-recall] **donja CI** mora premašiti podlogu preciznosti@recall=0.5 **gornja CI.** Intervali ne smeju da se preklapaju. Stratifikovani bootstrap[^stratified-bootstrap] (pozitivni i negativni uzorci odvojeno) radi očuvanja broja klasa na retkim oznakama.

Jedna suptilnost je dugo vremena ostala neprimećena. `persistence_yesterday` je izuzetno dobro ocenjen na svakoj oznaci klasifikatora: preciznost 0.785–0.947, AUC 0.829–0.979. To izgleda kao snažna osnova. Nije. Oznake su forward-window: `event_t1_t3` za datum `t` pokriva `t+1..t+3`; za datum `t+1` pokriva `t+2..t+4`. Dva od tri dana su zajednička između susednih oznaka. Ostanak u vremenu iskorišćava preklapanje oznaka, a ne predviđanje neviđene fiziologije. `chronic_label` izgleda 14 dana unapred; susedne oznake dele 13 od 14 dana, tako da ostanak trivijalno prenosi.

Iskrena osnova za klasifikator je `event_base_rate`. Ostanak u vremenu ostaje u izveštaju radi transparentnosti, ali nije merilo odluke.

## Šta su modeli uradili

Pet pokušaja u Fazi 1. Svi zatvoreni na naivnim baznim modelima.

**Stabilnost oporavka, `rolling_3d`.** Ciljani SD[^target-sd] 0.033. EWMA45[^ewma] podnožje MAE 0.0251 (CI donja 0.0231). Najbolji linearan model: Ridge α=100[^ridge], MAE 0.0246. Nije nadmašio 0.0231. Presuda: nema produkcioni model; EWMA45 je sloj produkcije.

**Pasivna efikasnost, `rolling_3d`.** Ciljani SD 4.226 bpm. EWMA45 podnožje MAE 3.1911 bpm (CI donja 2.9263). Najbolji linearan model: Ridge α=100, MAE 3.0783 bpm. Nije nadmašio 2.9263. Presuda: isto kao i Oporavak.

**Akutni rizik, `event_t1_t3`.** 108 test redova, 21 pozitivan (0.194 osnovna stopa[^base-rate]). Podnožje preciznosti@R=0.5 = 0.273 (CI [0.193, 0.394]). L2 logistika α=0.1[^l2-logistic]: preciznost 0.229 (CI [0.200, 0.750]). CI se preklapaju, modelova donja CI ispod gornje CI podnožja. Nema kandidata.

**Hronično opterećenje, `chronic_label`.** 97 test redova, 30 pozitivnih. Podnožje preciznosti@R=0.5 = 0.850 (CI [0.682, 1.000]). L2 logistika α=0.01: preciznost 0.750 (CI [0.593, 1.000]). CI se preklapaju. Presuda: nema modela. Ali linearni model je proizveo AUC[^auc] 0.936 u poređenju sa podnožjem 0.794, jasnim razmakom u signalima rangiranja koji se nije prelio na pobedu u preciznosti pri podsećanju. Taj razmak je bio jedino mesto u Fazi 1 gde je nelinearnost bila testabilna hipoteza, a ne ML-hopium, pa sam uradio još jedan proboj.

**Hronično opterećenje, `chronic_label`, GBM proba.** Zamrznuta 16-ćelijska mreža: max_depth × learning_rate × n_estimators × min_samples_leaf, alfa odabran na unutrašnjem trening/validaciji. Najbolja ćelija na validaciji: md=3, lr=0.1, n=100, leaf=10, preciznost na validaciji@R=0.5 od 0.867. Na testu: preciznost 0.714 (CI [0.577, 0.889]), AUC 0.915. Nije prešao podnožje. Prethodno najavljeno pravilo zaustavljanja aktiviralo se: nema GBM[^gbm] na `chronic_acute_density` ili `acute_risk`. Te su imale slabiji linearni AUC. Faza 1 zatvorena.

**Hronično opterećenje, `chronic_acute_density`.** Nakon ponovnog podešavanja praga (Faza 0 je imala pogrešno kalibrisan na 76% pozitivnih), 104 test reda, 3 pozitivna. Podnožje preciznosti 0.042. L2 logistika α=0.01: preciznost 0.020. Model je značajno **gori** od podnožja; CI se ne preklapaju na pogrešnoj strani. Model je rangiran gore od kalibrirane osnovne stope pri podsećanju = 0.5. Nema kandidata.

Pet pokušaja. Pet presuda "nema produkcioni model, naivni sloj pobeđuje". Na prvi pogled to deluje kao neuspeh. Nije, u smislu koji je važan.

![Trends section listing the four active sub-scores](trends-subscores.png)  
*Stabilnost oporavka, Pasivna efikasnost, Akutni rizik, Hronično opterećenje: četiri produkcijska podskora. Svaka kartica nosi svoj status; kontrolna tabla ih ne spaja u jedan broj.*

## Čitanje rezultata iskreno

Ono što je Faza 1 proizvela bilo je odbranjivo **oblik sistema proizvodnje**:

- **Kontinuirane ciljeve** pruža EWMA45 u proizvodnji. To nije zamenska oznaka. To je odabrani model, validiran protiv strožeg kriterijuma nego što su većina ocena za potrošačku opremu ikada ocenjivale. Činjenica da linearni i stablo modeli nisu mogli da ga poboljšaju na trenutnom hronološkom repu znači da je EWMA45 pravi model za odnos signala i šuma ovih podataka.
- **Klasifikator ciljeva** pruža `event_base_rate`. Ista logika.
- **Sub-ocjene oporavka i pasivnih rezultata su opisne, a ne prediktivne.** One govore korisniku gde su se njihovi poslednja tri dana našli u odnosu na lični osnovni nivo. Ne pokušavaju da predviđaju sutra.
- **Akutni rizik u OR formi iznosi 27,5% osnovne stope**, što je bučna uzbuna. Stroža varijanta (HRV I RHR istog dana) je na 2,3% sa 9 pozitivnih u testnom odeljku od 401 reda. Operativno informativno ako je kalibrisan; statistički trenutno previše retko za model.

Postoji realna mogućnost, označena u svakoj studiji izvodljivosti, da je neuspeh u opsegu, a ne u signalu. Hronološki testni rep (2026-01 → 2026-05) ima 21 akutni pozitivan, dok su raniji meseci imali 30+. Osetljivost na pomeranje napred na `chronic_label` pokazuje preciznost od 0,30 do 1,00 tokom meseci, što deluje kao sezonskost ili zavisnost od režima, a ne kao beskorisna oznaka. Kriterijum je i dalje "pobediti podlogu na najnovijim podacima koje bi sistem proizvodnje zapravo ocenio", jer je to rep koji vidi živi sistem. Pričajte iznova kada se nakupi više pozitivnih.

## Zašto čuvam verdicte u repozitorijumu

Svaki pokušaj Faze 1 završio je kao Markdown dokument pored koda: `READINESS_REDESIGN_PHASE1_PASSIVE_FEASIBILITY.md`, `..._RECOVERY_FEASIBILITY.md`, `..._CHRONIC_LABEL_FEASIBILITY.md`, `..._CHRONIC_LABEL_GBM_PROBE.md`, `..._ACUTE_RISK_FEASIBILITY.md`, `..._CHRONIC_DENSITY_FEASIBILITY.md`. Oni su automatski generisani iz analiza skripti, sa zamrznutom metodologijom i jednim pasusom verdicta na dnu.

Dva razloga koja su važna:

1. **Ponovo pokretljivo.** Kada se akumulira više pozitivnih rezultata, ne moram da se sećam koji je bio prag. Skripta ponovo generiše fajl. Verdict će se automatski ažurirati.
2. **Iskreno sa sobom.** Model koji sam odbio u maju 2026. ponovo će izgledati interesantno za tri meseca. Zamrznuti kriterijum u dokumentu je ono što me sprečava da ga tiho opuštam.

Ista logika važi i za katalog izvora-epoh. 2024. HRV jaz je dokumentovan; 2022. strogi rast stope događaja (5,7% naspram 1–2% drugde, moguće infekcijsko klaster) je označen za narativni pregled pre nego što bilo koji model trenira na tim osobinama. Ako bih retroaktivno objasnio 2022. kao "Mislim da sam bio bolestan u julu", to objašnjenje bi tiho iskrivilo buduće modele.

## Prava lekcija

Originalni skor spremnosti bio je jedan broj koji je kombinovao tri signala. Redizajnirani sistem je pet podskora koji se postepeno smanjuju u kombinaciji. To je promena.

Prethodni članak bio je o poverenju u izvor iza svake kolone. Ovaj je o poverenju u *cilj*. Biti u stanju da kažemo "ovo je ono što pokušavamo da predvidimo, ovo je podnožje koje model mora da nadmaši, i evo šta se desilo kada su modeli pokrenuti". Izlaz izgleda manje impresivno nego jedan siguran broj. Takođe je manje verovatno da će biti lepo formatirana laž.

Sledeći članak nastavlja paralelno otkriće iz revizije: da je EnergyBank v1 bio pogrešno potpisan u odnosu na HRV sledećeg dana, i šta je bilo potrebno da se banku redizajnira iz dnevnog snimka u stanje mašine koje nosi dugove preko dana bez laganja o nedostajućim senzorima.

[^ar1]: Jednodnevna autokorelacija unapred. AR(1) je korelacija između današnje vrednosti i jučerašnje vrednosti tokom cele istorije. Vrednosti blizu 0 znače da je signal uglavnom šum iz dana u dan; vrednosti blizu 1 znače da je danas već određen sutra. Za metrike zdravlja, AR(1) iznad približno 0,5 je tačka od koje predviđanje postaje pravi zadatak, a ne samo vežba u pamćenju vibracija senzora.
[^block-bootstrap]: Metod resamplovanja za podatke vremenskih serija. Standardni bootstrap meša pojedinačne podatke i prekida svaku vremensku korelaciju između uzastopnih dana, čime uništava strukturu autokorelacije koju skup podataka za testiranje nasleđuje iz stvarnog sveta. Block bootstrap uzorkuje *susedeće blokove* dana (ovde 14-dnevne blokove) tako da se autokorelacija unutar svakog bloka sačuva.
[^precision-at-recall]: Preciznost (deo označenih dana koji su zaista bili pozitivni) merena na pragu koji hvata polovinu pozitivnih (recall = 0,5). Standardna metrika kompromisa za klasifikatore sa retkim događajima: lako je postići visoku preciznost označavanjem samo nekoliko očiglednih slučajeva (nizak recall), i lako je postići visok recall označavanjem svega (niska preciznost). Preciznost@recall=0,5 fiksira poređenje na fiksnoj osetljivosti.
[^mae]: Prosečna apsolutna greška. Prosečna vrednost `|predicted − actual|` za sve tačke testa. Standardna regresiona mera: niža je bolja, jedinice odgovaraju jedinicama cilja. Manje kažnjavanje velikih grešaka u poređenju sa RMSE (koji kvadrira greške pre prosečavanja).
[^chronological-split]: Razvrstavanje podataka po vremenu za treniranje i testiranje. Trenirajte na prvih 70% dana u hronološkom redosledu, testirajte na poslednjih 30%. Ključno za podatke vremenskih serija, jer mešanje dana pre razdvajanja bi otkrilo buduće informacije u trening (model bi učio iz "dana pre" datum testa, što je nerealno u vreme predviđanja).
[^stratified-bootstrap]: Bootstrap koji ponovo uzorkuje pozitivne i negativne klase odvojeno, očuvavajući originalne proporcije klasa u svakom ponovnom uzorku. Bez stratifikacije, bootstrap uzorak iz skupa podataka sa 5% pozitivnih može povremeno imati nula pozitivnih, što čini preciznost nedefinisanom i narušava interval pouzdanosti.
[^target-sd]: Standardna devijacija same ciljne promenljive, u jedinicama skupa za testiranje. Postavlja prirodnu skalu za "koliko je dovoljno dobro"; MAE od 0,025 u odnosu na cilj sa SD od 0,033 znači da je prosečna greška modela uporediva sa jednom standardnom devijacijom osnovnog signala.
[^ewma]: Eksponencijalno ponderisani pokretni prosek. Osnova za izravnavanje gde noviji dani dobijaju veću težinu od starijih; "45" u EWMA45 označava efektivni poluživot (~45 dana, nakon kojih je doprinos jednog dana opao na polovinu svoje originalne težine). "Naivna osnova" za predviđanje vremenskih serija koja je zaista teško nadmašiti bez pravog modela.
[^ridge]: L2-regulisana linearna regresija. Obična linearna regresija, ali sa dodatom kaznom za velike vrednosti koeficijenata: `loss = MSE + α · Σβ²`. `α=100` je jačina regularizacije odabrana na validacionom skupu. Veći α znači jači pritisak na manje koeficijente i manje preprilagođavanje. Standardna osnova pre nego što se pristupi nelinearnim modelima.
[^base-rate]: Udeo pozitivnih primera u skupu podataka. Trivijalni klasifikator "uvek predviđa najčešće klasu" postiže tačnost jednaku osnovnoj stopi, pa bilo koji netrivijalni klasifikator mora jasno da poboljša ovu osnovu. Osnovna stopa od 19,4% znači da je otprilike 1 od 5 dana bilo pozitivno.
[^l2-logistic]: Logistička regresija (linearni klasifikator koji daje verovatnoće putem logističkog sigmoida) sa istom L2 penom kao i Ridge regresija na koeficijentima. Standardna početna tačka za binarnu klasifikaciju pre stabala i neuronskih mreža.
[^auc]: Područje ispod krive karakteristične funkcije primanja. Metrika rangiranja: verovatnoća da model dodeli višu ocenu nasumičnom pozitivnom nego nasumičnom negativnom. 0,5 je nasumično rangiranje, 1,0 je savršeno. AUC meri da li je *redosled* modela tačan; precision@recall=0,5 meri da li je *prag* tačan. Ove dve stvari se mogu razlikovati, što je uradio `chronic_label`.
[^gbm]: Mašina za pojačavanje gradijenata. Model ansambla koji redom gradi mnogo plitkih stabala odluka, od kojih svako uči da ispravi greške prethodnih. Standardni "nelinearni osnovni model iznad logističke regresije"; ako GBM ne može da pobedi linearni model, verovatno problem nema nelinearni signal vredan iskorišćavanja na ovoj skali podataka.
