---
tip: studija-slucaja
izvor: "GitHub, October 21 post-incident analysis, 30.10.2018, https://github.blog/2018-10-30-oct21-post-incident-analysis/"
---
# Studija slučaja: GitHub 2018, failover koji je napravio dva primarna čvora

## Zašto je incident relevantan

GitHub je 21. oktobra 2018. imao prekid veze od 43 sekunde, a degradaciju usluge od 24 sata i 11 minuta. Incident pokazuje da [[Failover|failover]] može biti tehnički izveden i ipak neuspešan i da ponovna dostupnost primarnog čvora nije isto što i završen oporavak.

## Sistem i topologija

- Više MySQL klastera, svaki sa [[Primarni čvor i replike|primarnim čvorom i replikama]]. Različiti delovi podataka raspoređeni su po klasterima po funkciji, ali to nije [[Šardovanje|šardovanje]], jer klasteri čuvaju različite vrste podataka.
- Aplikacije upisuju na primarni čvor klastera, a čitaju sa replika preko [[Replikacija podataka sa primarnog čvora na replike|replikacije]].
- GitHubova nadzorna komponenta Orchestrator upravlja topologijom i automatskim failover-om, a zasnovana je na Raft algoritmu (algoritam konsenzusa za izbor lidera i usklađivanje odluka).
- Postoje istočni i zapadni data centar, sa aplikacijama u oba.
- [[Kvorum]] Orchestratora određuje koja strana može da menja topologiju.

## Tok incidenta

| Vreme (UTC) | Događaj |
|---|---|
| 22:52 | Rutinsko menjanje optičke opreme prekida vezu između istočnog mrežnog čvorišta i primarnog data centra. Veza se vraća posle 43 sekunde. |
| 22:54 | Monitoring počinje da šalje alarme. |
| 23:02 | Inženjeri vide da topologija sadrži samo zapadne servere. |
| 23:13 | Incident je proglašen crvenim i pozvani su inženjeri za baze. |
| 23:19 | Webhookovi i Pages buildovi su pauzirani da bi se zaustavili novi upisi. |
| 00:05 | Plan: vraćanje iz rezervne kopije, sinhronizacija replika, stabilna topologija, pa zaostali rad. |
| 06:51 | Prvi klasteri su restaurirani. Replike počinju da vuku podatke sa zapada. |
| 11:12 | Primarni čvorovi su ponovo na istoku. Replike i dalje zaostaju satima. |
| 13:15 | Zaostatak raste. Dodaju se replike da bi se čitanja rasteretila. |
| 16:24 | Failback na originalnu topologiju. |
| 16:45 | Počinje obrada zaostatka: pet miliona webhookova i osamdeset hiljada Pages buildova. |
| 23:03 | Zaostatak je obrađen i integritet potvrđen. Status je zelen. |

Tokom obrade zaostatka oko 200.000 webhookova je odbačeno jer im je istekao interni TTL (rok trajanja).

## Pojmovi koji se vide

