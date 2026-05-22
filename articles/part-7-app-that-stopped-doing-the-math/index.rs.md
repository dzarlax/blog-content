---
title: "Kontrolna tabla zdravlja, Deo 7: Aplikacija koja je prestala da računa"
description: "Deo 7 mog dnevnika izgradnje Mojeg zdravstvenog kontrolnog panela: kako je iOS klijent od čistog prenosioca podataka postao samo za čitanje prikazivač, zašto je svaka rekonstrukcija tokom procesa brisala logiku na klijentskoj strani umesto da je dodaje, i disciplina odbijanja 'samo jednog malog pravila' na uređaju."
date: 2026-05-18
lastmod: "2026-05-21"
draft: true
tags: ["build-logs", "pet-projects", "systems-automation"]
series: "health-dashboard"
series_part: 7
cover: ""
toc: true
---

Prvih šest delova ove serije bilo je o tome kako server uči da ima mišljenja. Vrata za unos, identitet izvora, podobnost za sub-bodove, granice verzije formule, rubrike za validaciju: svaki deo je zaslužio svoje pravo na broj. Kada je taj rad završen, na drugoj strani žice otvorilo se novo pitanje. Šta iOS klijent sme da radi sa tim brojevima?

Odgovor se ispostavio užim nego što sam očekivao kada sam počeo. Zanimljiv deo izgradnje mobilne aplikacije nije bio šta je dodato, već šta je *uklonjeno* iz nje, iznova i iznova, dok je server učio da svaki deo radi bolje.

Ovo je zapisnik izgradnje te oduzimanja.

## Šta je aplikacija bila u početku

Prvi commit-ovi `health-sync` nisu proizveli ništa što liči na kontrolnu tablu. Početni UI je imao tri prikaza: tab Podešavanja za URL servera i API ključ, tab Status koji prikazuje "Poslednja sinhronizacija: pre 2 minuta / Neuspešno (3 pokušaja)", i TabView za prebacivanje između njih.

```text
0db7c78 feat: initial UI — DesignSystem, SettingsView, StatusView, TabView
```

To je bilo to. Aplikacija je bila emiter. Pritisni "Sinhronizuj sada", ili sačekaj `HKObserverQuery` buđenje, prati ažuriranje reda statusa. Da bih zaista pogledao faze sna ili istoriju spremnosti, otvorio sam `health.dzarlax.dev` u Safariju i pročitao web kontrolnu tablu.

Ovo je bila namerno mala površina. Drugi deo pokriva detalje o unosu podataka. U tom trenutku, otvorena pitanja su bila "da li se snimci sna po segmentima preživljavaju novi pipeline?" i "da li `HKQueryAnchor`[^hkqueryanchor] resetuje nakon svakog neuspeha, a da ne duplira podatke?", a ne "kako treba da izgleda Activity tab?". Izgradnja UI-ja za podatke kojima još uvek nisam verovao bila bi prerano. 

Takođe, to je značilo da moram doneti pravu odluku pre dodavanja više ekrana: da li će iOS aplikacija uopšte biti pregledač, ili će Safari zauvek biti dovoljan?

## Odluka: native pregledač, a ne "otvori Safari"

Iskreni argument za "samo koristi web kontrolnu tablu" je da funkcioniše, server već govori JSON, i Safari je kompetentan. Većinu vremena taj argument pobedi.

Razlozi zbog kojih nije pobedio ovde, po redosledu koliko su zaista bili važni:

1. **Čitanje prilagođeno offline režimu.** Web kontrolna tabla zahteva krug putovanja pri svakom učitavanju stranice. Native aplikacija može keširati poslednji `/api/health-briefing` odgovor i prikazati ga odmah kada dodirnem ikonu u 06:50 sa jednom barom signala. Isto važi na avionima i na mestima gde je moja SIM u roamingu i HTTPS do kućnog servera je povremeno dostupan.
2. **Taktilna ravnopravnost sa ostatkom HealthKit-a.** Na iOS-u, zdravstveni podaci žive u aplikacijama sa native grafikama, gestovima prevlačenja, deljenjem na sistemskom nivou. Web stranica u Safari-ju ne deluje kao deo tog ekosistema. Ovo je uglavnom estetsko, ali estetika je važna na uređaju koji proveravaš svakog jutra.
3. **Widgeti i površine na zaključanom ekranu.** "Poslednja sinhronizacija · 142 poena" na zaključanom ekranu je moguća samo putem prave ciljne aplikacije. Isto važi za App Intents[^app-intents] (`SyncNowIntent` za Skripte / Siri).
4. **Pozadinska sinhronizacija.** Putanja `BGProcessingTask`[^bg-task] ipak zahteva ciljnu native aplikaciju, iz razloga unosa koji nisu povezani sa prikazom. Kada ta ciljna aplikacija postoji, ne prikazivati ništa u njoj delovalo je kao rasipanje resursa.

