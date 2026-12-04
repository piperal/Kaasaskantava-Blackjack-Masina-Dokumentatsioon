
# Kaasaskantav Blackjacki Masin

## 1. Projekti eesmärk ja lühikirjeldus
Projekti eesmärk oli luua kaasaskantav masin, millega on võimalik mängida blackjacki.
Mäng käib ühe mängija ja diileri vahel, ning mängija saab valida 3 erineva raskusasmte vahel.
Tegu on traditsioonilise blackjackiga, kus mängija 'hitib' või 'standib', proovides saada nii
ligidale 21-ühele kui võimalik. Seade on mõeldud hasartmängude huvilistele või inimestele kellel on igav.

Masin kasutab kahte LCD ekraani koos I2C mooduliga, ühte nelja kohalist TM1637 moodulit, kahte nuppu ja Arduino UNO-t ise.
Masina ülemine ekraan kuvab mängija kaardid ja alumine ekraan kuvab diileri kaardid.

Masina tööle panemisel kuvatakse ülemisele ekraanile juhend, et mida kumbki nupp teeb ja on võimalik muuta raskusastet, 
või kohe minna mängima.

4 kohaline TM1637 ekraan näitab mängija skoori, võit annab 1 punkti, kaotus võtab 1 punkti ja kahe esimese kaardiga blackjack annab 5 punkti. 
Viik annab 0 ja diileri blackjack on 0 punkti.


---

## 2. Sisendite loetelu

- Nupp "hit" ehk, vasakpoolne nupp mängu sees võtab kaarte juurde
- Nupp "hit" mängust väljas läheb järgmisele lehele (kui mäng läbi saab minna 'hit' nupuga edasi)
- Nupp "stand" ehk, parempoolne nupp mängu sees lõpetab mängija kaartide võtmise
- Nupp "stand" mängust väljas valib raskustaset (easy, medium, hard)

---

## 3. Väljundite loetelu

- Mängija võtab kaarte juurde → kuvatakse LCD ekraanil
- Mängija kaotab/võidab/jääb viiki/blackjack → kuvatakse LCD ekraanil
- Diiler võtab kaarte juurde → kuvatakse LCD ekraanil
- Diiler kaotab/võidab → kuvatakse LCD ekraanil
- Mängija võidab/kaotab → punktisumma TM1637 ekraani suureneb/väheneb
- Raskusastme valik → kuvatakse LCD ekraanil

---

## 4. Nõuded loodavale seadmele

- Kui vajutatakse "hit" nuppu, vasak poolset nuppu, siis:
  - kui on mängus sees, siis antakse mängijale kaart juurde
  - kui ei ole mängus sees, siis alustab algmenüüst mängu või peale mängu läbi saamist saab sama raskusastmega edasi mängida

- Kui vajutatakse "stand" nuppu, parem poolset nuppu:
  - kui on mängus sees, siis lõpetatakse kaartide juurde võtmine
  - Kui ei ole mängus sees, siis vahetatakse raskusastmete vahel või minnakse peale mängu läbi saamist raskusatme valimise menüsse

- kui mängija summa läheb üle 21, kaotab ta kohe (−1);
- kui mängija summa on täpselt 21, läheb käik automaatselt diilerile;
- Kui blackjack on ainult mängijal, saab ta +5; kui ainult diileril või mõlemal, 0 punkti
- diiler võtab kaarte, kuni summa jõuab 19-ni (Easy), 17-ni (Medium) või 15-ni (Hard);
- kui diileri summa läheb üle 21, saab mängija +1. Kui mängija summa on suurem, saab ta +1, kui väiksem, siis −1, ja võrdse summaga 0;
- äss on 11 punkti, aga muutub vajaduse korral 1-ks.

---

## 5. Süsteemi füüsiliste komponentide loetelu
Täpsem loetelu ja lingid on [../hardware/komponentide-loetelu.md](/hardware/komponentide-loetelu.md)

- Arduino Uno (mikrokontroller)
- 2 x LCD ekraan + I2C moodul 
- TM1637 moodul
- 2 mikrolülitit, Tactile Push Button Switch
- 3D prinditud ümbris
- Toiteallikas:  USB akupank, 5V ~2 A
- 3D-ümbris: [pealmine kaas](/hardware/blackjack%20cover%20top.stl), [alumine kast](/hardware/blackjack%20cover%20bottom.stl)

---

## 6. Ühendusskeem
![Ühendusskeem](/hardware/wiring-diagram.png)


