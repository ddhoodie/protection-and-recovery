---
tip: pojam
aliases: [stuck workflow detection, detection of stuck workflows]
izvor: "AWS Step Functions Developer Guide, Troubleshooting issues in Step Functions, https://docs.aws.amazon.com/step-functions/latest/dg/troubleshooting.html; Temporal Documentation, Detecting Workflow failures, https://docs.temporal.io/encyclopedia/detecting-workflow-failures"
---
# Detekcija zaglavljenih tokova (stuck workflow detection)

## Definicija

Detekcija zaglavljenih tokova jeste postupak kojim se na osnovu zapisa o napretku izvršenja [[Poslovni tok kroz više servisa i baza|poslovnog toka kroz više servisa i baza]] i unapred određenih granica bez napretka donosi odluka da je neko izvršenje [[Zaglavljeni tok|zaglavljeno]], pri čemu ta odluka može biti pogrešna.

## Primer

U primarnom cloud kontekstu, servisi upisuju u bazu koraka zapis o svakom izvršenom koraku, a vreme poslednjeg zapisa služi kao poslednji zabeleženi napredak. Postupak se izvodi svakog minuta i poredi to vreme sa granicom za korak koji je u toku. Za korak koji čeka odgovor servisa B granica je pet minuta. Izvršenje toka 1.500.000 nema nov zapis od 12:04, pa ga postupak u 12:10 proglašava zaglavljenim. Ako odgovor servisa B stigne u 12:11, odluka je bila pogrešna, jer je tok samo bio spor.

## Napomene

Detekcija zaglavljenih tokova posmatra napredak izvršenja kroz više komponenti. [[Detekcija otkaza|Detekcija otkaza]] posmatra pojedinačnu komponentu i donosi odluku o njoj na osnovu [[Provera zdravlja servisne instance|provere zdravlja]], [[Signal života|signala života]] ili metrika. Zato uspešna provera svih komponenti ne isključuje zaglavljen tok, a neuspešna provera jedne komponente ne dokazuje da je tok zaglavljen.

Odluka se donosi na osnovu zapisa koji i sam može biti nepouzdan. Zapis o napretku može kasniti, poruka o napretku može biti izgubljena, a izvršenje može napredovati i bez zapisa ako servis ne poštuje protokol. Zato detekcija treba da koristi više izvora, na primer zapis o koracima, [[Trag|tragove]] i [[Log|logove]], i da ponovi proveru pre nego što pokrene oporavak.

Granica bez napretka mora biti određena pre posmatranja. Ako se granica bira prema tome šta je pronađeno, detekcija gubi smisao.

[[Broj tokova u zaglavljenom stanju|Broj tokova u zaglavljenom stanju]] jeste mera koja broji izvršenja u ovom stanju. Detekcija je odluka o pojedinačnom izvršenju, a mera se dobija brojanjem takvih odluka u datom obimu i trenutku.
