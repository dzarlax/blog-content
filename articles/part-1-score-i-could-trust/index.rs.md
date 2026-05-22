---
title: "Kontrolna tabla zdravlja, Deo 1: Ocena kojoj mogu verovati"
description: "1. deo mog dnevnika izgradnje zdravstvenog dashboarda: kako je jednostavan Apple Health prijemnik postao koristan tek nakon što su unos, sirovi podaci, obnavljanje keša i provere kvaliteta podataka postali važniji od same ocene."
date: 2026-05-18
lastmod: "2026-05-22"
draft: true
tags: ["build-logs", "pet-projects", "systems-automation"]
series: "health-dashboard"
series_part: 1
cover: ""
toc: true
---

Ovo je 1. deo serije o izgradnji mog samostalno hostovanog zdravstvenog dashboarda. Prva verzija nije bila projekat metodologije. Bila je to obična cev (pipeline): uzmi podatke iz Apple Health-a, POSTuj ih na svoj server, prikaži rezultat ujutru.

To zvuči jednostavno dok prvi loši podaci od neke loše noći ne stignu u Postgres. Ocena zdravlja je samo toliko pouzdana koliko je pouzdana putanja unosa ispod nje, a rana verzija ovog sistema me je uglavnom učila tu lekciju na teži način.

Jedan od najranijih načina kvara izgledao je ovako:

```text
insert: insert point heart_rate/2026-04-19 08:47:39 +0200: timeout: context deadline exceeded
POST /health/vitals 32.057s
```

Sa stanovišta telefona, sinhronizacija je neuspešna. Sa stanovišta servera, možda je već upisao deo payload-a. Sa stanovišta dashboard-a, sledeći broj spremnosti mogao bi biti zasnovan na pola unesenog dana. To je vrsta baga koji čini lepu grafiku aktivno štetnom.

U toj prvoj fazi još sam komitovao direktno u projekat. Pull request-ovi su došli kasnije, kada je sistem imao dovoljno površine da su pregled i eksplicitne tačke kontrole bili vredni dodatne ceremonije.

## Prva prava granica

Arhitektura koja je preživela je namerno dosadna:

```text
POST /health -> InsertRaw -> health_records -> 200 to client
                              |
                              v
                         InsertPoints
                              |
                              v
                    metric_points -> hourly_metrics -> daily_scores
```

Važna odluka je da `health_records` bude izvor istine. Neobrađeni JSON payload se čuva pre nego što se izvrši parsiranje, agregacija, ocenjivanje, AI sažeci ili obaveštenja. Sve što je ispod je izvedeno i može biti ponovo izgrađeno.

Ta jedna granica je promenila sistem. Neuspešan parser više nije bio incident gubitka podataka. Greška u računanju ocene postala je samo problem invalidacije keša. Sumnjiva vrednost na kontrolnoj tabli mogla je biti praćena do tačnog neobrađenog payload-a koji ju je proizveo.

Takođe je učinila API ugovor jasnijim. Prva trajna odgovornost servera nije "izračunati spremnost". To je "prihvatiti merenje bez gubljenja podataka".

![Dashboard heroj koji prikazuje spremnost, EnergyBank, i 30-dnevni sparkline](dashboard-hero.png)
*Glavni deo kontrolne table, ono što pipeline na kraju prikazuje. Ocena na levoj strani je indeks spremnosti (readiness score) koji sam pokušavao da učinim verodostojnim kroz osam delova ove serije.*

## Rezultati su stigli kasnije

Prvi rezultat spremnosti bio je namerno jednostavan:

```text
readiness = HRV_score * 0.40 + RHR_score * 0.30 + Sleep_score * 0.30
```

Svaki komponent je upoređivao nedavne vrednosti sa ličnom osnovom. To je bilo dovoljno da učini kontrolnu tablu korisnom, ali ne i naučno snažnom. To je bila heuristika, a ne validirani model za prognozu.

Ta razlika je važna. Nosivi proizvodi često skrivaju ovaj deo iza sigurnog broja. Ja sam želeo suprotno: svaki modul treba da nosi svoju etiketu poverenja. Neki delovi su heuristike usklađene sa stručnjacima. Neki su eksperimentalni. Neki su kandidati samo ako nadmaše naivnu osnovu na podacima koji su ostavljeni po strani. 

Rezultat je postao manje interesantan od pitanja koje ga okružuje: kakav bi dokaz učinio da verujem u ovaj broj sutra ujutru?

## Objašnjenja su došla pre AI

