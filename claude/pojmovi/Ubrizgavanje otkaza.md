---
tip: pojam
aliases: [fault injection, failure injection]
izvor: "Ali Basiri, Niosha Behnam, Ruud de Rooij, Lorin Hochstein, Luke Kosewski, Justin Reynolds i Casey Rosenthal, Chaos Engineering, IEEE Software, 33(3), 2016, str. 35-41, https://doi.org/10.1109/MS.2016.60; AWS Fault Injection Service User Guide, What is AWS Fault Injection Service?, https://docs.aws.amazon.com/fis/latest/userguide/what-is.html"
---
# Ubrizgavanje otkaza (fault injection)

## Definicija

Ubrizgavanje otkaza jeste namerno i kontrolisano izazivanje [[Otkaz komponente distribuiranog sistema|otkaza komponente]] ili uslova koji dovodi do takvog otkaza u [[Distribuirani sistem|distribuiranom sistemu]], radi provere da li se sistem pod njim ponaša onako kako je unapred predviđeno.

## Primer

U primarnom cloud kontekstu, mehanizam za kontrolisano izazivanje otkaza zaustavi proces jedne [[Servisna instanca|servisne instance]] servisa B, doda kašnjenje od dve sekunde na upise primarnog čvora P i isključi primarni čvor šarda S2. Pre testa je zapisano šta se očekuje: balanser uklanja instancu iz saobraćaja u roku od 20 sekundi, failover šarda S2 završava u roku od 60 sekundi, a nijedan tok ne ostaje zaglavljen duže od pet minuta. Rezultat pokaže da je instanca uklonjena posle 18 sekundi, ali da je failover šarda trajao 90 sekundi, pa očekivanje nije ispunjeno.

## Napomene

Ubrizgavanje treba da bude što bliže uzroku koji se ispituje. Ako se ubrizga samo posledica, na primer greška koju servis vraća, proverava se reakcija na tu grešku, a ne sposobnost sistema da je spreči ili otkrije.

[[Ubrizgavanje mrežne particije|Ubrizgavanje mrežne particije]] jeste posebna vrsta ubrizgavanja otkaza. Ono ne gasi čvor, već sprečava prenos poruka, pa proverava pretpostavke o [[Kvorum|kvorumu]], [[Zakup uloge primarnog čvora|zakupu]] i [[Fencing|fencing-u]] koje gašenje čvora ne bi proverilo.

Ubrizgavanje otkaza je sredstvo, a ne ceo test. Bez unapred zapisanih očekivanja i merenja vidi se da je sistem nešto uradio, ali ne i da li je to bilo ispravno. Zato se ubrizgavanje koristi u [[End-to-end testiranje otkaza i oporavka|end-to-end testiranju otkaza i oporavka]].

U produkciji ubrizgavanje nosi rizik da izazove stvarni otkaz. Zato se ograničavaju obim i trajanje, uvode uslovi za prekid i biraju periodi u kojima je uticaj na korisnike prihvatljiv.
