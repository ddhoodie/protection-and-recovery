---
tip: pojam
aliases: [external effect, external side effect, side effect]
izvor: "Microsoft Azure Architecture Center, Compensating Transaction pattern, odeljak Problems and considerations, https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction"
---
# Spoljni efekat (external effect)

## Definicija

Spoljni efekat jeste promena koju izvršenje [[Poslovni tok kroz više servisa i baza|poslovnog toka kroz više servisa i baza]] izazove u drugom sistemu ili u spoljnom svetu, a koja ostaje vidljiva i posle poništavanja lokalnih zapisa.

## Primer

U primarnom cloud kontekstu, naplata kartice kod servisa A je spoljni efekat. Banka je već zadužila kupca, pa se zapis o naplati u bazi servisa A može poništiti, ali zaduženje ne nestaje samo od sebe. Zato [[Usklađivanje nekonzistentnih stanja|usklađivanje]] mora da pokrene povraćaj, a povraćaj je nova spoljna radnja koja i sama može da ne uspe.

## Napomene

Spoljni efekat nije isto što i promena u bazi servisa. Promena u bazi može se poništiti novom transakcijom, dok spoljni efekat zahteva poslovno pravilo i često ljudsku odluku.

Neki spoljni efekti su nepovratni, na primer poslata poruka, naplata ili rezervacija. Zato se tačke bez povratka određuju unapred.

Spoljni efekat može nastati i kada servis primi zahtev, ali odgovor izostane. Tada je ishod neizvestan, pa se pre poništavanja ili ponavljanja proverava šta je zaista izvršeno (v. [[Neizvestan ishod zahteva|neizvestan ishod zahteva]]).
