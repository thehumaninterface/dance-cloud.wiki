# Instrucțiuni de editare conținut

1. [Cum denumești fișierele?](#cum-denume%C8%99ti-fi%C8%99ierele)
1. [Cum adaugi o imagine?](#cum-adaugi-o-imagine)
1. [Cum adaugi descriere la o imagine?](#cum-adaugi-descriere-la-o-imagine)
1. [Cum adaugi/modifici un artist, un spectacol, ș.a.m.d.?](#cum-adaugimodifici-un-artist-un-spectacol-%C8%99amd)
1. [Cum schimbi ordinea artiștilor, spectacolelor, ș.a.m.d.?](#cum-schimbi-ordinea-arti%C8%99tilor-spectacolelor-%C8%99amd)
1. [Cum muți un spectacol de la mâine la azi?](#cum-mu%C8%9Bi-un-spectacol-de-la-m%C3%A2ine-la-azi)
1. [Cum verifici dacă un fișier JSON a fost modificat corect?](#cum-verifici-dac%C4%83-un-fi%C8%99ier-json-a-fost-modificat-corect)

### Cum denumești fișierele?

După următoarele reguli:

* Poți folosi litere, numere, cratima și _ (underscore)
* Nu folosi spațiu, tab, virgulă, apostrof, slash, backslash, ghilimele
* Nu folosi: # $ % + * = @ ~ ^ $ < > ( ) [ ] { } : ; ? !
* Nu folosi nici un alt caracter ciudat

**Exemple bune:** `logo-dancecloud.png`, `poza-profil_alex-calin.jpg`, `vera_proca-ciortea_1.gif`.  
**Exemple rele:** `poza trixy checais.jpg` (fiindcă are spații), `iris barbura, cu floria capsali.png` (fiindcă are virgulă).

*Recomand folosirea literelor mici.*

### Cum adaugi o imagine?

După ce ai intrat în cont:

1. <https://github.com/thehumaninterface/dance-cloud>
1. [/assets/photos](https://github.com/thehumaninterface/dance-cloud/tree/master/assets/photos)
1. Upload files (dreapta sus)
1. Alegi unul sau mai multe fișiere
1. Commit changes (butonul verde de jos)

### Cum adaugi descriere la o imagine?

După ce ai intrat în cont:

1. <https://github.com/thehumaninterface/dance-cloud>
1. [/_data/legenda.json](https://github.com/thehumaninterface/dance-cloud/blob/master/_data/legenda.json)
1. Edit (creion dreapta sus)
1. Adaugi numele fișierului exact așa cum este în [/assets/photos](https://github.com/thehumaninterface/dance-cloud/tree/master/assets/photos) și descrierea lângă, după formatul: `"nume_fisier": "descrierea fisierului"`. **Atenție!* *între perechi fișier-descriere se adaugă o virgulă.
1. [Verifică validitatea fișierului](#user-content-cum-verifici-dacă-un-fișier-json-a-fost-modificat-corect) înainte de salvare
1. Commit changes (butonul verde de jos)

Exemplu:

```
{
  "1. Portret Paule Sybille.jpg": "Dna. Paule Sybille",
  "2. Cronica Festival Paule Sybille_1930.jpg": "Minunea dansului, ziarul Adevărul, pag. 3, Joi 17 Aprilie 1930."
}
```

### Cum adaugi/modifici un artist, un spectacol, ș.a.m.d.?

1. <https://github.com/thehumaninterface/dance-cloud>
1. [/_data](https://github.com/thehumaninterface/dance-cloud/tree/master/_data)
1. alege fișierul în care adaugi/modifici, de exemplu: `azi-artisti.json`
1. Edit this file (creion dreapta sus)
1. _Pentru a fi mai ușor de citit: click pe No wrap din dreapta sus și selectează Soft wrap_
1. Pentru a adăuga un artist: copie o intrare (fiecare intrare este separată de 3 rânduri goale copie)
1. Modifică informațiile din una sau mai multe intrări
1. [Verifică validitatea fișierului](#user-content-cum-verifici-dacă-un-fișier-json-a-fost-modificat-corect) înainte de salvare
1. Commit changes (butonul verde de jos)

### Cum schimbi ordinea artiștilor, spectacolelor, ș.a.m.d.?

1. <https://github.com/thehumaninterface/dance-cloud>
1. [/_data](https://github.com/thehumaninterface/dance-cloud/tree/master/_data)
1. alege fișierul în care adaugi/modifici, de exemplu: `azi-spectacole.json`
1. Edit this file (creion dreapta sus)
1. _Pentru a fi mai ușor de citit: click pe No wrap din dreapta sus și selectează Soft wrap_
1. Schimbi poziția unei intrări cu Cut și Paste
1. [Verifică validitatea fișierului](#user-content-cum-verifici-dacă-un-fișier-json-a-fost-modificat-corect) înainte de salvare
1. Commit changes (butonul verde de jos)

### Cum muți un spectacol de la mâine la azi?

1. <https://github.com/thehumaninterface/dance-cloud>
1. [/_data/maine-evenimente.json](https://github.com/thehumaninterface/dance-cloud/blob/master/_data/maine-evenimente.json)
1. Edit this file (creion dreapta sus)
1. _Pentru a fi mai ușor de citit: click pe No wrap din dreapta sus și selectează Soft wrap_
1. **Cut** o intrare
1. [Verifică validitatea fișierului](#user-content-cum-verifici-dacă-un-fișier-json-a-fost-modificat-corect) înainte de salvare
1. Commit changes (butonul verde de jos)
1. [/_data/azi-spectacole.json](https://github.com/thehumaninterface/dance-cloud/blob/master/_data/azi-spectacole.json)
1. Edit this file (creion dreapta sus)
1. _Pentru a fi mai ușor de citit: click pe No wrap din dreapta sus și selectează Soft wrap_
1. **Paste**
1. [Verifică validitatea fișierului](#user-content-cum-verifici-dacă-un-fișier-json-a-fost-modificat-corect) înainte de salvare
1. Commit changes (butonul verde de jos)

### Cum verifici dacă un fișier JSON a fost modificat corect?

1. Copii întreg conținutul lui
2. Paste în <https://jsonlint.com/>
3. Validate JSON

Ori va scrie că este valid, ori va arăta unde este greșeala.