---
tip: pojam
aliases: [partial network partition, partial partition]
izvor: "Mohammed Alfatafta, Basil Alkhatib, Ahmed Alquraan i Samer Al-Kiswany, Toward a Generic Fault Tolerance Technique for Partial Network Partitioning, 14th USENIX Symposium on Operating Systems Design and Implementation (OSDI 20), 2020, https://www.usenix.org/conference/osdi20/presentation/alfatafta"
---
# Delimična mrežna particija (partial network partition)

## Definicija

Delimična mrežna particija jeste [[Prekid mreže|prekid mreže]] pri kojem dve grupe komponenti [[Distribuirani sistem|distribuiranog sistema]] ne mogu međusobno da komuniciraju, dok bar jedna komponenta i dalje može da komunicira sa obe grupe.

## Primer

U primarnom cloud kontekstu, primarni čvor P je u zoni dostupnosti 1, replika R1 u zoni 2, a replika R2 u zoni 3. Veza između zone 1 i zone 2 prekida se u oba smera. R1 više ne prima [[Signal života|signale života]] od čvora P i za nju je P otkazao. R2 i dalje prima signale života od čvora P i poruke od R1, pa za nju P radi ispravno. Servisne instance u zonama 1 i 3 normalno upisuju na P. Ako se odluka o [[Failover|failover-u]] donese samo na osnovu opažanja čvora R1, sistem pokreće failover iako je P dostupan većini komponenti.

## Napomene

Delimična mrežna particija nije [[Mrežna particija|mrežna particija]] u smislu ove baze, jer komponente nisu podeljene u grupe koje su međusobno potpuno odsečene. Sistem je i dalje povezan, ali ne može svaka komponenta da komunicira sa svakom.

Opasnost je u tome što komponente imaju različitu sliku o istom stanju. Jedna komponenta zaključuje da je druga otkazala, a treća vidi obe kao ispravne. Mehanizmi koji pretpostavljaju da se sistem deli u odsečene grupe, na primer izbor većinom, mogu tada da ponavljaju promene primarnog čvora ili da pokrenu nepotreban failover.

[[Kvorum|Kvorum]] kod delimične mrežne particije čuva bezbednost, ali ne i stabilnost. Svake dve većine i dalje imaju zajednički čvor, pa ne mogu istovremeno da postoje dva izabrana primarna čvora. Ipak, u primeru R1 može da pokrene izbor i dobije glas čvora R2, jer R2 vidi obe strane. Novi primarni čvor R1 tada ne vidi P, pa P pokreće novi izbor, i uloga se seli između čvorova. Dok izbor traje, nijedan čvor ne prihvata upise.

Zato se uz kvorum koriste dodatne mere:

- Odluka da je primarni čvor otkazao ne donosi se na osnovu jednog posmatrača, već tek kada ga ne vidi većina čvorova ([[Otkrivanje otkaza primarnog čvora|otkrivanje otkaza primarnog čvora]]).
- Pre glasanja kandidat proverava da li bi dobio većinu (pre-vote). Čvor odbija da ga podrži ako je nedavno primio [[Signal života|signal života]] od postojećeg primarnog čvora. U primeru R2 odbija R1, pa P ostaje primarni čvor. Ovu fazu opisuje Ongaro u disertaciji o algoritmu Raft (Consensus: Bridging Theory and Practice, Stanford University, 2014, odeljak 9.6, str. 136-137), za čvor koji se vraća posle particije. Isti uslov sprečava i izbor koji pokreće R1.
- Poruke između čvorova koji se ne vide šalju se preko čvora koji vidi oba. U primeru poruke između P i R1 idu preko R2, pa R1 ponovo prima izmene. To je pristup sistema Nifty iz rada Alfatafte i saradnika. Cena je dodatno opterećenje čvora preko kojeg poruke idu.

Pre-vote sprečava nepotreban [[Failover|failover]], ali ne vraća vezu između zona 1 i 2: R1 i dalje ne prima izmene od P, a servis B ostaje u [[Režim rada tokom particije|režimu rada tokom particije]]. Zato se mere kombinuju.

Poseban slučaj je jednosmerna particija (simplex partition), kod koje poruke prolaze samo u jednom smeru. Na primer, R1 prima poruke od čvora P, ali odgovori čvora R1 ne stižu do njega.
