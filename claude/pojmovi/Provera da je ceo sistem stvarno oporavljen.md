---
tip: pojam
aliases: [system-wide recovery verification, whole-system recovery verification]
izvor: "AWS Well-Architected Framework, REL13-BP05 Automate recovery, https://docs.aws.amazon.com/wellarchitected/latest/framework/rel13-bp05.html; Google Cloud Well-Architected Framework, Perform testing for recovery from data loss, https://docs.cloud.google.com/architecture/framework/reliability/perform-testing-for-recovery-from-data-loss"
---
# Provera da je ceo sistem stvarno oporavljen (system-wide recovery verification)

## Definicija

Provera da je ceo sistem stvarno oporavljen jeste postupak kojim se posle oporavka utvrđuje da su komponente [[Distribuirani sistem|distribuiranog sistema]], njihove [[Zavisnost servisa|zavisnosti]], podaci i pogođeni [[Poslovni tok kroz više servisa i baza|poslovni tokovi]] ponovo u stanju koje zadovoljava unapred određene kriterijume, a ne samo da procesi rade.

## Primer

U primarnom cloud kontekstu, posle kontrolisanog otkaza primarni čvor P je zamenjen replikom R1, šard S2 je obnovljen iz rezervne kopije, a servisne instance servisa B su zamenjene. Provere zdravlja su uspešne i balanser opterećenja šalje saobraćaj. Provera da je ceo sistem stvarno oporavljen ipak ne prolazi: izvršenje toka 1.500.000 ima naplatu kod servisa A bez rezervacije kod servisa B, jedan zapis o koraku izgubljen je sa šarda S2, a čitanje sa replike R2 vraća podatke koji zaostaju više od dozvoljene granice. Sistem je oporavljen tek kada su ti nalazi uklonjeni i kada probni tok prođe od početka do kraja.

## Napomene

Kriterijumi moraju biti određeni pre otkaza. Oni mogu obuhvatiti dostupnost funkcija, [[Ciljno vreme oporavka|ciljno vreme oporavka]], [[Ciljna tačka oporavka|ciljnu tačku oporavka]], [[Procenat uspešnih zahteva tokom otkaza|procenat uspešnih zahteva tokom otkaza]], [[Broj tokova u nekonzistentnom stanju|broj tokova u nekonzistentnom stanju]] i [[Broj tokova u zaglavljenom stanju|broj tokova u zaglavljenom stanju]]. Bez unapred određenih granica oporavak se proglašava čim procesi rade.

Provera se razlikuje od merenja. Mere daju vrednosti, a provera odlučuje da li te vrednosti zadovoljavaju kriterijume. Isto stanje može imati uspešne provere zdravlja i visok procenat uspešnih zahteva, a da poslovni tok ipak ne može da se završi.

Provera mora da obuhvati zavisnosti koje nisu deo posmatranog servisa, na primer bazu ili spoljni servis, kao i pogođene tokove. Uspešna [[Provera zdravlja servisne instance|provera zdravlja]] pojedinačne instance ne dokazuje da instanca može da obavi svoju funkciju.

Provera se izvodi i posle stvarnog otkaza i posle testa. [[End-to-end testiranje otkaza i oporavka|End-to-end testiranje otkaza i oporavka]] je planirani postupak koji je uključuje, ali provera postoji i kada se otkaz dogodio bez najave.

Ako se provera izvrši samo jednom, prolazna greška može da prođe. Zato se neki kriterijumi traže tokom perioda stabilnosti, na primer da nema novih nekonzistentnih tokova određeno vreme.
