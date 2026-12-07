---
tip: studija-slucaja
izvor: "GitLab, GitLab.com database incident, 01.02.2017, https://about.gitlab.com/blog/2017/02/01/gitlab-dot-com-database-incident/; GitLab, Postmortem of database outage of January 31, 10.02.2017, https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/"
---
# Studija slučaja: GitLab 2017, lanac grešaka i rezervna kopija koja nije bila testirana

## Zašto je incident relevantan

GitLab.com je 31. januara 2017. izgubio primarnu bazu i bio nedostupan oko 18 sati. Incident nije bio posledica jedne greške, nego lanca koraka koji su u tom trenutku izgledali razumno. Pokazuje i da replikacija nije rezervna kopija i da rezervna kopija koja nije testirana nije pouzdana.

## Sistem i topologija

- Jedan [[Primarni čvor|primarni čvor]] baze, db1, i jedna [[Replika|replika]] koja je služila za [[Failover|failover]] (hot standby), db2. Ta replika nije bila rezervna kopija.
- [[Jedinstvena tačka otkaza|Jedinstvena tačka otkaza]] za upis bio je db1.
- [[Replikacija podataka sa primarnog čvora na replike|Replikacija]] je bila asinhrona. WAL arhiva (dnevnik izmena baze) nije bila uključena.
- Mehanizmi su bili: pg_dump rezervna kopija u S3, LVM snapshot (snimak stanja logičkog volumena) svakih 24 sata, Azure disk snapshot za NFS servere (serveri mrežnog fajl sistema), replikacija i redovna rezervna kopija.
- Azure disk snapshot nije bio uključen za servere baze.
- Staging baza je korišćena kao izvor za vraćanje iz rezervne kopije.

## Tok incidenta

| Vreme (UTC) | Događaj |
|---|---|
| 17:20 | Inženjer pravi LVM snapshot produkcijske baze za staging. |
| 19:00 | Spam i brisanje korisnika podižu opterećenje baze. |
| 23:00 | Replikacija zaostaje. WAL segmenti potrebni replici već su uklonjeni sa primarnog. |
| 23:10 | Replika se ručno resinhronizuje. `pg_basebackup` visi. |
| 23:20 | Menjaju se `max_wal_senders` i `max_connections`. Replikacija i dalje ne kreće. |
| 23:27 | Inženjer briše data directory na pogrešnom serveru, na primarnom. Oko 300 GB postaje 4,5 GB. |
| 23:30 | GitLab.com je ugašen. |
| 18:00 sledećeg dana | Vraćanje iz rezervne kopije je potvrđeno. Kopiranje je trajalo oko 18 sati. |

Ključne brojke: 300 GB svedeno na 4,5 GB, 18 sati do servisa, 6 sati izgubljenih podataka, oko 5.000 projekata, 5.000 komentara i 700 korisnika. Sve sekvence su povećane za 100.000 da se ne bi ponovili ID-jevi.

## Pojmovi koji se vide

