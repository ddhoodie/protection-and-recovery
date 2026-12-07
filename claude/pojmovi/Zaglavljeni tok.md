---
tip: pojam
aliases: [stuck workflow, stuck workflow execution]
izvor: "AWS Step Functions Developer Guide, Using timeouts to avoid stuck Step Functions workflow executions, https://docs.aws.amazon.com/step-functions/latest/dg/sfn-best-practices.html#bp-timeouts"
---
# Zaglavljeni tok (stuck workflow)

## Definicija

Zaglavljeni tok jeste nezavršeno izvršenje [[Poslovni tok kroz više servisa i baza|poslovnog toka kroz više servisa i baza]] koje ne napreduje ni ka ostvarenju ni ka konačnom napuštanju poslovnog cilja, a utvrđuje se kada napredak izostane duže od unapred određene granice bez napretka.

## Primer

Posle kontrolisanog [[Delimični otkaz|delimičnog otkaza]] u primarnom cloud kontekstu, izvršenje toka 1.500.000 čeka odgovor servisa B. Za taj korak je kao granica bez napretka određeno pet minuta. U 12:04 zabeležen je poslednji napredak, a u 12:10 nema odgovora, ponovnog pokušaja, prelaska na sledeći korak, poništavanja ni konačnog neuspeha. Postupak zato u 12:10 utvrđuje da je izvršenje zaglavljeno. Ako odgovor stigne u 12:11, ta odluka je bila pogrešna, jer je izvršenje samo sporo napredovalo. Njegovi do tada sačuvani podaci mogli su ostati međusobno usklađeni.

## Napomene

Granica bez napretka mora da odgovara očekivanom trajanju konkretnog koraka ili toka. Prekratka granica može da dovede do pogrešne odluke da je sporo ali ispravno izvršenje zaglavljeno, dok preduga odlaže otkrivanje stvarno zaglavljenih tokova.

Zaglavljen tok može imati međusobno usklađene podatke, ali ne napreduje. Nasuprot tome, tok u [[Tok u nekonzistentnom stanju|nekonzistentnom stanju]] može i dalje aktivno da se oporavlja. Zato se ta dva stanja ne zamenjuju.

Zaglavljenost je stanje izvršenja, a ne vrsta otkaza komponente. Njen uzrok može biti [[Pad procesa|pad procesa]], [[Prekid mreže|prekid mreže]], [[Usporavanje servisa|usporavanje servisa]], izgubljena poruka ili greška u kodu koja je prestala da šalje sledeći korak. Zato se zaglavljen tok ne izjednačava ni sa jednim od tih otkaza.

Tok može biti zaglavljen i kada sve komponente rade. Tada se ne može pronaći [[Provera zdravlja servisne instance|proverom zdravlja]] pojedinačne instance, već [[Detekcija zaglavljenih tokova|detekcijom zaglavljenih tokova]] na osnovu zapisa o napretku izvršenja.

[[Broj tokova u zaglavljenom stanju|Broj tokova u zaglavljenom stanju]] jeste mera koja broji jedinstvena izvršenja u ovom stanju u datom obimu i trenutku. Ova beleška opisuje stanje jednog izvršenja, a ne meru.
