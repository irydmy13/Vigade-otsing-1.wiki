# Privaatsuspoliitika generaatori raport

🔗 ## [Kood GitHubis](https://github.com/irydmy13/Vigade-otsing-1/blob/master/Oigused.py)

## 1. Eesmärk ja kirjeldus

See projekt on lihtne privaatsuspoliitika generaator, mis võimaldab kasutajal sisestada oma ettevõtte andmed ning genereerib automaatselt privaatsuspoliitika kahes formaadis: **JSON** ja **HTML**. 

### Peamised funktsioonid:
- Kasutaja sisestab ettevõtte nime, kontaktmeiliaadressi, kogutavate andmete tüübi, andmete kasutusviisi ja säilitamise kestuse.
- Kasutajalt küsitakse nõusolekut küpiste kasutamise kohta.
- Kontrollitakse, kas sisestatud e-posti aadress sisaldab **@**-sõna, et tagada korrektne vorming.
- Privaatsuspoliitika salvestatakse **JSON**-faili.
- Privaatsuspoliitika genereeritakse ka **HTML**-failina, mis on valmis veebilehel kuvamiseks.

---

## 2. Kasutamine

### 2.1. Nõuded

- Python 3.x
- Visual Studio Code või mõni muu koodiredaktor
- JSON ja HTML failide käsitlemise põhiteadmised

### 2.2. Koodi käivitamine

1. Avage terminal või käsklusrea aken.
2. Käivitage skript Pythonis:
   ```bash
   python privacy_generator.py
   ```
3. Sisestage kõik nõutavad andmed, mida skript küsib.
4. Kui sisestasite vigase e-posti aadressi, palub programm sisestada kehtiva aadressi.
5. Kui skript on lõpetanud, leiate genereeritud failid projekti kataloogist:
   - **privacy_template.json** (sisaldab privaatsuspoliitikat struktuurselt)
   - **privacy_template.html** (visuaalselt vormindatud privaatsuspoliitika)

---

## 3. Väljundfailid

### **privacy_template.json**
Sisaldab kasutaja sisestatud andmeid järgmises formaadis:
```json
{
    "companyname": "Ettevõtte Nimi",
    "contactemail": "email@domain.com",
    "datacollection": "Kogutavad andmed",
    "datausage": "Andmete kasutusviis",
    "datastorage_limit": "Säilitamise kestus"
}
```

### **privacy_template.html**
HTML-fail sisaldab visuaalselt vormindatud privaatsuspoliitikat:
```html
<!DOCTYPE html>
<html>
<head>
    <title>Privaatsuspoliitika</title>
</head>
<body>
    <h1>Poliitka pühendatud ettevõttele - Ettevõtte Nimi</h1>
    <p>Kontakt: email@domain.com</p>
    <h2>Millised andmed kogume?</h2>
    <p>Kogutavad andmed</p>
    <h2>Kuidas andmed kasutatakse?</h2>
    <p>Andmete kasutusviis</p>
    <h2>Kui kaua salvestame?</h2>
    <p>Säilitamise kestus</p>
</body>
</html>
```

---

## 4. Projekti eelised

- **Lihtne ja kiire lahendus** privaatsuspoliitika genereerimiseks.
- **Automaatne vigade kontroll**, sh e-posti aadressi formaadi kontroll.
- **Mitmeformaadiline salvestamine** (JSON ja HTML), et pakkuda erinevaid kasutusvõimalusi.
- **Kasutaja nõusoleku kontroll** küpiste kasutamise osas.

---

## 5. Tulevased täiustused

- **Dünaamilisem HTML-vorming** koos stiilide ja parema kujundusega.
- **Mitme keele tugi**, et luua privaatsuspoliitika eri keeltega.
- **Failide automaatne saatmine e-posti teel** otse genereerimise järel.
- **Andmebaasi tugi** kasutaja andmete salvestamiseks ja haldamiseks.

---

## 6. Kokkuvõte

See privaatsuspoliitika generaator on kasulik tööriist ettevõtetele ja veebilehtede omanikele, kes vajavad kiiret viisi privaatsuspoliitika loomiseks ja salvestamiseks erinevates formaatides. Tulevikus saab seda täiustada lisavõimalustega, nagu failide automaatne saatmine ja mitmekeelse töötlemise tugi.