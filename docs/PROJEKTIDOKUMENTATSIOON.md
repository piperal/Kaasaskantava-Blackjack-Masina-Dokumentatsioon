# Kaasaskantev Blackjacki Masin

# Projekti eesmärk ja lühikirjeldus
Projekti eesmärk oli luua kaasaskantev masin, millega on võimalik mängida blackjacki.
Mängg käib ühe mängija ja diileri vahel, ning mängja saab valida 3 erineva raksuasastme vahel.
Tegu on traditsioonilise blackjackiga, kus mängija 'hitib' või 'standib', proovides saada nii
ligidale 21-ühele kui võimalik. Seade on mõeldud hasartmängude huvilistele või inimiestele kellel on igav.

Masin kasutab kahte LCD ekraani koos I2C mooduliga, ühte nelja kohalist TM1637 moodulit, kahte nuppu ja Arduino UNO-t ise.
Masina ülemine ekraan kuvab mängija kaardid ja alumine ekraan kuvad diileri kaardid.

Masina tööle panemisel kuvatakse ülemisele ekraanile juhend, et mida kumbki nupp teeb ja on võimalik muuta raskusastet, 
või kohe minna mängima.

4 kohaline TM1637 ekraan näitab mängija skoori, võit annab 1 punkti, kaotus võtab 1 punkti ja blackjack annab 2 punkti. 
Viik annab 0 ja diileri blackjack võtab 1 punkti.


---

## 2. Sisendite loetelu

- Nupp "hit" ehk, vasakpoolne nupp mängu sees võtab kaarte juurde
- Nupp "hit" mängust väljas läheb järgmisele lehele (kui mäng läbi saab saab minna 'hit' nupuga edasi)
- Nupp "stand" ehk, parempoolne nupp mängu sees lõpetab mängija kaartide võtmise
- Nupp "stand" mängust väljas valib rastustaset (easy, normal, hard)

---

## 3. Väljundite loetelu

- Mängija võtab kaarte juurde → kuvatakse LCD ekraanil
- Mängija kaotab/võidab/jääb viiki/blackjack → kuvatakse LCD ekraanil
- Diiler võtab kaarte juurde → kuvatakse LCD ekraanil
- Diiler kaotab/võidab → kuvatakse LCD ekraanil
- Mängija võidab/kaotab → punktisumma TM1637 ekraani suureneb/väheneb

---

## 4. Nõuded loodavale seadmele

- Kui vajutatakse "hit" nuppu, vasak poolset nuppu, siis:
  - kui on mängus sees, siis antakse mängijale kaart juurde
  - kui ei ole mängus sees, siis alustatab algmenüüst mängu või peale mängu läbi saamist saab sama raskusatmega edasi mängida

- Kui vajutatakse "stand" nuppu, parem poolset nuppu:
  - kui on mängus sees, siis lõpetatakse kaartide juurde võtmine
  - Kui ei ole mängus sees, siis vahetatakse raskusastmete vahel või minnakse peale mängu läbi saamist raskusatme valimise menüsse

---

## 5. Süsteemi füüsiliste komponentide loetelu

- Arduino Uno (mikrokontroller)
- 2 x LCD ekraan + I2C moodul 
- TM1637 moodul
- 2 mikrolülitit, Tactile Push Button Switch
- I2C driver (Wire)
- LCD driver (LiquidCrystal_I2C)
- 4 segmendiga TM1637 driver (TM1637)
- 3D prinditud ümbris
- Toiteallikas:  USB akupank, 5V ~2 A

---

## 6. Ühendusskeem
**Kuidas kõik osad on omavahel ühendatud?**
![Ühendusskeem](/hardware/wiring-diagram.png)
- Vooluallikas akupank

---

## 7. Süsteemi juhtiv kood (või pseudokood)

Programmi loogika on üsna 'lihtne', kuna kogu kood käib mängija sisendi ümber.
Igale mängu osale on loodud funktsioon mida kutsutakse õigel ajal.
Enne igat toimingut ootab süsteem mängija sisendit ja käitub sõltuvalt 
sisendist mis talle sai antud.

Kood asub: [src/blackjack1screen.ino](../src/blackjack1screen.ino)