| Pojam | Šta se vidi | Granica |
|---|---|---|
| [[Jedinstvena tačka otkaza]] | Cela baza je zavisila od jednog primarnog čvora. | Nije jedina tačka otkaza u celom sistemu, ali jeste za upis. |
| [[Otkaz komponente distribuiranog sistema]] | Gubitak data directory-ja na primarnom čvoru oborio je bazu. | Uzrok je ljudska greška, ne hardverski otkaz. |
| [[Potpuni otkaz sistema]] | GitLab.com je bio ugašen. | Nisu svi delovi infrastrukture bili pogođeni, ali glavni servis nije radio. |
| [[Replikacija podataka sa primarnog čvora na replike]] | Replika je zaostala i nije mogla da preuzme. | Replikacija nije bila rezervna kopija. |
| [[Konzistentnost podataka]] | WAL segmenti su uklonjeni pre nego što ih je replika primila. | Ne pokazuje sve nivoe konzistentnosti, samo zaostajanje i gubitak. |
| [[Failover]] | Failover nije bio moguć jer je replika ostala bez podataka u pokušaju resinhronizacije. | Nije pokušan failover koji je pao. Failover nije ni bio izvodljiv. |
| [[Ciljno vreme oporavka]] i [[Ciljna tačka oporavka]] | Ostvareno je 18 sati do servisa i 6 sati gubitka. | Ciljevi nisu navedeni u izvorima, pa se ne može reći da su promašeni. |
| [[Vreme do ponovne dostupnosti servisa]] | Servis se vratio oko 18:00 sledećeg dana. | Ne pokazuje da su svi tokovi bili ispravni. |
| [[Ukupno vreme oporavka sistema]] | Oporavak je uključivao vraćanje iz rezervne kopije, webhookove, sekvence i proveru. | Deo tokova je trajno izgubio korake. |
| [[Opservabilnost]] | Alarmi za rezervne kopije su slani mejlom, ali ih je DMARC (mehanizam za autentikaciju e-pošte) odbio. | Nije bio problem samo alat, nego i vlasništvo i provera. |
| [[Tok u nekonzistentnom stanju]] | Neki projekti vraćeni su samo u osnovnom obliku, bez issues i merge requestova. | Izvor ne meri tokove; opisuje gubitak podataka. |
| [[Broj tokova u nekonzistentnom stanju]] | Izvor ne daje broj tokova. | Mera nije izračunata. |
| [[Redosled oporavka zavisnih komponenti]] | Baza, pa webhookovi, pa sekvence, pa provera. | Redosled je praktičan; nije izveden iz formalnog grafa. |
| [[Provera da je ceo sistem stvarno oporavljen]] | U 18:00 potvrđeno je da baza, webhookovi i servis rade. | Nisu provereni svi tokovi; neki su trajno izgubili korake. |

## Odluke i alternative

| Opcija | Posledica | Ishod |
|---|---|---|
| LVM snapshot star 6 sati | Gubitak 6 sati podataka. | Izabrano kao najbolji raspoloživi izvor. |
| LVM snapshot star 24 sata | Gubitak skoro 24 sata podataka. | Odbačeno. |
| Azure disk snapshot | Nije bio uključen za baze. | Nije bilo dostupno. |
| Replikacija sa replike | Replika je ostala bez podataka. | Nije bilo moguće. |
| Vraćanje iz staging baze | Kopiranje od 18 sati zbog propusnosti diskova. | Izabrano. |

## Gde teorija nije bila dovoljna

- Rezervna kopija je postojala na papiru, ali nije bila testirana. `pg_dump` je pucao, automatski LVM snapshot je bio star 24 sata, Azure snapshot nije bio uključen za baze, a redovna rezervna kopija je pravljena u fajlove od nekoliko bajtova.
- Replikacija nije rezervna kopija. Kada je primarni izgubio podatke, replika više nije mogla da posluži.
- Nije bilo vlasnika procesa rezervnih kopija. Zato niko nije proveravao vraćanje iz rezervne kopije.
- Alarmi su postojali, ali nisu stizali do ljudi. [[Opservabilnost]] bez provere da alarm stigne nije dovoljna.
- Vreme oporavka nije bilo ograničeno logikom baze, nego propusnošću diskova od oko 60 Mbps.
- Gubitak podataka je prihvaćen. Oporavak je značio i odluku šta se ne može vratiti.

## Šta ovaj incident ne pokazuje

- Nema mrežne particije.
- Nema šardovanja.
- Nema multi-leader replikacije.
- Nema automatskog failover-a.
- Nije kapacitetni incident.
- RTO i RPO nisu navedeni u izvorima.
- Nije urađeno potpuno [[Usklađivanje nekonzistentnih stanja]]; urađen je restore podataka, a deo tokova je trajno izgubio korake.
- Nema [[Zaglavljeni tok|zaglavljenih tokova]] ni [[Detekcija zaglavljenih tokova|detekcije zaglavljenih tokova]].
- Nema [[Ubrizgavanje otkaza|ubrizgavanja otkaza]] ni [[End-to-end testiranje otkaza i oporavka|end-to-end testa]]; restore nije bio testiran.
- Redosled nije izveden iz eksplicitnog grafa ([[Određivanje redosleda oporavka prema grafu zavisnosti]]).