Komit gde je aplikacija prestala biti čist prenosnik i postala pregledač je jedna linija u git logu:

```text
b9f538e feat: native read-only dashboard, en/ru/sr localization
```

Pet tabova je stiglo u tom PR-u: Danas, San, Trendovi, Metri, Podešavanja. Izbor imena je usklađen sa serverom. To su iste sekcije koje prikazuje web kontrolna tabla, sa istim JSON krajnjim tačkama iza njih.

## Pravilo koje je učinilo ostali rad lakšim

Kada izgradite drugog klijenta preko API-ja koji takođe posedujete, gravitacija je uvek prema duplikaciji server logike. Imate podatke u ruci na uređaju, možete videti oblik grafikona, znate koja je boja statusa "dobre spremnosti". To su nekoliko linija Swift-a za dodavanje `readinessColor(for: Int)` pomoćnog koji živi pored prikaza.

Nisam ja napisao tog pomoćnog. Umesto toga, napisao sam polje odgovora servera:

```json
{
  "readiness_today": 78,
  "readiness_status": "good",
  "readiness_color_token": "ds.semantic.positive"
}
```

Pravilo koje je učinilo svaku narednu odluku lakom: **nema poslovne logike na klijentu.** Nema bodovanja spremnosti. Nema agregacije. Nema prioriteta izvora. Nema sleep dedup. Nema "ako je vrednost > 70, prikaži zeleno". Nema tabela za prevođenje imena metrika za prikaz. Nema interpretacije bilo koje vrste koju server već ne može da obavi.

Klijent radi četiri stvari:

- Prikazuje grafikone i liste iz JSON-a sa servera.
- Rukovodi navigacijom između ekrana.
- Upravljanje lokalnim stvarima: URL servera, API ključ u Keychain-u, istorija sinhronizacije (poslednjih 50), red za ponovni pokušaj za neuspešne payload-ove.
- Pričaju sa HealthKit-om na strani ingestije (Teritorija dela 2, zasebna uloga koja je arhitektonski odvojena).

Sve ostalo, svaka interpretativna slojeva, svako pravilo formatiranja koje bi teoretski moglo da varira po zakupcu ili verziji formule, živi na serveru. Kada nove metrike ili kopije stignu, nije potrebna ažuriranje aplikacije.

Ovo pravilo zvuči strogo na papiru. U praksi je uklonilo čitave kategorije bagova iz projekta. Web kontrolna tabla i iOS aplikacija ne mogu da odstupe jedno od drugog u pogledu onoga što "dobra spremnost" znači, jer ni jedan ni drugi nisu izvor te definicije.

## `ServerClient` je `@MainActor final class`, a ne `actor`

Prva ne-trivijalna prepreka u Swift 6 na koju sam naišao bila je vrsta `ServerClient`. Refleksivno sam je napisao kao `actor`[^swift-actor]. Konkurentni mrežni zahtevi, async/await svuda, delovalo je kao očigledno rešenje. Zatim ništa nije kompajlirano.

Projekat se gradi sa Swift 6 striktne konkurentnosti (`-strict-concurrency=complete`). Podrazumevana izolacija aktera za projekat je `MainActor`. To znači da je svaka `Decodable`[^decodable] konformnost koju generiše kompajler `@MainActor`-izolovana. `actor ServerClient` je sopstveni akter, nije MainActor, pa ne može da pozove te konformnosti ili pristupi MainActor-izolovanom stanju kao `KeychainStore.apiKey`[^keychain]. Svako mesto poziva je zahtevalo `await` i skok, a kompajler je odbio polovinu njih kao kršenje pravila između aktera.

