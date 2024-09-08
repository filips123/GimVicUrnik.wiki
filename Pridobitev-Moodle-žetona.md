# Moodle žeton

Nastavljanje Moodle žetona omogoča ogled dokumentov iz spletne učilnice brez dodatne prijave.
Nastavljanje žetona ni obvezno, vendar se boste sicer pred ogledom dokumentov morda morali prijaviti.

> [!Caution]
> Žetona ne zaupajte nikomur, saj omogoča prijavo v spletno učilnico z vašim računom.
> Žeton se shrani v shrambo spletne aplikacije in se ne pošilja strežnikom, razen spletni učilnici.
> Viden bo v vaši zgodovini brskalnika, zato jo primerno zavarujte oziroma skrite. 

## Pridobitev žetona

1.&nbsp;Kopirajte sledeči URL:

```
https://ucilnica.gimvic.org/login/token.php?username=USERNAME&password=PASSWORD&service=moodle_mobile_app
```

<br>

2.&nbsp;Polji `USERNAME` in `PASSWORD` zamenjajte s svojim uporabniškim imenom in geslom, ki ga uporabljate za prijavo v spletno učilnico:

```diff
- https://ucilnica.gimvic.org/login/token.php?username=USERNAME&password=PASSWORD&service=moodle_mobile_app
+ https://ucilnica.gimvic.org/login/token.php?username=janeznovak&password=geslo123&service=moodle_mobile_app
```

V kolikor uporabniško ime ali geslo vsebuje šumnike (ali katerekoli [druge znake](https://en.wikipedia.org/wiki/Percent-encoding), ki jih ni mogoče uporabljati v spletnem naslovu), jih je potrebno URL enkodirati. To lahko storite tako, da na spletni strani [URL Encoder](https://www.urlencoder.org/) prilepite vaš URL s spremenjenima poljema `USERNAME` in `PASSWORD`.

<br>

3.&nbsp;Prilepite URL v naslovno vrstico brskalnika:

![Primer Moodle URLja](https://github.com/user-attachments/assets/f68b17fe-4bb8-4451-bec7-4b64dd721ae8)

<br>

4.&nbsp;Kopirajte tekst pod poljem `token`:

![Primer Moodle žetona](https://github.com/user-attachments/assets/1e865fb0-b0bd-4d6f-a862-71e65a2b1cae)

<br>

5.&nbsp;Prilepite vaš `token` v vnosno polje:

![Vnos Moodle žetona](https://github.com/user-attachments/assets/d1715247-0529-40f2-9c41-319d400b1457)

<br>

6.&nbsp;Kliknite **V redu** in vaš žeton bo shranjen. 
