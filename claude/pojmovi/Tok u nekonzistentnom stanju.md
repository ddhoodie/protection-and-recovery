---
tip: pojam
aliases: [workflow in an inconsistent state, inconsistent workflow state]
izvor: "Microsoft Azure Architecture Center, Compensating Transaction pattern, odeljak Context and problem, https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction"
---
# Tok u nekonzistentnom stanju (workflow in an inconsistent state)

## Definicija

Tok u nekonzistentnom stanju jeste stanje jednog izvršenja [[Poslovni tok kroz više servisa i baza|poslovnog toka kroz više servisa i baza]] u kojem sačuvani podaci u [[Aplikativni servis|aplikativnim servisima]] i bazama koje tok uključuje krše najmanje jedno unapred utvrđeno pravilo usklađenosti tog toka.

## Primer

U primarnom cloud kontekstu, izvršenje toka 1.500.000 je kod servisa A zabeležilo naplatu u bazi servisa A, ali rezervacija robe kod servisa B nije uspela jer robe nema na stanju, a u bazi servisa A nije zabeleženo poništavanje naplate. Pravilo tog toka zahteva da se naplata poništi posle neuspele rezervacije. Zato je to izvršenje u nekonzistentnom stanju, iako su procesi servisa živi i instance odgovaraju na [[Provera zdravlja servisne instance|proveru zdravlja]].

## Napomene

Delimično izvršen tok nije nužno u nekonzistentnom stanju. Ako je trenutno stanje dozvoljeno pravilima i sistem predviđa dalji napredak ili poništavanje, tok je u dozvoljenom prelaznom stanju. Nezavršenost i nekonzistentnost su zato različite osobine.

[[Broj tokova u nekonzistentnom stanju|Broj tokova u nekonzistentnom stanju]] jeste mera koja broji izvršenja u ovom stanju u datom obimu i trenutku. Ova beleška opisuje stanje jednog izvršenja, a ne meru.

Stanje se utvrđuje prema pravilima koja su određena pre otkaza. Ako se pravilo promeni posle otkaza, isti podaci mogu preći iz dozvoljenog u nekonzistentno stanje bez ijedne nove izmene podataka.

Tok u nekonzistentnom stanju može, ali ne mora biti [[Zaglavljeni tok|zaglavljen]]. Zaglavljen tok ne napreduje, dok nekonzistentan tok može aktivno da se oporavlja.
