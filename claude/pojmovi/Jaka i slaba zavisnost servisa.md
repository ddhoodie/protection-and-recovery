---
tip: pojam
aliases: [hard dependency, soft dependency, strong dependency, weak dependency, hard and soft service dependency]
izvor: "AWS Well-Architected Framework, REL05-BP01 Implement graceful degradation to transform applicable hard dependencies into soft dependencies, https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp01.html"
---
# Jaka i slaba zavisnost servisa (hard and soft service dependency)

## Definicija

Jaka zavisnost servisa jeste [[Zavisnost servisa|zavisnost]] kod koje [[Otkaz komponente distribuiranog sistema|otkaz]] servisa od kojeg se zavisi sprečava servis koji zavisi da ispravno izvrši svoju funkciju. Slaba zavisnost servisa jeste zavisnost kod koje servis koji zavisi može da nastavi da izvršava svoju funkciju, ali u degradiranom obliku, kada servis od kojeg zavisi otkaže.

## Primer

U primarnom cloud kontekstu, servis A zavisi od servisa B. Ako B otkaže, A ne može da završi obračun narudžbine, pa je ta zavisnost jaka. Ako A može da prikaže katalog i bez B, samo bez preporuka, ista zavisnost je slaba za funkciju prikaza. Zato se jačina zavisnosti vezuje za konkretnu funkciju, a ne za servis u celini.

## Napomene

Ista zavisnost može biti jaka za jednu funkciju, a slaba za drugu. Zato se u [[Redosled oporavka zavisnih komponenti|redosledu oporavka]] posmatra funkcija koja se pušta u rad, a ne samo servis.

Slaba zavisnost dozvoljava raniji prelazak u rad, uz degradiranu funkciju. Jaka zavisnost zahteva punu spremnost servisa od kojeg se zavisi.

Jačina zavisnosti nije isto što i sinhronost komunikacije. Sinhrona zavisnost može biti slaba ako se otkaz premosti, a asinhrona može biti jaka ako tok ne može da nastavi bez nje.

Slabljenje zavisnosti je projektna odluka: uvodi se keš, podrazumevana vrednost ili alternativni put, tako da osnovna funkcija preživi otkaz zavisnog servisa.
