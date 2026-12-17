---
tip: pojam
aliases: [end-to-end failure and recovery testing, end-to-end failure testing]
izvor: "Google Cloud Well-Architected Framework, Perform testing for recovery from data loss, https://docs.cloud.google.com/architecture/framework/reliability/perform-testing-for-recovery-from-data-loss; AWS Well-Architected Framework, REL13-BP03 Test disaster recovery implementation to validate the implementation, https://docs.aws.amazon.com/wellarchitected/latest/framework/rel13-bp03.html"
---
# End-to-end testiranje otkaza i oporavka (end-to-end failure and recovery testing)

## Definicija

End-to-end testiranje otkaza i oporavka jeste unapred planiran i ponovljiv test u kojem se u celom sistemu izazove otkaz, a zatim se prema unapred određenim kriterijumima proveri da su sve komponente, podaci i [[Poslovni tok kroz više servisa i baza|poslovni tokovi]] ponovo u traženom stanju, uz merenje [[Ukupno vreme oporavka sistema|ostvarenog trajanja oporavka]] i ostvarenog gubitka podataka, koji se porede sa [[Ciljno vreme oporavka|ciljnim vremenom oporavka]] i [[Ciljna tačka oporavka|ciljnom tačkom oporavka]], i uspešnosti poslovnih tokova.

## Primer

U primarnom cloud kontekstu, jednom u kvartalu izvodi se test koji istovremeno izaziva [[Mrežna particija|mrežnu particiju]] između zone 1 i zona 2 i 3, zaustavlja procese svih instanci servisa B i zaustavlja primarni čvor šarda S2. Pre testa je zapisano da R1 mora postati primarni čvor u roku od 60 sekundi, da failover šarda S2 mora završiti u roku od 60 sekundi, da zamenske instance servisa B moraju primiti saobraćaj u roku od 90 sekundi, da se pre prvog upisa na R1 potvrdi da P više ne može da menja podatke i da svih 200 probnih tokova mora biti završeno ili poništeno u roku od 15 minuta. Rezultat pokaže da su 198 tokova završena, a dva zaglavljena, pa test nije prošao iako su sve provere zdravlja bile uspešne.

## Napomene

End-to-end test nije isto što i [[Ubrizgavanje otkaza|ubrizgavanje otkaza]]. Ubrizgavanje je jedan korak kojim se izaziva otkaz. Test obuhvata pripremu, izazivanje otkaza, posmatranje, proveru, merenje i analizu rezultata.

Test nije isto ni što i [[Provera da je ceo sistem stvarno oporavljen|provera da je ceo sistem stvarno oporavljen]]. Ta provera je završni deo testa, ali se izvodi i posle stvarnog otkaza. Test je planirani eksperiment koji se ponavlja i koji pored provere meri ostvareno trajanje oporavka i ostvareni gubitak podataka, pa te vrednosti poredi sa [[Ciljno vreme oporavka|RTO-om]] i [[Ciljna tačka oporavka|RPO-om]].

Pre testa se zapisuju očekivanja za svaki kriterijum: najduže trajanje oporavka, najveći dozvoljeni gubitak podataka, potreban broj uspešnih poslovnih tokova i uslovi pod kojima se test prekida. Očekivanja moraju biti merljiva, jer se posle testa rezultat poredi sa njima, a ne procenjuje po utisku.

Test mora da obuhvati poslovni tok, a ne samo komponente. Uspešan failover i uspešne [[Provera zdravlja servisne instance|provere zdravlja]] ne dokazuju da korisnik može da završi posao. Zato se kao kriterijumi koriste i [[Broj tokova u nekonzistentnom stanju|broj tokova u nekonzistentnom stanju]], [[Broj tokova u zaglavljenom stanju|broj tokova u zaglavljenom stanju]] i [[Procenat uspešnih zahteva tokom otkaza|procenat uspešnih zahteva tokom otkaza]].

Test mora da proveri i zaštitu od dva primarna čvora. Pre nego što novi primarni čvor primi prvi upis, mora biti potvrđeno da stari više ne može da menja podatke; to je [[Fencing|fencing]]. Bez tog kriterijuma test može da prođe po vremenu oporavka i broju završenih tokova, a da ipak ostavi dva čvora koja primaju upise.

Test treba da bude ponovljiv. Ako se izvodi samo jednom, njegov rezultat zastareva sa promenama sistema, a tim ne uči da izvede oporavak. Zato se test izvodi redovno i posle svake veće promene.

Test u produkciji daje realnije rezultate od testa u okruženju manjeg obima, ali nosi veći rizik. Zato se obim i trajanje ograničavaju, a uslovi za prekid određuju unapred.

Posle testa se svaki propušteni kriterijum analizira: da li je uzrok u komponenti, zavisnosti, podacima ili u samom postupku oporavka. Nalazi se prevode u izmene postupka ili sistema, pa se test ponavlja. Test koji samo zabeleži rezultat, a ne dovede do izmene, ne dokazuje da je oporavak poboljšan.
