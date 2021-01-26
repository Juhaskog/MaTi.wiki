# WinSCP ftp-asiakasohjelmisto jolla voidaan siirtää tiedostoja/virtuaalikoneita ftp-palvelimelta toiselle koneelle.


## Ohjelman haku

![googlehaku](https://github.com/Juhaskog/MaTi/blob/main/Docs/Pictures/Googlehaku.png)

**1.** **Tee haku googlessa :WinSCP**

**2.** **Valitse download**

## Ohjelman lataus

Ohjelma ladataan URL-osoitteesta `https://winscp.net/eng/download.php`.

![WinSCP lataus](https://github.com/Juhaskog/MaTi/blob/main/Docs/Pictures/WinSCP%20lataus.png)

**1.** **Paina lataus painiketta**

## Ohjelman asentaminen

![WinSCP asennus](https://github.com/Juhaskog/MaTi/blob/main/Docs/Pictures/WinSCP%20asennus1.png)

**1.** **Paina hiiren oikeaa näppäintä**

**2.** **Valitse avaa kansiossa**


## Asennus 

![asennus](https://github.com/Juhaskog/MaTi/blob/main/Docs/Pictures/WinSCP%20asennus2.png)

**1.** **Valitse ohjelma ja paina hiiren kakkosnäppäintä**

**2.** **Valitse: Run as administrator**

## Asennuksen valinta 

![asennus](https://github.com/Juhaskog/MaTi/blob/main/Docs/Pictures/WinSCP%20asennus3.png)

**Valitaan Typical asennus.**

## Käyttöliittymän valinta

![](https://github.com/Juhaskog/MaTi/blob/main/Docs/Pictures/WinSCP%20k%C3%A4ytt%C3%B6liittym%C3%A4n%20valinta.png)


**1.** **Valitse Commander asetus**
**2.** **Valitse next**


## Install

![](https://github.com/Juhaskog/MaTi/blob/main/Docs/Pictures/WinSCP%20asennus4.png)

**1.** **Paina Install**

## Asennuksen viimeistely

![](https://github.com/Juhaskog/MaTi/blob/main/Docs/Pictures/WinSCP-5.17.9-Setup_(1).tmp_ACr4pJm82Y.png)

**1.** **Paina Finish**

## WinSCP sisäänkirjautuminen
Ohjelma pyytää ensimmäisen ftp-pelvelimen tiedot:

![](https://github.com/Juhaskog/MaTi/blob/main/Docs/Pictures/WinSCP_eUzEuA6WKd.png)

| Asetus | Arvo |
|---|---|
| 1 Protocol | FTP
| 2 Hostname | itftp.raisioakk.fi
| 3 User name| itedu
| 4 Password | Q2werty

> :warning: **Tallenna yhteysasetukset ennen yhteydenmuodostamista**

## FTP käyttöliittymä

![](https://github.com/Juhaskog/MaTi/blob/main/Docs/Pictures/WinSCP%20k%C3%A4ytt%C3%B6liittym%C3%A4.png)

**1.** **Istunnon nimi**

**2.** **Valikko**

**3.** **Tiedoston siirto asetukset**

**4.** **Istunto valikko**

**5.** **Omat tiedostot**

**6.** **Ftp-tiedostot**

**7.** **Lataus/toiminto palkki**


## Tiedostojen siirto

![](https://github.com/Juhaskog/MaTi/blob/main/Docs/Pictures/Ftp%20siirto.png)

**1.** **Paina tiedostoa minkä haluat ja raahaa omiin tiedostoihin (kuva2)**










Koodilohko
```
Destination location:
      C:\Program Files (x86)\WinSCP

Setup type:
      Typical installation

Selected components:
      WinSCP application
      Drag & drop shell extension (allows direct downloads, may require restart)
      Pageant (SSH authentication agent)
      PuTTYgen (key generator)
      Translations

Additional tasks:
      Enable automatic check for application updates (recommended)
         Enable collecting anonymous usage statistics
      Create a desktop icon
      Add upload shortcut to Explorer's 'Send to' context menu
      Register to handle URL addresses

Initial user settings (can be changed later)
      Commander
```