Rešenje je bilo da `ServerClient` postane `@MainActor final class`. Naivno na početku ("ali zar glavna nit nije samo za UI?") dok ne shvatite da `URLSession.data()` oslobađa glavnog aktera dok čeka mrežu. Konkurentno preklapanje mreže se automatski održava; glavna nit je zadržana samo tokom dekodiranja JSON-a i isporuke rezultata, što su obe brze operacije.

{{< details summary="Prikaz deklaracije `ServerClient` (Swift, ~15 linija)" >}}

```swift
/// MainActor-isolated because the project's default actor isolation
/// is MainActor, which means every Decodable conformance synthesised
/// by the compiler is also MainActor-isolated. URLSession.data
/// releases the main actor while awaiting the network round-trip,
/// so concurrent requests still overlap on the wire.
@MainActor
final class ServerClient {
    static let shared = ServerClient()

    private let session: URLSession
    private let decoder: JSONDecoder
    private var cachedLang: String?

    init() {
        let config = URLSessionConfiguration.default
        config.httpAdditionalHeaders = ["Accept": "application/json"]
        self.session = URLSession(configuration: config,
                                  delegate: NoRedirectDelegate(),
                                  delegateQueue: nil)
        self.decoder = JSONDecoder()
    }
    // ... fetchDashboard, fetchBriefing, postHealth, etc.
}
```

Ništa ovde nije neobično osim `@MainActor` na vrhu. Iznenađenje je bilo otkriće da je prirodni izbor pravi kada prestanete da se borite sa kompajlerom.

{{< /details >}}

Ovo je dokumentovano u `CLAUDE.md` za iOS aplikaciju, jer je to vrsta odluke koju bi spoljašnji saradnik (ili budući ja) inače ponovo razmatrao svakih šest meseci.

## Dvoslojna lokalizacija i zašto slojevi smeju da se ne slažu

Aplikacija govori tri jezika: engleski, ruski, srpski. Isto važi i za web kontrolnu tablu. Isto i za Telegram izveštaj. Pitanje arhitekture bilo je: ko poseduje svaku jezičku poruku?

Razdvajanje koje je usledilo:

- **UI chrome** (etikete tabova, naslovi sekcija, dugmad, banneri za greške, redovi podešavanja) je lokalizovan na klijentu putem String Catalog[^xcstrings] (`Localizable.xcstrings`). Prati lokalitet iOS-a. iOS omogućava prebacivanje jezika po aplikaciji u Podešavanjima → Health Sync (omogućeno putem `UIPrefersShowingLanguageSettings`).
- **Sadržaj na serveru** (tekst za brifing, tekst upozorenja, nazivi sekcija, oznake metrika, tekstovi uvida AI) je lokalizovan **na serveru**. iOS aplikacija šalje `?lang=…`, a server vraća spremne za prikaz stringove. Vrednost jezika dolazi iz korisničkog `report_lang` podešavanja na serveru (`/api/settings`), a ne iz lokaliteta uređaja.

Dva sloja mogu da se ne slažu. Ako postavim `report_lang=sr` na webu, a moj telefon je na ruskom, iOS UI je na ruskom, a sadržaj brifinga je na srpskom. Ovo nije greška. To je namerno.

Razlog je što "jezik brifinga" i "jezik uređaja" odgovaraju na različita pitanja. Jezik uređaja je "koji jezik mi je udoban za navigaciju kroz aplikaciju". Jezik brifinga je "koji jezik mi je udoban za čitanje sopstvenih podataka o zdravlju". Taj se podešava jednom na serveru, prati me kroz web kontrolnu tablu, iOS aplikaciju i Telegram bot, i menja se samo kada eksplicitno odlučim da promenim jezik podataka o zdravlju.

Mešanje ta dva značilo bi ili da jezik brifinga prati lokalitet telefona (pa ne mogu da čitam engleski tekst o zdravlju na telefonu podešenom na ruski bez podešavanja), ili da lokalitet telefona prati podešavanje brifinga (što je pogrešno jer chrome OS-a treba da odgovara opštem korisničkom preferencijalnom jeziku uređaja). Podela ih košta jedan odeljak u SPEC-u i daje pravo da se više nikada ne objašnjavaju.

