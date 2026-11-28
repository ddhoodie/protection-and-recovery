---
tip: pojam
aliases: [version vector, vector clock]
izvor: "Martin Kleppmann, Designing Data-Intensive Applications, O'Reilly Media, 2017, poglavlje 5, odeljak Detecting concurrent writes, podeljci Tracking happens-before relationships i Version vectors; Giuseppe DeCandia i drugi, Dynamo: Amazon's Highly Available Key-value Store, SOSP '07, 2007, odeljak 4.4 Data Versioning, https://www.cs.purdue.edu/homes/bb/cs590/papers/amazon-dynamo-sosp2007.pdf"
---
# Verzioni vektor (version vector)

## Definicija

Verzioni vektor jeste skup brojača, po jedan za svaki [[Čvor replicirane baze|čvor replicirane baze]], koji se pridružuje vrednosti podatka i pokazuje koje je upise ta vrednost obuhvatila, pa se poređenjem dva vektora može utvrditi da li jedna vrednost prethodi drugoj ili su [[Istovremenost upisa|istovremene]].

## Primer

U sekundarnom kontekstu [[Cloud sistem u dve regije]], u modelu bez čvora koji određuje redosled upisa, status poslovnog toka čuvaju N1, N2 i N3. Vektor navodi samo čvorove čiji je brojač veći od nule. Status „plaćeno“ ima vektor {N1: 1} na N1 i N3: upis je obradio N1, pa je njegov brojač postao 1.

Za vreme [[Prekid mreže|prekida mreže]] između regija instanca servisa B u Regiji 2 čita „plaćeno“ sa N3 i upisuje „isporučeno“. Upis obrađuje N3, pa je novi vektor {N1: 1, N3: 1}. Ovaj upis nadovezuje prethodni, jer su svi brojači iz {N1: 1} manji ili jednaki brojačima novog vektora. Zato „isporučeno“ zamenjuje „plaćeno“ i nema sukoba.

U isto vreme instanca servisa A u Regiji 1 čita „plaćeno“ sa N1 i upisuje „otkazano“. Upis obrađuje N1, pa je vektor {N1: 2}. Kada prekid prestane, porede se {N1: 2} i {N1: 1, N3: 1}. Brojač N1 je veći u prvom, a brojač N3 u drugom vektoru, pa nijedan vektor nije manji ili jednak drugom. Upisi su istovremeni i nastaje [[Sukob upisa|sukob upisa]]: sistem koji koristi verzione vektore čuva obe vrednosti, a razrešava ih aplikacija ili [[Rešavanje sukoba|pravilo za rešavanje sukoba]].

## Napomene

Verzioni vektor samo utvrđuje odnos dve vrednosti: prethodi li jedna drugoj ili su istovremene. Istovremene vrednosti ne razrešava, to je zadatak [[Rešavanje sukoba|rešavanja sukoba]]. Prema knjizi, istovremene vrednosti se čuvaju kao posebne verzije dok ih klijent ne spoji, a podatak se ne gubi ako se spajanje uradi ispravno.

Za razliku od pravila last write wins, vektor ne koristi satove, pa ne odbacuje istovremeni upis zbog neusklađenih satova. Dokumentacija Cassandra-e navodi da Cassandra koristi last write wins umesto vektorskih satova iz originalnog Dynamo rada.

Kleppmann navodi da se verzioni vektori mogu koristiti i u multi-leader replikaciji, da bi se izmena koja zavisi od druge ispravno uredila i kada stigne pre nje (vidi [[Topologija multi-leader replikacije]]).

U literaturi se koristi i naziv vektorski sat (vector clock). Kleppmann navodi da se razlika može posmatrati tako da se verzioni vektori odnose na sisteme klijent-server, a vektorski satovi na sisteme ravnopravnih čvorova, dok rad o Dynamo-u koristi naziv vector clock.

Vektor raste sa brojem čvorova koji su obradili upise. Rad o Dynamo-u navodi da se, kada broj parova pređe prag, najstariji par odbacuje, što može da oteža tačno utvrđivanje prethodnika i da usporava usklađivanje.

U primarnom kontekstu redosled upisa istog podatka određuje [[Primarni čvor|primarni čvor]], pa za to nije potreban vektor.