| Pojam | Šta se vidi | Granica |
|---|---|---|
| [[Mrežna particija]] | Prekinuta je veza između istočnog čvorišta i primarnog data centra; istočni data centar je odsečen od ostatka. | Particija nije bila delimična: izvor ne opisuje komponentu koja istovremeno komunicira sa obe strane. |
| [[Kvorum]] | Orchestrator je izgubio kvorum na istoku, a zapad je nastavio da menja topologiju. | Kvorum sam ne zaustavlja stari primarni čvor. |
| [[Otkrivanje otkaza primarnog čvora]] | Orchestrator je zaključio da primarni nije dostupan, ali nije mogao da razlikuje pad od prekida veze. | Izvor ne opisuje koje je dodatne signale proverio. Postupak detekcije nije potpuno prikazan. |
| [[Failover]] | Zapad je preuzeo upise. | Failover je završen, ali nije bio uspešan. |
| [[Neuspeli failover]] | Posle failover-a sistem nije primao upise preko tačno jednog primarnog čvora. | Promašen RTO ili RPO nije razlog neuspeha. Uzrok su dva primarna čvora. |
| [[Failback na prvobitni primarni čvor]] | U 16:24 vraćena je originalna topologija. | Neposredni failback na East bio bi odbačen zbog gubitka zapadnih upisa. |
| [[Dva istovremena primarna čvora]] | Istok i zapad su istovremeno primali upise. | Ovo je stanje uloga. Još ne znači da je došlo do razilaženja podataka. |
| [[Split-brain]] | Došlo je do razilaženja podataka jer su oba čvora nezavisno prihvatala upise. | Nije isto što i dva primarna čvora. Split-brain je posledica na podacima. |
| [[Fencing]] | Nije bilo fencing-a koji bi zaustavio istok. | U izvoru nije opisano da je fencing uopšte izveden. Nedostatak je zaključak. |
| [[Zakup uloge primarnog čvora]] | Zakup bi zaustavio stari primarni kada istekne. | GitHub ga nije koristio. To je analiza moguće zaštite. |
| [[Oporavak posle mrežne particije]] | Posle vraćanja veze pauzirani su webhookovi i Pages buildovi, izabran je integritet ispred dostupnosti i upisi su ručno usklađeni. | Odluke su donete tokom oporavka, ne dok je particija trajala; ceo postupak iz definicije nije opisan. |
| [[Ponovno priključivanje bivšeg primarnog čvora]] | Binlogovi (MySQL dnevnici izmena) su sačuvani, a upisi ručno usklađeni. | Izvor ne opisuje svaki korak priključivanja. |
| [[Vreme do ponovne dostupnosti servisa]] | U 11:12 primarni čvorovi su ponovo primali upise. | Čitanja su još bila zastarela. Kriterijum zavisi od toga šta se meri. |
| [[Ukupno vreme oporavka sistema]] | U 23:03 zaostatak je obrađen i integritet potvrđen. | Nije bilo unapred zadatih kriterijuma. Merenje je retrospektivno. |
| [[Konzistentnost podataka]] | Replike su zaostajale satima. | Ne pokazuje sve nivoe konzistentnosti, samo zaostajanje. |
| [[Ciljno vreme oporavka]] i [[Ciljna tačka oporavka]] | Incident je meren po trajanju i po količini upisa koji su morali ručno da se usklade. | Ciljevi nisu navedeni u izvoru, pa se ne može reći da su promašeni. |
| [[Redosled oporavka zavisnih komponenti]] | Plan u 00:05: baza, pa replike, pa topologija, pa zaostali rad. | Izvor ne opisuje formalni graf zavisnosti ni kriterijume spremnosti po grupama. |
| [[Provera da je ceo sistem stvarno oporavljen]] | U 23:03 zaostatak je obrađen i integritet potvrđen. | Kriterijumi nisu bili unapred određeni; provera je retrospektivna. |

## Odluke i alternative

| Opcija | Posledica | Ishod |
|---|---|---|
| Failback na East | Gubitak zapadnih upisa. | Odbačeno. |
| Ostati na West | Latencija za aplikacije na istoku. | Odbačeno kao trajno rešenje. |
| Fail-forward (nastaviti napred, ne vraćati se) | Duži oporavak, očuvan integritet podataka. | Izabrano. |

Multi-leader nije pomenut u GitHubovom postmortemu. Analiza: multi-leader bi zahtevao rešavanje sukoba upisa, a GitHubove aplikacije nisu opisane kao spremne za to.

## Gde teorija nije bila dovoljna

- Kvorum i failover bili su ispravno konfigurisani, ali nisu zaustavili stari primarni čvor. Nedostajali su zakup ili fencing i granica promocije.
- Failover je završen, ali nije uspeo. Sistem nije imao tačno jedan primarni čvor.
- 11:12 nije značilo kraj oporavka. Replike su zaostajale, a zaostali rad je obrađen do 23:03.
- Ručno usklađivanje nekoliko sekundi upisa pokazuje da oporavak podataka nije bio automatski.
- Nedostatak distribuiranih tragova otežao je detekciju. To je analiza, ne tvrdnja izvora.

## Šta ovaj incident ne pokazuje

- Nije potpuni otkaz sistema. Veći deo platforme je radio u degradiranom režimu.
- Nisu izgubljeni korisnički podaci, ali je bilo potrebno ručno usklađivanje podataka.
- Nije multi-leader replikacija. GitHub nije bio multi-leader.
- Nema distribuiranih tragova koji bi pokazali gde je vreme potrošeno.
- RTO i RPO nisu navedeni u izvoru.
- Nije otkaz šarda u smislu gubitka podataka ili hardverskog otkaza.
- [[Režim rada tokom particije]] i [[Kompromis konzistentnosti i dostupnosti tokom mrežne particije]] nisu prikazani: odluke o pauziranju webhookova i integritetu donete su posle vraćanja veze, tokom oporavka.
- Zaostatak webhookova nije poslovni tok, pa ne pokazuje [[Tok u nekonzistentnom stanju]], [[Zaglavljeni tok]] ni [[Detekcija zaglavljenih tokova]].
- Ručno usklađivanje upisa je na nivou podataka, ne [[Usklađivanje nekonzistentnih stanja]] poslovnog toka.
- Redosled prati zavisnosti, ali nije izveden iz eksplicitnog grafa ([[Određivanje redosleda oporavka prema grafu zavisnosti]]).
- GitHub je najavio [[Ubrizgavanje otkaza]] i [[End-to-end testiranje otkaza i oporavka]], ali ih nije izveo u ovom incidentu.
