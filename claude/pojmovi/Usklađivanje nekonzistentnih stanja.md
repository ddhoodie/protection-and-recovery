---
tip: pojam
aliases: [state reconciliation, reconciliation]
izvor: "AWS Prescriptive Guidance, Saga patterns, https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-patterns.html; Microsoft Azure Architecture Center, Compensating Transaction pattern, https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction"
---
# Usklađivanje nekonzistentnih stanja (state reconciliation)

## Definicija

Usklađivanje nekonzistentnih stanja jeste postupak kojim se posle utvrđivanja da je izvršenje [[Poslovni tok kroz više servisa i baza|poslovnog toka kroz više servisa i baza]] nekonzistentno, pa je obuhvaćeno merom [[Broj tokova u nekonzistentnom stanju|broj tokova u nekonzistentnom stanju]], utvrđuje koje je od mogućih stanja u skladu s pravilima tog toka i sprovode izmene kojima svi uključeni [[Aplikativni servis|servisi]] i baze dolaze u to stanje.

## Primer

U primarnom cloud kontekstu, posle otkaza servisa B, izvršenje toka 1.500.000 ima zabeleženu naplatu kod servisa A, a odgovor o rezervaciji robe nije stigao. Usklađivanje najpre po identifikatoru izvršenja proverava ishod rezervacije kod servisa B i, dok je ishod neizvestan, ne poništava naplatu ni ne ponavlja rezervaciju. Kada potvrdi da robe nema i da rezervacija nije izvršena, odlučuje da poništi naplatu i zabeleži to poništavanje. Za izvršenje toka 1.500.001, kod kojeg je provera potvrdila da je roba dostupna, isto usklađivanje odlučuje da završi rezervaciju i tako dovrši tok. U oba slučaja postupak na kraju proverava da dobijeno stanje zadovoljava pravilo toka.

## Napomene

Postupak sadrži dve odluke: da li tok nastaviti napred, dovršavanjem preostalih koraka, ili ga vratiti natrag, poništavanjem izvršenih koraka, i kako izabranu odluku sprovesti bez novih duplih efekata. Prva odluka zavisi od poslovnih pravila i stanja zavisnosti, a ne samo od tehničke mogućnosti da se korak ponovi.

Pre odluke o nastavku ili poništavanju usklađivanje proverava stvarni ishod koraka kod servisa koji ga izvršava. Dok je ishod [[Neizvestan ishod zahteva|neizvestan]], izvršenje se zadržava za dodatnu proveru ili bezbedno ponavljanje zahteva, jer bi odluka zasnovana na pretpostavci mogla da napravi duplu rezervaciju ili duplo poništenje.

Usklađivanje ne mora vratiti podatke na stanje pre otkaza. Ono uklanja efekte izvršenih koraka koji ne smeju ostati, a zadržava one koji su dozvoljeni. Zato se rezultat ne opisuje kao vraćanje na staro stanje, već kao dovođenje u dozvoljeno stanje.

Neki koraci su nepovratni, na primer [[Spoljni efekat|spoljni efekat]] koji je već izvršen. Za njih usklađivanje može zahtevati ljudsku odluku ili posebno poslovno pravilo. Zato se tačke bez povratka određuju unapred.

Izraz *state reconciliation* koristi se i u upravljanju infrastrukturom, za dovođenje stvarnog stanja u željeno stanje. U ovoj bazi označava usklađivanje podataka i koraka poslovnog toka posle otkaza.

Usklađivanje počinje tek kada su komponente dovoljno oporavljene da mogu da izvrše izmene. Ono ne zamenjuje [[Provera da je ceo sistem stvarno oporavljen|proveru da je ceo sistem stvarno oporavljen]], jer se posle izmena mora utvrditi da su kriterijumi zadovoljeni.
