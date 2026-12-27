# Archivio delle CPU per SILICIO

Archivio aggiornabile di **SILICIO, lo specialista della CPU**, programma CPRetrosoft di Carlo Pastore per Windows e Linux. Beta tester: Fabrizio Picci.

Il programma scarica `archivio.json` da qui quando si preme "Aggiorna dal web" nella sezione Archivio storico.

## Contenuto della versione 2 (27 dicembre 2026)

- 44 schede storiche di CPU, dal 4004 a oggi
- 34 generazioni riconosciute automaticamente
- 12 difetti noti (errata)
- 18 incompatibilità note con altri componenti

I testi sono in italiano e in inglese.

## Pubblicare una nuova versione

1. Modificare `strumenti/genera_archivio.py` nei sorgenti di SILICIO e aumentare `VERSIONE`.
2. Lanciare lo script, che genera `dati/archivio.json`.
3. Sostituire `archivio.json` in questo deposito, nel ramo `main`.

SILICIO installa solo un archivio con numero di versione più alto di quello che ha già.

---

# CPU archive for SILICIO

Updatable archive for **SILICIO, the CPU specialist**, a CPRetrosoft program by Carlo Pastore for Windows and Linux. The program downloads `archivio.json` from here when "Update from the web" is pressed. All texts are in Italian and English.
