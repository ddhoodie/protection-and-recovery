---
tip: pojam
aliases: [dependency recovery order, recovery order, recovery sequence]
izvor: "Microsoft, About recovery plans in Azure Site Recovery, https://learn.microsoft.com/en-us/azure/site-recovery/recovery-plan-overview"
---
# Redosled oporavka zavisnih komponenti (dependency recovery order)

## Definicija

Redosled oporavka zavisnih komponenti jeste raspored po kojem komponente [[Distribuirani sistem|distribuiranog sistema]] prelaze iz stanja posle otkaza u stanje u kojem pružaju svoje funkcije, tako da [[Zavisnost servisa|zavisni servis]] ne počne da koristi funkciju druge komponente pre nego što je ta komponenta spremna.

## Primer

U primarnom cloud kontekstu, servis A zavisi od servisa B, a B od servisa C. Redosled zato prvo obuhvata [[Primarni čvor|primarni čvor]] P i [[Replika|replike]] R1 i R2, zatim servis C, pa B i na kraju A. Instance servisa C mogu da se pokrenu i provere i dok se baza još oporavlja, ali C ne sme da prima saobraćaj dok primarni čvor ne prihvati čitanja i upise. Isto važi za B prema C i za A prema B. Ako postoji još jedan servis D koji ne zavisi ni od koga iz tog lanca, on se oporavlja paralelno sa C.

## Napomene

Redosled ne znači da se komponenta ne sme pokrenuti, konfigurisati ni proveriti pre svoje zavisnosti. Znači da ne sme preći u stanje u kojem pruža funkciju koja zavisi od druge komponente. Pokretanje i provere mogu ići paralelno, a prelazak u rad čeka spremnost zavisnosti.

Redosled nije jedinstven. Komponente bez puta zavisnosti mogu da se oporavljaju paralelno, a isti graf može imati više ispravnih rasporeda. Zato se redosled opisuje grupama koje se izvršavaju po redu, dok se unutar grupe radi paralelno.

Ako je zavisnost slaba, servis može da počne sa radom i pre nego što zavisnost bude potpuno spremna, uz degradiranu funkciju. Ako je zavisnost jaka, prelazak u rad mora da čeka. Ista komponenta može imati i jake i slabe zavisnosti, pa redosled treba da bude vezan za konkretnu funkciju, a ne samo za servis.

Redosled se može propisati unapred napisanim postupkom, odrediti ručno ili izvesti iz grafa. Postupak izvođenja iz grafa opisan je u belešci [[Određivanje redosleda oporavka prema grafu zavisnosti|određivanje redosleda oporavka prema grafu zavisnosti]].

Poštovanje redosleda ne dokazuje da je sistem oporavljen. Potrebna je [[Provera da je ceo sistem stvarno oporavljen|provera da je ceo sistem stvarno oporavljen]], jer komponenta može biti pokrenuta i spremna, a da tok ipak ne može da se završi.