Dublja korist je to što katalogi `internal/health/i18n_*.go` servera predstavljaju jedini izvor istine za sadržajne stringove. Kada nova metrika dođe sa novim prikaznim imenom, nije potrebna ažuriranje aplikacije. Katalog se osvežava, API vraća nove stringove, a sledeće osveženje prikazuje ih.

## Refaktor luk: tri puta sam uhvatio klijenta kako računa

Pravilo "nema poslovne logike na klijentu" nije bio dekret koji sam savršeno sledio. To je bila disciplina koju sam morao ponovo uspostaviti tri puta, svaki put nakon što bih uhvatio deo poslovne logike koji je tiho narastao na uređaju.

### `AIInsightParser` (PR #12)

Tekst za AI briefing na jutarnjem izveštaju prvobitno je stigao kao jedan Markdown blob. Gemini-generisani tekst sa neformalnim oznakama sekcija ("**Sleep:** ...", "**Yesterday:** ..."). iOS aplikacija je morala da prikaže svaku sekciju pod sopstvenim sklopivim naslovom na kartici Danas.

Zato sam napisao `AIInsightParser`. Tokenizovao je blob, podelio na oznake sekcija, normalizovao razmake, oporavio se od neispravnog Markdown-a ako je Gemini bio kreativan. Radio je. Takođe je morao biti ažuriran svaki put kada se AI prompt malo promeni, jer oznake sekcija nisu bile deo stabilnog ugovora. Bile su samo ono što je Gemini slučajno emitovao pri određenoj reviziji prompta.

Prava ispravka je bila na serveru, a ne na klijentu. Deo 1 je to ukratko osvetlio: AI briefing se generiše i čuva *po bloku* u `ai_briefing_blocks`. SLEEP, YESTERDAY, RECOVERY, RECOMMENDATION kao odvojene redove ključem `(date, lang, block)`, keširani po ulaznom-hash-u tako da kasni HRV uzorak invalidira samo blokove koji su na njega zavisili. Kada je ta forma skladištenja postojala, API je mogao da vraća strukturirane blokove direktno:

```json
{
  "blocks": {
    "sleep": "...",
    "yesterday": "...",
    "recovery": "...",
    "recommendation": "..."
  }
}
```

Nije bilo potrebe za parsiranjem. PR #12 (`refactor(today): consume server-localized labels, delete AIInsightParser`) je potpuno uklonio parser. Klijent sada čita `blocks.sleep` i prikazuje ga. Ako Gemini reformuliše svoj izlaz sutra, skladište na serveru po bloku apsorbuje promenu; iOS aplikacija ne mora da zna.

Parser je bio ~150 linija Swift koda koje su postojale samo zato što ugovor servera još nije bio dovoljno strukturiran. Brisanje je delovalo kao mali refaktor. U stvari, to je bio trenutak kada je klijent priznao da tumačenje AI teksta nije njegov posao.

### Hardkodovana lista sekcija (PR #13)

Kartica Trends je prvobitno prikazivala hardkodovanu listu od tri podsekcije: Cardio, Activity, Recovery. To su bile tri kategorije koje je web kontrolna tabla imala na dan kada sam kopirao raspored. Ukucao sam ih kao Swift niz. Tap na red → push `CardioDetailView` / `ActivityDetailView` / `RecoveryDetailView`.

Nekoliko nedelja kasnije, web kontrolna tabla je dobila četvrtu sekciju (Readiness). iOS Trends kartica nije. Klijent nije znao za to jer je lista sekcija bila konstanta u kodu, a ne vrednost pročitana sa servera.

Rešenje je već bilo delimično napravljeno: `/api/health-briefing` vraća `sections` niz sa svakim unosom koji nosi `key`, `display_name`, `summary`, `status`, `deltas`. Web kontrolna tabla prikazuje taj niz dinamički. iOS Trends kartica je morala da uradi isto.

PR #13 (`feat(trends): server-driven section list, drop hardcoded Cardio/Activity/Recovery`) je obrisao hardkodovani niz i tri grane za rutiranje prikaza. Kartica Trends sada iterira kroz `sections` i ubacuje opšti `SectionDetailView` parametrizovan `key` sekcije. Kada nova sekcija stigne na server, iOS aplikacija je vidi pri sledećem osveženju.

