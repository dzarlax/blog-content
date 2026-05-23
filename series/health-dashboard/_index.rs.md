---
title: "Health Dashboard"
description: "Serija od 8 delova: kako je lični Apple Health prijemnik prerastao u metodološki pošten dashboard sa jasnim označavanjem nepodobnih podataka, multi-model design review-om i serverom koji odbija da izmišlja brojeve."
cover: "cover-light.png"
---

Self-hosted sistem za praćenje zdravlja, izgrađen oko jednog pravila: ne izmišljati brojeve kada ulazni podaci nedostaju.

_Napomena o prevodu: srpska verzija ove serije prevedena je automatski i zatim ručno pregledana. Nisam izvorni govornik, ali sam se trudio da sačuvam smisao, ton i poštovanje prema jeziku._

Serija prati redosled kojim je sistem prestao da bude lep grafikon i postao nešto čemu verujem prvo ujutru. Svaki deo je još jedan zarađeni sloj poverenja: podaci, kolone, izvor iza svake kolone, target, ćutanje formule, verdict, granica između servera i klijenta i, na kraju, pitanje koje sistem sme da postavi korisniku.

Čitajte redom; cross-references između delova pretpostavljaju da ste prethodne delove već pročitali.

## Šta ovo nije

Ja **nisam** profesionalni software engineer. Ja **nisam** fiziolog niti medicinski istraživač. Ova serija je build log ličnog pet project-a, a ne peer-reviewed methodology paper.

Veći deo opisanog ovde nastao je kroz čitanje otvorenog interneta, poređenje beleški sa objavljenim wearable-validation istraživanjima tamo gde sam ih nalazio, i iteracije sa nekoliko LLM-ova — Claude, Gemini, ChatGPT, Manus, Grok, GLM — kao sounding boards za design i code review. Svaka formula ovde je raspravljena sa bar tri od njih. To je ne čini tačnom; čini je pošteno sastavljenom.

Ako primetite metodološku grešku, pogrešno tumačenje senzora ili utemeljeniju referencu iz wearable-validation literature od one koju sam citirao, stvarno bih voleo da čujem za to. Ceo projekat živi u dva open-source repozitorijuma ispod i čita moje sopstvene podatke; corrections koje menjaju matematiku su dobrodošle.

## Izvorni kod

- **Server** (Go, Postgres, Telegram/Gemini integracije): [Dzarlax-AI/health_dashboard](https://github.com/Dzarlax-AI/health_dashboard)
- **iOS klijent** (Swift 6, SwiftUI, HealthKit): [Dzarlax-AI/health-sync](https://github.com/Dzarlax-AI/health-sync)

Oba repozitorijuma su pod MIT licencom. Server je self-hostable; iOS klijent se gradi u Xcode 26+ i povezuje se sa bilo kojom instancom servera do koje uređaj može da dođe preko HTTPS-a.