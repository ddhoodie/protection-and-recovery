---
tip: studija-slucaja
izvor: "Foursquare, So, that was a bummer, 05.10.2010, https://web.archive.org/web/20101231065226/http://blog.foursquare.com/2010/10/05/so-that-was-a-bummer/; InfoQ, Foursquare's MongoDB Outage, 15.10.2010, https://www.infoq.com/news/2010/10/4square_mongodb_outage/; High Scalability, Troubles with Sharding: What can we learn from the Foursquare Incident?, 15.10.2010, https://highscalability.com/troubles-with-sharding-what-can-we-learn-from-the-foursquare/"
---
# Studija slučaja: Foursquare 2010, šard koji je prerastao RAM

## Zašto je incident relevantan

Foursquare je 4. oktobra 2010. bio nedostupan oko 11 sati zbog kapaciteta, a ne zbog pada procesa ili mreže. Incident pokazuje da šardovanje i replikacija ne rešavaju neravnomernu raspodelu podataka i da rebalansiranje nije isto što i oporavak.

## Sistem i topologija

- MongoDB je čuvao istoriju check-inova (prijava na lokaciju). Radni skup je bio praktično cela baza, pa je količina podataka morala da stane u RAM.
- Postojala su dva [[Šard|šarda]], svaki na mašini sa 66 GB RAM-a, sa po jednom [[Replika|replikom]].
- Podaci su bili podeljeni na 200 chunkova (MongoDB delova opsega) po ID-ju korisnika (user ID). To je [[Raspodela podataka po šardovima|raspodela po opsegu]] [[Ključ šardovanja|ključa]], pa su svi podaci jednog korisnika bili na istom šardu.
- [[Mapa šardova]] je određivala koji chunk pripada kojem šardu.
- Kada je ukupan sistem prešao 116 GB, jedan šard je imao 50 GB, a drugi je prešao 66 GB.

## Tok incidenta

| Vreme (EST) | Događaj |
|---|---|
| 11:00 | Primećeno je da jedan šard radi loše jer dobija nesrazmerno mnogo check-inova. |
| 12:30 | Pokušaji load balancinga nisu pomogli. |
| oko 12:30 | Dodat je treći šard i premešteno je 5% podataka. Sajt je pao. |
| 18:30 | Odlučeno je da se uradi offline re-index (ponovno indeksiranje) i compaction (defragmentacija fajlova) šarda. |
| 23:30 | Sajt je ponovo online. |

Compaction je trajao oko 4 sata, a ceo postupak sa testiranjem oko 5 sati. Ukupno je sajt bio nedostupan oko 11 sati. Podaci nisu izgubljeni. High Scalability navodi 17 sati, ali se ovde koristi 11 sati iz originalnog posta i InfoQ.

## Pojmovi koji se vide

| Pojam | Šta se vidi | Granica |
|---|---|---|
| [[Šard]] | Podaci su bili podeljeni na dva šarda. | Šard nije bio hardverski otkazao. |
| [[Ključ šardovanja]] | Ključ je bio ID korisnika. | Izbor ključa je mogao doprineti, ali uzrok nije potvrđen. |
| [[Raspodela podataka po šardovima]] | Chunkovi (delovi opsega) su bili raspoređeni po opsegu ID-ja korisnika. | Raspodela nije bila ravnomerna u praksi. |
| [[Mapa šardova]] | 200 chunkova (delova opsega) je određivalo gde idu podaci. | Promena mape nije bila dovoljna da reši kapacitet. |
| [[Nesrazmerno opterećen šard]] | Jedan šard je dobijao znatno više check-inova. | Nije bio samo pitanje broja zahteva, nego i količine podataka. |
| [[Rebalansiranje šardova]] | Dodat je treći šard i premešteno 5% podataka. | Rebalans nije oslobodio očekivanu memoriju zbog fragmentacije. |
| [[Replikacija šarda]] | Svaki šard je imao repliku. | Replika je imala iste podatke i isti RAM, pa [[Failover]] ne bi pomogao. To je analiza. |
| [[Otkaz šarda]] | Šard nije mogao da servira svoje podatke iz RAM-a. | Uzrok je kapacitet, ne hardverski otkaz čvora. |
| [[Usporavanje servisa]] | Upiti su se gomilali i sajt je postao nedostupan. | Nije bio pad procesa, nego posledica kapaciteta. |
| [[Pad procesa]] | Nema podatka o padu procesa. Incident je opisan kao kapacitetni. | Incident ne pokazuje pad procesa. |
| [[Opservabilnost]] | RAM po šardu nije bio praćen na vreme. | Monitoring nije uhvatio neravnomerni rast pre ispada. |
| [[Ciljno vreme oporavka]] i [[Ciljna tačka oporavka]] | Ostvareno je oko 11 sati nedostupnosti i nula izgubljenih podataka. | Ciljevi nisu navedeni u izvoru. |
| [[Vreme do ponovne dostupnosti servisa]] | Sajt se vratio u 23:30. | Ne pokazuje da su svi tokovi bili provereni. |