Ovakva vrsta buga je lako prevideti jer ne izaziva pad sistema. iOS aplikacija i dalje prikazuje tri reda; korisnik vidi tri reda; ništa ne deluje pogrešno. Odstupanje se pojavljuje samo kada neko slučajno uporedi web i mobilne prikaze jedan pored drugog. Do tog trenutka, aplikacije su bile tiho nekonzistentne nepoznat broj nedelja.

### Prikaz etiketa servera doslovno (PR #12 ponovo, plus follow-up)

Složenija verzija istog problema: iOS aplikacija je imala svoje prevode naziva metrika. "Heart Rate", "Сердечный ритм", "Frekvencija srca". Održavani u `Localizable.xcstrings`. Server *takođe* imao prevode istih naziva, u `internal/ui/i18n_{en,ru,sr}.go`. Dva izvora istine za iste stringove.

Neko vreme su se slagali. Zatim je server dobio novu lokalno-specifičnu frazu za "Resting Heart Rate" na srpskom, a iOS aplikacija nije. Ista forma odstupanja kao i kod liste sekcija. Nevidljivo sa bilo kojeg jednog ekrana, vidljivo samo kada se uporede prikazi na različitim površinama.

Rešenje je u PR #12 i follow-up `30da2b2 fix(today): render server labels verbatim`: svaka oznaka metrike, svaki naslov sekcije, svaka reč statusa koju server može da proizvede, prikazuje se onako kako je primljeno. iOS String Catalog je zadržao svoje unose samo za stvari koje server ne zna (doslovne reči na dugmadima Settings, banneri grešaka za mrežne probleme, oznake pristupa koje moraju slediti iOS konvencije).

Granica se pomerila korak unutra. `Localizable.xcstrings` klijenta se smanjio. Ništa novo nije dodato; neki postojeći unosi su uklonjeni.

## Granica koja ide korak dalje: status metodologije

