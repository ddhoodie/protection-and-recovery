---
tip: pojam
aliases: [dependency-graph-based recovery ordering, recovery ordering from dependency graph]
izvor: "Arthur B. Kahn, Topological sorting of large networks, Communications of the ACM, 5(11), 1962, str. 558-562, https://doi.org/10.1145/368996.369025; AWS Well-Architected Framework, REL13-BP05 Automate recovery, https://docs.aws.amazon.com/wellarchitected/latest/framework/rel13-bp05.html"
---
# Određivanje redosleda oporavka prema grafu zavisnosti (dependency-graph-based recovery ordering)

## Definicija

Određivanje redosleda oporavka prema grafu zavisnosti jeste postupak kojim se iz [[Graf zavisnosti|grafa zavisnosti]], dopunjenog zavisnostima servisa od delova [[Perzistentni sloj|perzistentnog sloja]], izvodi [[Redosled oporavka zavisnih komponenti|redosled oporavka]] tako što se svaka komponenta svrstava iza svih komponenti od kojih zavisi, a komponente čije su zavisnosti već svrstane u prethodne grupe svrstavaju se u istu grupu i oporavljaju paralelno.

## Primer

U primarnom cloud kontekstu, graf sadrži grane `A → B` i `B → C`; kao što je objašnjeno u belešci [[Graf zavisnosti]], grana `A → B` znači da A zavisi od B, a `B → C` da B zavisi od C. Servis D ne zavisi ni od koga iz tog lanca. Kada se doda zavisnost servisa C od replicirane baze, postupak svrstava primarni čvor P, replike R1 i R2 i servis D u prvu grupu, C u drugu, B u treću, a A u četvrtu. Redosled je `{P, R1, R2, D}`, `{C}`, `{B}`, `{A}`. Ako graf sadrži i ciklus `A → B` i `B → A`, topološki redosled ne postoji. Postupak tada mora da prijavi ciklus i odluči da li će A i B oporaviti zajedno, prekinuti ciklus ili ostaviti jednu stranu u degradiranom radu.

## Napomene

Postupak se u literaturi naziva topološko sortiranje. Ono daje redosled u kojem se svaka komponenta pojavljuje posle svih svojih zavisnosti. Ako graf nije acikličan, takav redosled ne postoji i ciklus se mora rešiti posebnom odlukom.

Pre izvođenja redosleda proverava se da graf važi u trenutku oporavka; njegov obim i vreme važenja opisani su u belešci [[Graf zavisnosti]].

Redosled izveden iz grafa određuje prelazak u pun rad za jake zavisnosti: komponenta ne sme da pruža funkciju koja zavisi od druge komponente pre nego što je ta komponenta spremna. Kod [[Jaka i slaba zavisnost servisa|slabe zavisnosti]] prelazak može biti raniji, uz degradiranu funkciju, pa se ista grana ne primenjuje na sve funkcije na isti način (v. [[Redosled oporavka zavisnih komponenti]]). Ni poštovanje redosleda ne dokazuje da je komponenta spremna, pa svaka grupa mora da ima kriterijum spremnosti za funkciju koja se pušta u rad. Za servisne instance to može biti [[Provera zdravlja servisne instance|provera zdravlja]], dok je za čvorove baze kriterijum da prihvataju čitanja i upise.

Ako se graf promeni tokom oporavka, na primer posle failover-a ili posle otkrića nove zavisnosti, redosled se izvodi ponovo. Postupak mora da bude ponovljiv i da ne zavisi od redosleda kojim su komponente slučajno navedene.