Prva objašnjenja nisu generisana od strane modela. To su bila pravila zasnovana na tačkama i kartice "Kako to funkcioniše": HRV[^hrv], puls u stanju mirovanja[^rhr], faze sna, SpO2[^spo2], VO2 max[^vo2max], respiratorni ritam, aktivnost i spremnost, svaki je imao jasan tekst povezan sa pravilima ocenjivanja i beleškama u literaturi.

To je bilo važno jer sistem je morao biti pregledan čak i kada je Gemini isključen. AI je došao kasnije kao drugi sloj: dublja proza ispod pravila zasnovanih na sekcijama, zatim generisanje po blokovima za Sleep, Yesterday, Recovery i Recommendation, keširano po hash-u unosa, tako da kasni uzorak HRV samo poništava blokove koji su zavisili od njega.

Pravilo proizvoda ostalo je isto: AI može da objašnjava i kontekstualizuje, ali ne zamenjuje determinističko objašnjenje. Ako Gemini kaže nešto čudno, numeričke tačke i beleške o metodu i dalje su tu da se raspravljaju.

## Keš nije istina

Sistem prvo čita keš jer dashboard ne može skenirati sirove podatke vremenskih serija pri svakom zahtevu:

- `metric_points` čuva parsirana merenja.
- `hourly_metrics` agregira podatke po satima i izvorima.
- `daily_scores` ih kombinuje u ocene za spavanje, HRV, puls u stanju mirovanja, aktivnost, kiseonik, disanje i spremnost.

Ali keš nikada ne sme postati izvor istine. Nakon što stignu novi podaci o zdravlju, server rekonstruiše pogođene datume direktno iz tabele `metric_points`. Kao sigurnosna mreža postoji odloženi (debounced) backfill. Potpuna rekonstrukcija može isprazniti izvedene tabele i ponovo ih izračunati iz sirovih merenja.

To zvuči kao detalj implementacije, ali to je razlika između otklanjanja grešaka u zdravstvenom proizvodu i otklanjanja grešaka u običnoj tabeli. Ako rezultat deluje pogrešno, potreban mi je put nazad do merenja, izvora, dnevnog intervala i verzije formule.

## Invalidacija keša je postala deo proizvoda

Priča o keširanju je prošla kroz sopstvenu mini-evoluciju. U početku je ponovna izgradnja delovala kao lak posao: isprazniti izvedene tabele i ponovo preračunati sve. To radi dok je baza podataka mala. Ali to prestaje da bude razuman korak kada produkciona tabela ima 4.695.057 redova u `metric_points`, a kontrolna tabla opslužuje više korisnika (zakupaca).

Rešenje je bilo da se invalidacija keša učini proporcionalnom promenama. Ako migracija utiče samo na mali skup redova za spavanje, ona treba da rekonstruiše samo te datume kroz istu putanju kroz koju prolazi i svež `/health` uvoz. To je ono što je ciljna putanja `UpsertRecentCache` uradila za migraciju `sleep_unspecified`: ponovo izgraditi pogođene datume kroz putanju uvoza, umesto pokretanja teškog `make backfill --force`.

Postojala su tri različita problema sa invalidacijom keša pod jednim imenom:

- **Sveži podaci**: nakon `POST /health`, odmah ponovo preračunati pogođene satne i dnevne redove, a zatim pustiti odloženi 48-časovni proces da popuni praznine.
- **Promene u formulama**: povećati `ScoreVersion` tako da se keširani redovi spremnosti tretiraju kao zastareli nakon promene pravila bodovanja.
- **Promene u reprezentaciji**: kada se značenje metrike promeni, poput izdvajanja neodređenog sna u `sleep_unspecified`, ažurirati izvorne redove i ponovo izgraditi samo one datume koji bi mogli biti pogođeni.

Kasnija greška u API-ju za spremnost istakla je istu tačku na drugačijem nivou. Server je izložio stabilne opsege spremnosti za odgovor na brifing, ali iOS sparkline je i dalje čitao `/api/readiness-history` i zadržao svoje pragove. Rešenje nije bilo "ažuriranje konstanti aplikacije". Rešenje je bilo da server postane jedini izvor istine za semantiku opsega na oba kraja.

To je postalo pravilo koje se ponavlja: ako izvedena vrednost može da preživi kod koji ju je proizveo, ona zahteva priču o invalidaciji. Ako dva klijenta mogu prikazati isti koncept, taj koncept mora imati jednog vlasnika.


