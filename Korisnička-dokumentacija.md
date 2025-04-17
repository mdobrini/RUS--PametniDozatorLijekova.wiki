# Pametni Dozator Lijekova - Korisnički priručnik

## Sadržaj

1. [Korisničko sučelje](#korisničko-sučelje)
2. [Postavljanje lijekova](#postavljanje-lijekova)
3. [Pregled rasporeda lijekova](#pregled-rasporeda-lijekova)
4. [Testiranje dozatora](#testiranje-dozatora)
5. [Štednja energije](#štednja-energije)
6. [Postupak izdavanja lijekova](#postupak-izdavanja-lijekova)

## Korisničko sučelje

### Prikaz na zaslonu

Sustav ima dva načina prikaza na glavnom zaslonu, između kojih se prebacuje pritiskom na tipku za buđenje:

| Način | Opis prikaza                                                        |
| ----- | ------------------------------------------------------------------- |
| 0     | Trenutno vrijeme i osnovna uputa (npr. "Press A -> Setup")          |
| 1     | Trenutno vrijeme i vrijeme do sljedećeg lijeka (npr. "Next: 2h30m") |

### Funkcije tipkovnice

| Tipka | Funkcija                                |
| ----- | --------------------------------------- |
| A     | Ulazak u način postavljanja lijekova    |
| B     | Pregled svih postavljenih lijekova      |
| C     | Testiranje mehanizma dozatora           |
| D     | Povratak na glavni prikaz / Odustajanje |
| 0-9   | Unos brojeva                            |
| \*    | Brisanje unosa (tijekom postavljanja)   |
| #     | Potvrda unosa / Sljedeći korak          |

## Postavljanje lijekova

Za postavljanje vremena doziranja lijekova, slijedite ove korake:

| Korak | Radnja                | Napomena                                         |
| ----- | --------------------- | ------------------------------------------------ |
| 1     | Pritisnite tipku A    | Ulazak u izbornik za postavljanje                |
| 2     | Odaberite lijek (1-5) | Pritisnite broj lijeka koji želite postaviti     |
| 3     | Aktivacija lijeka     | Pritisnite 1 za aktivaciju ili 0 za deaktivaciju |
| 4     | Postavljanje sata     | Unesite sat (0-23) i potvrdite s #               |
| 5     | Postavljanje minute   | Unesite minute (0-59) i potvrdite s #            |

> **Napomena**: Pritiskom tipke D u bilo kojem trenutku vraćate se na prethodni korak ili izlazite iz izbornika.

## Pregled rasporeda lijekova

Za pregled svih postavljenih lijekova:

| Korak | Radnja                    | Prikaz                                             |
| ----- | ------------------------- | -------------------------------------------------- |
| 1     | Pritisnite tipku B        | Izbornik pregleda lijekova                         |
| 2     | Pregled aktivnih lijekova | Prikazuje se "Med X: HH:MM" za svaki aktivni lijek |
| 3     | Navigacija                | Pritisnite # za sljedeći lijek ili D za izlaz      |

## Testiranje dozatora

Za testiranje rada mehanizma dozatora:

| Korak | Radnja                | Napomena                                           |
| ----- | --------------------- | -------------------------------------------------- |
| 1     | Pritisnite tipku C    | Ulazak u način testiranja                          |
| 2     | Potvrdite test        | Pritisnite 1 za pokretanje ili D za odustajanje    |
| 3     | Promatrajte mehanizam | Mehanizam će proći kroz kompletan ciklus izdavanja |

## Štednja energije

Sustav automatski ulazi u način štednje energije nakon 10 sekundi neaktivnosti:

| Stanje   | Ponašanje                                                     | Napomena                                            |
| -------- | ------------------------------------------------------------- | --------------------------------------------------- |
| Aktivno  | LCD zaslon uključen, sustav prati unos                        | Normalan rad                                        |
| Spavanje | LCD zaslon isključen, smanjena potrošnja                      | Sustav se budi svakih 8 sekundi za provjeru vremena |
| Buđenje  | Automatsko za izdavanje lijeka ili pritiskom tipke za buđenje | LED indikator treperi pri buđenju                   |

## Postupak izdavanja lijekova

Kada dođe vrijeme za izdavanje lijeka, sustav automatski izvršava sljedeći postupak:

| Korak | Radnja                                  | Napomena                       |
| ----- | --------------------------------------- | ------------------------------ |
| 1     | Sustav se budi ako je u načinu spavanja | LCD zaslon se uključuje        |
| 2     | Prikazuje se obavijest o izdavanju      | "MEDICINE TIME!" i broj lijeka |
| 3     | Gornji servo se otvara                  | Spremnik lijeka ulazi u komoru |
| 4     | Gornji servo se zatvara                 | Sprječava pad drugih spremnika |
| 5     | Donji servo se otvara                   | Izdaje spremnik lijeka         |
| 6     | Donji servo se zatvara                  | Priprema za sljedeće izdavanje |
| 7     | Zvučni signal                           | 3 zvučna signala               |
