# Moodle žeton

Moodle žeton je način, kako lahko mobilna aplikacija moodle dostopa do spleten učilnice. Prek nje se pogovarja s spletno učilnico preko [API](https://en.wikipedia.org/wiki/API)ja.

Poleg tega omogoča tudi, da si lahko datoteke iz spletne učilnice ogledamo ne da bi se rabili prijaviti v njo preko uporabniškega imena in gesla. 

**POZOR: Moodle žeton je nadomestilo gesla in uporabniškega imena, zato ga skrbno pazite. Pri uporabi spletne strani ostane žeton v zgodovini iskanja - zato ga uporabljajte le na napravah, ki so zaklenjene in pod vašim nadzorom (telefon, moj osebni računalnik itd.)**

Uporaba žetona v aplikaciji GimVičUrnik je varna, ker žetona nikoli ne pošilja na strežnik - ker je koda odprtokodna to lahko preverite tudi sami.

## Pridobitev žetona

Žeton pridobite tako, da uporabite naslednji url:  
`https://ucilnica.gimvic.org/login/token.php?username=USERNAME&password=PASSWORD&service=moodle_mobile_app`

V kolikor geslo ali username vsebujeta ne [URL-safe](https://en.wikipedia.org/wiki/Percent-encoding) znake (torej ćčžš itd.) potem jih je treba najprej [URL encodad](https://www.urlencoder.org/). 

Polji `USERNAME` in `PASSWORD` zamenjajte z svojim uporabniškim imenom in geslom, tako da dobite url podoben naslednjemu:  
`https://ucilnica.gimvic.org/login/token.php?username=janeznovak&password=test123&service=moodle_mobile_app`  

Ko boste ta link prekopirali v naslovno vrstico brskalnika, bo ta vrnil nekaj podobnega temu:
<img width="618" alt="Untitled" src="https://user-images.githubusercontent.com/50552689/185997443-0a813830-a515-4c8a-b40a-be654e322a19.png">
<br>
<br>
Prekopirajte text pod token (NE privattoken) in ga brez narekovajev prekopirajte v naslednje okence v aplikaciji.  
![unknown](https://user-images.githubusercontent.com/50552689/185997152-e84c2353-c2c7-40a7-bcc6-aabfda35c9a1.png)
<br>
Kliknite `V REDU` in žeton bo shranjen.  