| Komponent | Komponendi viik | Arduino Uno viik | Märkus |
|---|---|---|---|
| LCD 1 – diileri ekraan (I2C, aadress `0x27`) | GND | GND | ühise GND rea kaudu |
| | VCC | 5V | ühise 5V rea kaudu |
| | SDA | SDA (A4) | I2C siin, jagatud LCD 2-ga |
| | SCL | SCL (A5) | I2C siin, jagatud LCD 2-ga |
| LCD 2 – mängija ekraan (I2C, aadress `0x26`) | GND | GND | ühise GND rea kaudu |
| | VCC | 5V | ühise 5V rea kaudu |
| | SDA | SDA (A4) | I2C siin, jagatud LCD 1-ga |
| | SCL | SCL (A5) | I2C siin, jagatud LCD 1-ga |
| TM1637 4-kohaline näidik | CLK | A3 | |
| | DIO | A2 | |
| | VCC | 5V | ühise 5V rea kaudu |
| | GND | GND | ühise GND rea kaudu |
| HIT nupp | 1. jalg | D3 | `INPUT_PULLUP`, vajutatult LOW |
| | 2. jalg | GND | |
| STAND nupp | 1. jalg | D2 | `INPUT_PULLUP`, vajutatult LOW |
| | 2. jalg | GND | |
| Arduino Uno | A0 | – | ühendamata, juhusliku seemne allikas |
|USB akupank|USB pesa|Arduino USB-pesa|-|
| Prototüüplaua toiteread | + / − | 5V / GND | - |

---

## 7. Tarkvara

Kood asub: [src/blackjack1screen.ino](/src/blackjack1screen.ino)

### Riistvara
- Kaks 16×2 LCD-ekraani I2C kaudu. Diileri ekraan on aadressil 0x27, mängija oma aadressil 0x26.
- 4-kohaline TM1637 näidik (viigud A2 ja A3) näitab mängija koondpunkte.
- Kaks nuppu: HIT viigul 3 ja STAND viigul 2. Mõlemal on sisemine pull-up, nii et vajutatud nupp annab LOW.

### Teegid
- Wire
- LiquidCrystal_I2C - sellega ühendatakse LCD ekraanid
- TM1637 - sellega ühendatakse 4 kohaline ekraan

### Paigaldamine
1. Avage fail [src/blackjack1screen.ino](/src/blackjack1screen.ino) Arduino UNO IDE-s
2. Copy paste kood, või uploadige see fail IDE-se
3. Teegid saab lisada Arduino IDE library manageri kaudu
4. Mängija ekraani I2C mooduli taga tuleb A0 joodipunktid omavahel ühendada. See muudab ekraani aadressiks 0x26. Diileri ekraanil jäävad punktid ühendamata (aadress 0x27). Muidu on mõlemal ekraanil sama aadress ja süsteem ei saa aru, et tegu on kahe erineva ekraaniga.

### Kuidas kood töötab
Masinat tööle pannes jooksutatakse koodi setup(), mis aktiveerib ekraanid ja seab seemne, millega hakatakse genereerima suvalisi arve.

Kui masin töötab, hakkab süsteem kontrollima kas vajutatakse HIT või STAND loop() koodi blokiga.

Mängus olekut kontrollitakse 3 lipuga: selectingDifficulty, playerTurn ja gameOver

| Olek | HIT | STAND |
|---|---|---|
| Raskusastme valik | alustab mängu | vahetab raskusastet (Easy → Medium → Hard) |
| Mängija käik | võtab kaardi | annab käigu diilerile |
| Mäng läbi | uus mäng | tagasi raskusastme valikusse |

### Mängu Loogika
- Kaardipakk koosneb numbritest 0 - 51, mis segatakse algoritmiga laiali
- Diiler võtab kaarte kuni summa jõuab piirini dealerStandScore. Piir sõltub raskusastmest: Easy puhul 19, Medium 17 ja Hard 15. Lihtsal tasemel jõuab diiler sagedamini üle 21, sest võtab kaarte rohkem.
- Võit annab +1 punkti, kaotus -1 punkti ja viik 0 punkti. Kui mängu alguses saadakse 2 esimese kaardiga blackjack, siis antakse 5 punkti


## 8. Fotod
![ühendused ilma korpusetta](/docs/20261118_153154.jpg)
![ühendused ilma korpusetta](/docs/20261118_153313.jpg)

## 9. Lisa info

Veel lisasin hardware kasuta enda .blend failid, kus on näha minu originaalset ja uuendatud 3D mudelit. Uuendatud mudel [blackjack cover updated](/hardware/blackjack-cover-updated.blend) on uus versioon praegusest ümbrisest,
kuna sellel mis praegu kasutusel on on mõned vead, sest ei arvestanud LCD ekraani lauaga ja ühendatud juhtemtega. Uuel versioonil on üks kruvi paigutus jalg lühem ja seinad on paksemad.

## Meeskond

- Õppeaine: IFI6203.DT Robootika  
- Autor: Roland Piperal
- Aasta / semester: sügis, 2026