Živa integracija je bila samo polovina priče. Sistem zdravlja koji počne danas nije baš koristan za osnove, trendove ili kalibraciju. Trebala mi je istorija.

Tada je na scenu stupio uvoznik Apple Health izvoza. iOS može izvesti veliki `export.zip` sa `apple_health_export/export.xml` unutar. Jedan reprezentativni izvoz koji sam pregledao bio je 149 MB komprimovan i proširen na `export.xml` od 2,4 GB. Server ima samostalni uvoznik, `cmd/import`, plus web tok za upload u Podešavanjima. Oba koriste isti `internal/applehealth` parser: streaming XML dekoder koji može da obradi `export.xml` fajlove od nekoliko gigabajta bez učitavanja celog u memoriju.

Putanja "Apple Health Auto Export" pomenuta iznad je aplikacija treće strane za iOS[^hae] koja radi po rasporedu i POST-uje podatke HealthKit[^healthkit] na konfigurisani HTTP endpoint. Tako je ovaj server prvi put počeo da prima podatke, pre nego što je postojao bilo kakav moj iOS kod.

Uvoznik mapira tipove zapisa HealthKit u iste interne nazive metrika koje koristi živa sinhronizacija, normalizuje Apple-ove procente zasnovane na razlomcima u skalu od 0 do 100 na kontrolnoj tabli, zapisuje tačke u serijama i podržava `--dry-run` za parsiranje bez dodira sa bazom podataka. Verzija CLI završava rekonstrukcijom zbirnih keševa i rezultata. Web verzija prati napredak, pokreće jedan uvoz po korisniku, i poništava opseg datuma uvoza.

Suptilni deo je bio rešavanje konflikata. Auto Export i Apple Health izvoz mogu pokrivati iste datume, ali nisu jednako autoritativni. Za istorijsku popravku, potpuni Apple Health izvoz je postao tačno merenje: prilikom uvoza preklapajućeg opsega, sistem uklanja Redove Auto Export za te datume i rekreira izvedene keševe. To sprečava da popunjavanje praznina postane duplikatno popunjavanje.

Ovaj razlaz je postao još jedna važna granica: Apple Health izvoz je kako pokrećem ili popravljam istoriju; živa sinhronizacija je kako održavam sistem ažurnim.

## Potrebe za usklađivanjem podataka o zdravlju potrošača

Sledeća lekcija je bila da "Podaci o zdravlju Apple" nisu jedan skup podataka. To je pregovarački proces između Apple Watch, iPhone, RingConn, uvoznika, sažetaka, fragmenata i ponekad zastarelih uređaja.

San je bio najjasniji primer. Ukupni broj sati sna može izgledati tačno dok je raspored faza pogrešan. Grubi zapisi sna mogu preklapati sa finijim fazama Apple Watch-a. Sažeci u ponoć mogu duplicirati prave fragmente. Izvor može emitovati `sleep_total` sa fazama, dok drugi može emitovati samo neodređeni blok sna.

Rešenje nije bila jedna pametna formula. Postao je skup malih pravila:

- odvojiti `sleep_unspecified` od faznog sna;
- preferirati Apple Watch nad iPhone-om nad ostalim izvorima kada to ima fiziološki smisao;
- razdvojiti prikaze grafikona drugačije od dnevnog bodovanja;
- sačuvati prethodni `daily_scores` red umesto da dozvoli da neispravan izvor sa jednim merilom obriše noć sa fazama sna.

To poslednje pravilo je oblik celog projekta: kada je kvalitet podataka nejasan, preferirajte eksplicitnu nesigurnost nad samouverenim oštećenjem.

## Kvalitetne zastavice pre modela ambicije

Na kraju, sloj za unos je narastao za tri sigurnosne ograde:

1. Odbaci fiziološki nemoguće vrednosti pre unosa.
2. Dodaj `quality` zastavicu na `metric_points`: `ok`, `impossible`, ili `suspect`.
3. Pokreni soft z-score[^z-score] reviziju za autonomne metrike u odnosu na rotirajuću ličnu baznu liniju.

U trenutnoj produkcijskoj tabeli, od 4.695.057 redova, 4.695.042 su `ok` i 15 su `suspect`. Primeri uključuju `respiratory_rate=34.5` na 2026-05-02 i `heart_rate_variability=186.22012` na 2026-05-10. Oni su dovoljno uverljivi da bi njihovo slepo brisanje bilo pogrešno, i dovoljno neobični da bi njihovo unošenje u baze bez pregleda bilo isto tako pogrešno.

