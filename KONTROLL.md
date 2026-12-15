# CI kontrollimine

Katsed tehti lokaalselt Python 3.12-ga. Iga versiooni puhul käivitati kõigepealt süntaksikontroll ja seejärel rakendus, kui süntaksikontroll õnnestus. GitHub Actionsis läbis põhiharu `main` kõik seitse üksustesti (käivitus #1). Süntaksivea katses ebaõnnestus `Check Python syntax` (käivitus #2). Käitusaegse vea katses ebaõnnestus `Run application` (käivitus #3). Loogikavea katses õnnestus töövoog, kuigi programm kuvas pindalaks 9 ja õige tulemus oli 20 (käivitus #4).

| Katse | Oodatav tulemus | Tegelik tulemus lokaalselt | Selgitus |
|-------|-----------------|----------------------------|----------|
| Korrektne programm | Süntaksikontroll ja käivitus õnnestuvad. | Mõlemad sammud õnnestusid. Väljund oli `Geometry Game is running!`. | Programmi süntaks ja käitumine on korrektsed. |
| Süntaksiviga | `Check Python syntax` ebaõnnestub. | Kompileerimisel ilmus `SyntaxError: expected ':'`. Rakendust ei käivitatud. | Funktsiooni definitsiooni lõpust puudus koolon. |
| Käitusaegne viga | `Run application` ebaõnnestub. | Süntaksikontroll õnnestus, kuid käivitamisel ilmus `ZeroDivisionError: division by zero`. | Jagamine on süntaktiliselt korrektne. Nulliga jagamisel tekib viga avaldise täitmisel. |
| Loogikaviga | Mõlemad sammud õnnestuvad, kuigi pindala on vale. | Mõlemad sammud õnnestusid. Väljund oli `Rectangle area: 9`. | Programm liitis 4 ja 5. Õige pindala on 20. Algne kontroll ei võrrelnud väljundit oodatud tulemusega. |

## Järeldused

1. Süntaksikontroll tuvastab süntaksivead. Käivituskontroll tuvastab vead, mis põhjustavad kontrolli käigus programmi ebaõnnestunud lõpetamise.
2. Algne CI laseb läbi loogikavead, mille korral programm lõpetab töö edukalt. Samuti võivad märkamata jääda käitusaegsed vead kooditeedel, mida kontroll ei läbi.
3. Üksustestid võrdlevad meetodite tegelikke tulemusi oodatutega ja aitavad avastada nii arvutusvigu kui ka valesti käsitletud piirjuhte.