## Odluke i alternative

| Opcija | Posledica | Ishod |
|---|---|---|
| Load balancing | Nije rešio neravnomernu raspodelu. | Nije pomoglo. |
| Treći šard i 5% podataka | Fragmentacija je ostavila istu količinu alociranih stranica. | Nije pomoglo. |
| Online migracija | MongoDB tada nije podržavao online compaction. | Nije bilo moguće. |
| Offline re-index i compaction | Compaction oko 4 sata, ceo postupak oko 5 sati. | Izabrano. |
| Heš raspodela po ID-ju korisnika | InfoQ pretpostavlja da bi bila ravnomernija. | Nije primenjeno i nije testirano. |

## Gde teorija nije bila dovoljna

- Šardovanje i replikacija nisu bili dovoljni. Podaci su bili podeljeni, ali neravnomerno.
- Neravnomerna raspodela je posmatrana, ali njen uzrok nije potvrđen. InfoQ nudi hipotezu da su aktivniji korisnici i izbor ključa doveli do toga da jedan šard dobije više podataka.
- [[Nesrazmerno opterećen šard]] nije rešen dodavanjem još jednog šarda ako se podaci ne premeštaju efikasno.
- Failover na repliku ne pomaže kada je problem količina podataka, a ne otkaz čvora. To je analiza.
- Fragmentacija je značila da uklanjanje 5% dokumenata ne oslobađa stranice. Check-in od oko 300 bajtova staje na stranicu od 4 KB, pa uklanjanje samo pravi praznine.
- Monitoring nije pratio RAM po šardu, pa je problem uočen tek kada su performanse pale.
- Online rebalansiranje nije uvek moguće. Ponekad je potreban offline prozor.

## Šta ovaj incident ne pokazuje

- Nema gubitka podataka.
- Nije hardverski otkaz šarda.
- Nema multi-leader replikacije.
- Nema poslovnih tokova na aplikativnom nivou, pa nema [[Tok u nekonzistentnom stanju]], [[Zaglavljeni tok]] ni [[Detekcija zaglavljenih tokova]].
- Nije bilo [[Usklađivanje nekonzistentnih stanja|usklađivanja nekonzistentnih stanja]]; podaci nisu izgubljeni.
- Nije bilo [[Redosled oporavka zavisnih komponenti|redosleda oporavka zavisnih komponenti]]; problem je rešen re-indexom i compaction-om.
- Nema [[Provera da je ceo sistem stvarno oporavljen|provere celog sistema]]; sajt je vraćen, ali tokovi nisu provereni.
- Nema [[Ubrizgavanje otkaza|ubrizgavanja otkaza]] ni [[End-to-end testiranje otkaza i oporavka|end-to-end testa]].
- Nema failover-a.
- RTO i RPO nisu navedeni u izvoru.