Baze podataka sada filtriraju na `quality='ok'`. To je nateralo na povećanje verzije keš memorije spremnosti, jer je stara keš memorija računata pod drugačijim pravilima poverenja.

Ovo je neglamurozan deo izgradnje ličnog modela zdravlja. Možete provesti nedelju dana na dizajniranju boljeg rezultata, ali ako skok senzora ili duplirani segment sna prežive u bazi, rezultat je samo lepo formatovana laž.

## Zašto sam prerastao Health Auto Export

Health Auto Export je bio pravi početak. Davao mi je JSON payload-ove, zakazane izvoze i dovoljno pokrivenosti da naučim šta je serveru potrebno da bi postao.

Ali kada je server počeo da obraća pažnju na identitet izvora, vreme sinhronizacije, delimične dane, slučajeve spavanja i međusobnu proveru, generički eksportér je postao pogrešan sloj upravljanja (control plane). Taj preokret je Deo 2: prelazak sa "primanja svega što Health Auto Export šalje" na posedovanje sloja za unos sa native iOS aplikacijom.

## Prava lekcija

Kontrolna tabla je počela sa rezultatom, ali rezultat nije bio proizvod. Povjerenje je bilo.

Prva korisna verzija nije bila ona sa najboljom formulom spremnosti. Bila je ona gde sam mogao brzo da odgovorim na dosadne pitanje:

- Da li je telefon poslao podatke?
- Da li je server sačuvao sirovi payload?
- Koji izvor je proizveo ovu metriku?
- Da li je ova vrednost filtrirana, označena ili korišćena u osnovi?
- Mogu li da rekonstruisem izvedene tabele bez gubitka originalne opservacije?

[^hrv]: Varijabilnost srčanog ritma. Fluktuacije na nivou milisekundi u intervalima između uzastopnih otkucaja srca. Paradoksalno, *veća* varijabilnost je bolja: stabilan metronomski srčani ritam ukazuje na dominaciju simpatičkog nervnog sistema (stres, bolest, umor), dok srce koje slobodno menja tempo ukazuje na parasimpatičku oporavak. HRV je kanonski marker autonomnog stanja u savremenim istraživanjima nosivih uređaja.
[^rhr]: Osnovni srčani ritam. Srčani ritam izmeren tokom odmora, ideally tokom poslednjih sati noćnog sna. Porast tokom dana je klasičan znak bolesti ili preopterećenja; pad tokom nedelja ukazuje na poboljšanje kardiovaskularne kondicije.
[^spo2]: Zasićenje krvi kiseonikom. Procenat hemoglobina koji nosi kiseonik, mereno optički kroz kožu. Zdrave vrednosti u mirovanju kreću se u opsegu od 95–100%; trajni padovi ispod 92% tokom sna mogu ukazivati na apneju ili respiratorne probleme.
[^vo2max]: Maksimalna stopa potrošnje kiseonika tokom vrhunca vežbanja, u mL/(kg·min). Apple Watch procenjuje to na osnovu trajektorija srčanog ritma tokom hodanja i trčanja, a ne direktnim meranjem. Jak korelat sa kardiovaskularnom kondicijom i rizikom od smrtnosti od svih uzroka u longitudinalnim studijama.
[^z-score]: Broj standardnih devijacija koje vrednost zauzima od osnovne sredine. Z-vrednost od 2 znači "dva puta udaljenije od proseka u poređenju sa uobičajenim dnevnim varijacijama." Omogućava sistemu da uporedi devijacije preko različitih metrika sa vrlo različitim jedinicama (devijacija HRV od +2σ i devijacija RHR od +2σ su podjednako iznenađujuće, iako su skale bpm i ms nepovezane).
[^hae]: Health Auto Export. Aplikacija treće strane za iOS (nije moja izrada) koja periodično čita podatke iz HealthKit-a i šalje ih kao JSON na HTTP endpoint koji korisnik konfiguriše. Najraniji put za unos podataka za ovaj projekat; Drugi deo objašnjava zašto i kako je dodat nativni iOS klijent uz to.
[^healthkit]: Apple-ov okvir za čuvanje i pretraživanje podataka o zdravlju i fitnesu na iOS-u. Svi podaci sa senzora sa Apple Watch-a, uređaja treće strane za praćenje sna poput RingConn-a, i ručno uneti podaci prolaze kroz HealthKit na uređaju pre nego što bilo kakav izvoz stigne do servera.