Kasnija refaktorizacija (PR #118 na serveru) proširila je isti princip na mesto na koje nisam prvobitno mislio da gledam: nivo poverenja svakog izračunatog rezultata.

Heroj web kontrolne table sada prikazuje male oznake pored svakog rezultata, po četiri reči: *heuristički, personalizovan*, ili *validirani prag, kandidat*, ili *eksperimentalno, nije u produkciji*. Klase oznaka su: `heuristic_personalized` (trenutna Spremnost v1, što je usklađena stručna formula na ličnim osnovama), `heuristic_prescriptive` (trenutni EnergyBank v1 u fazi polu-prelaza), `validated_floor_candidate` (sloj EWMA45 koji je Part 4 verifikovao na naivnim osnovama), `experimental_formula` (EnergyBank v2 u produkciji, ali pre kalibracije), i `labeling_framework_ready` / `experimental_not_production` za podrezultate koji imaju pisce, ali još nisu prikazani kao brojevi.

Svrha oznaka nije vizuelni sjaj. To je da status metodologije svakog rezultata sada bude **deo onoga što server govori klijentu da prikaže**. Čitalac kontrolne table može na prvi pogled da vidi da li je broj stručni heuristički rezultat na ličnim podacima, validirani prag ili eksperimentalni sloj. Isto važi i za iOS aplikaciju kada se poveže: ona će prikazati oznaku pored rezultata, a tekst oznake dolazi iz i18n kataloga servera, dok klasa oznake dolazi iz tabele metodologije servera.

Ovo je prirodni zaključak arc-a refaktorisanja. Brisanje AIInsightParser pomerilo je *sadržaj* AI uvida na server. Lista sekcija je prebacila *listu dimenzija* na server. Prikaz etiketa bukvalno je premeštao *tekstove prikaza* na server. Oznake metodologije premeštaju *nivo poverenja svakog rezultata* na server. Na svakom koraku, klijent je postajao manji, a server je bio iskreniji u pogledu onoga što govori klijentu da prikaže.

![Dashboard hero sa oznakama statusa metodologije pored svakog rezultata](methodology-badges.png)  
*Svaki rezultat sada nosi svoju oznaku metodologije ("heuristički, personalizovan" / "eksperimentalno, formula" / "validirani prag, kandidat"). Tekst oznake dolazi iz i18n kataloga servera; klijent je prikazuje bukvalno.*

Postoji strukturna korist. Ista stranica kontrolne table sada može prikazati, jedan pored drugog, broj Spremnosti označen kao "heuristički, personalizovan" i broj Stabilnosti oporavka označen kao "validirani prag, kandidat." Bez oznake, ta dva broja izgledala bi neprepoznatljivo. Sa njom, čitalac može da pita "koji od ovih ima metodološku podršku i koji je korisno usklađeno pretpostavljanje?" i dobiti iskren odgovor iz istog JSON paketa koji je proizveo brojeve.

## Šta ostaje na klijentu, a šta je namerno nedostaje

Četiri tačke koje sam ranije napisao su cela lista odgovornosti klijenta, ali dve od njih zaslužuju drugo razmatranje.

**Lokalno samo stanje.** [^keychain] drži API ključ. [^swiftdata] drži URL servera, istoriju sinhronizacije (poslednjih 50 unosa), `HKQueryAnchor` po-metrike i red za ponovni pokušaj za neuspešne payload-ove. Sve se tiču *ove uređaja* i njegovog odnosa prema serveru, a ne *zdravstvenih podataka korisnika*. Ni jedan od njih nikada ne ide u obrat i nazad. Ako se prijavim na drugi uređaj, oba održavaju svoje stanje; jedina zajednička istina je ono što živi na serveru.

**Pull-to-refresh i rukovanje greškama.** Kada je mreža isključena, aplikacija prikazuje poslednju keširanu obaveštenje sa malim podnaslovom "poslednje osveženje pre N minuta". Ne izmišlja vrednosti. Ne pretvara zastareli broj u svež. Ne ekstrapolira iz starijih podataka da popuni prazninu, i to je važno. Deo 5 je proveo dosta vremena na disciplini priznanja kada nedostaju podaci senzora; klijent primenjuje istu disciplinu na "server trenutno nije dostupan".

**Cross-check HealthKit-a je namerno izostavljen.** Nativni klijent *bi mogao* da upita HealthKit na uređaju, uporedi šta HealthKit trenutno zna o današnjem HRV/RHR/spavanju sa onim što server ima, i prikaže "server nedostaje podatke". To je jedna od onih funkcija koje zvuče očigledno korisno i u SPEC-u su označene kao van opsega za v1.

Razlog nije kapacitet. To je uloga. Danas je uređaj *producent* (Deo 2) i *gledalac* (ovaj članak). To su dve uloge, ali su jasne i ne preklapaju se: strana proizvođača piše u `/health`, a strana gledalaca čita iz `/api/*`. Dodavanje cross-check HealthKit-a učinilo bi uređaj *revizorom* servera, trećom ulogom sa različitim načinima neuspeha, različitim stanjem za upravljanje i različitim prilikama da odmakne od autoritativnog pogleda servera. Želim da svaka uloga bude čvrsta pre nego što sledeća stigne. Ne sve odjednom.

## Prava lekcija

Iskušenje prilikom izgradnje drugog klijenta je da mu damo ista mišljenja koja ima prvi klijent. Razmišljanje je razumno: podaci su isti, korisnik je isti, željeno ponašanje je isto. Dakle, malo logike na strani klijenta je u redu, zar ne?

Svaki put kada sam popustio, to je koštalo refaktoriranje kasnije: parse-and-delete za AI tekst, server-driven listu za sekcije, uklonjene stringove za oznake. Ni jedno od tih refaktorisanja nije bilo teško, pojedinačno. Ali obrazac je bio neosporan. Svaki deo poslovne logike na klijentu bio je deo poslovne logike koju server nije mogao autoritativno da poseduje. Svaki put kada sam isporučio jedan, obavezao sam se da ću održavati dve kopije u sinhronizaciji.

iOS aplikacija je sada mala na način koji je inicijalno delovao kao propuštena prilika, a ispostavilo se da je to poenta. Ona prenosi podatke u sistem. Izvlači podatke iz sistema. Ništa ne tumači između.

Prethodni članak je bio o poverenju u presudu. Ovaj je o poverenju u *granicu*. Znati gde sistemska mišljenja smeju da žive, i odbiti da ih dupliramo preko površina samo zato što je iskušenje tu.

Postoji jedna uloga koju sistem još uvek mora da definiše pre nego što se zapisnik izgradnje zaista može zaustaviti. Do sada je svaki unos došao od senzora, a svaki izlaz od formula. Obje strane su objektivne u uskom smislu: HealthKit izveštava šta je izmerio, server tumači šta je stiglo. Korisnik je u petlji samo kao subjekt merenja, a ne kao glas u petlji. Sledeći članak je o dodavanju tog glasa. Jednostavno jutarnje prijavljivanje koje pita kako dan počinje, ograničava jutarnje izveštavanje na odgovor, i sme da uradi tačno ništa od onoga što je Part 6 rekao da samostalno izveštavanje ne bi smelo da radi.

[^swift-actor]: Primarni concurrency primitip Swift 6.0. An `actor` je referentni tip čije je interno stanje automatski serijalizovano (samo jedna nit ga može menjati odjednom), a pristup izvan njega zahteva `await`. Prirodno rešenje za "stvar koja drži promenljivo stanje i poziva se iz više korutina." `@MainActor` je poseban glumac povezan sa glavnim UI thread-om; tipovi izolovani na njega mogu biti dodirnuti samo iz koda glavnog thread-a (ili putem `await` sa drugih mesta).
[^hkqueryanchor]: Kursor za inkrementalnu sinhronizaciju HealthKit-a. Neprozirni token koji vraća `HKAnchoredObjectQuery`, a koji omogućava sledećem upitu da preuzme samo uzorke dodate od poslednjeg uspešnog poziva. Čuva se po metrikama u SwiftData, tako da klijent nikada ne ponovo čita starije podatke; ako sinhronizacija ne uspe, sidro se ne pomera, i sledeće buđenje posmatrača pokušava ponovo od iste tačke.
[^app-intents]: Okvir Apple-a koji omogućava aplikacijama da izlože tipizirane radnje sistemu: Prečice, Siri, Spotlight, režimi fokusa. Namera poput `SyncNowIntent` postaje Prečica koju korisnik može pokrenuti bilo gde na iOS-u, uključujući putem glasa.
[^bg-task]: Apple-ov API za periodično buđenje aplikacije radi obavljanja zadataka bez korisničkog interfejsa. Sistem odlučuje kada će se to desiti na osnovu trenutnog nivoa baterije uređaja, dostupnosti mreže i obrazaca aktivnosti korisnika. Potreban je za svaku funkciju koja mora da obavi nešto dok korisnik ne koristi aktivno aplikaciju, poput proveravanja HealthKit-a za nove podatke o snu tokom noći.
[^decodable]: Standardni protokol Swifta za "ovaj tip može biti inicijalizovan iz spoljašnje reprezentacije poput JSON-a." Kompajler može automatski sintetisati usklađenost za tipove vrednosti čiji su svi polja sama `Decodable`, što čini parsiranje JSON-a u modernom Swiftu gotovo bez potrebe za boilerplate-om.
[^keychain]: Šifrovano skladište akreditiva na nivou sistema Apple-a. Stavke su povezane sa uređajem i identitetom potpisivanja aplikacije, preživljavaju reinstalacije aplikacije i dostupne su samo originalnoj aplikaciji (ili aplikacijama koje dele njen pristupni grupi ključevima). Pravo mesto za tokene, API ključeve i tajne; pogrešno mesto za proizvoljne korisničke podatke.
[^xcstrings]: Moderni format lokalizacije Apple-a (uvođen 2023). Jedna JSON datoteka sadrži sve izvore stringova i prevode, sa prvoklasnom podrškom za pravila množine i varijacije. Zamenjuje staru kombinaciju `.strings` + `.stringsdict`.
[^swiftdata]: Apple-ov okvir za upravljanje podacima uveden 2023. godine kao Swift-native naslednik Core Data. Šema-iz-izvora-istine (`@Model` klase), automatska migracija za jednostavne promene šeme i uska integracija sa SwiftUI-jem.
