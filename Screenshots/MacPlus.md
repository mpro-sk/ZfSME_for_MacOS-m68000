V tomto adresári sa nachádzajú kópie obrazoviek z emulátora Mini vMac, ktorý
pracuje s ROM Macintosh Plus a emuluje jeho verziu s 4 MB RAM. Tieto obrázky
majú názov MacPlus*.png. Použitý je System 7.0.1:

https://archive.org/download/AppleMacintoshSystem701/System7_0_1.img

ktorý umožňuje používanie národných klávesníc pre editovanie zdrojových .tex
súborov. Pokiaľ to nie je potrebné, je možné pre úsporu alokovanej pamäte pre
systém použiť napr. System 6.0.8 s ktorým funguje OzTeX tiež. Pre správne
zobrazenie textov v použitom kódovaní Mac CE je potrebné do systému doplniť
CE varianty systémových fontov, napr. Monaco CE, a tieto v textovom editore
aj použiť. Pre minimalizovanie obsadenia RAM systémom 7 je vhodné obmedziť
štart rozšírení, kde som v adresári :System Folder:Extensions: ponechal len
Finder Help a ostatné rozšírenia som presunul inam, aby sa nenačítali, tak ako
je na to aj kópii obrazovky MacPlus-Extensions.png.

Zároveň je minimalizovaná veľkosť diskovej cache na hodnotu 32 kB, tak ako je
to znázornené na MacPlus-Memory.png. Výsledkom týchto pamäťových optimalizácií
je voľná RAM o veľkosti 3180 kB (MacPlus-About.png), pretože pre beh OzTeX
budeme potrebovať nastaviť aspoň 3128 kB, tak ako je to nastavené na obrazovke
MacPlus-OzTeX-Info.png. Pri takto nastavenej pamäti je možné "reálne" použitie
formátu csplain aj so súborom makier OPmac bez toho, aby pri preklade súboru
Trilogie.tex, aj v prípade maximálneho rozsahu zbierky (všetky tri novely),
nedošlo k vyčerpaniu pamäte. Slovo "reálne" je v úvodzovkách z dvoch dôvodov:

1. Pokiaľ beží OzTeX, nie je možné spustiť ani pamäťovo nenáročný textový
   editor pre editáciu zdrojového .tex súboru, a platí to aj naopak. V tomto
   prípade nepomôže ani použitie System 6.0.8 so spustením MultiFinder-u, 
   ktorý už umožňoval multitasking aplikácií. Malou útechou je fakt, že 
   textový edior BBEdit aj DVI prehliadač OzTeX-u sa po opätovnom spustení
   vrátia na miesto pred ich ukončením.

2. Rýchlosť procesora Motorola 61000 použitá Macintosh Plus bola nízka, keďže
   taktovacia frekvencia bola len 8 MHz. Napríklad generovanie 11 strán 
   formátu 96 x 128 mm, určeného pre čítačku kníh Amazon Kindle s takýmto
   displejom, ktorého obsahom bola okrem úvodnej strany, predslovu a edičnej
   poznámky len kapitola pre kontrolu diakritiky, trval preklad do DVI súboru
   265 sekúnd pri nastavenej pôvodnej rýchlosti na emulátore Mini vMac
   (MacPlus-Trilogie-TestDia-Run.png). Preklad celej zbierky s 537 stranami
   tohto formátu trvalo 389 sekúnd pri nastavenej 16 násobnej rýchlosti 
   emulátora (MacPlus-vMacSpeed.png, MacPlus-Trilogie-Run.png), takže na 
   reálnom počítači by trval preklad pribižne 1 a 3/4 hodiny. Ak sa použili
   systémové fonty (čo sa robí pomocou virtuálnych fontov) je potrebné počítať
   aj s úpravou DVI súboru, čo môže trvať niekoľko minút naviac. Pre správne
   zobrazenie generovaných častí z .ref súboru sú pritom potrebné aspoň dva
   preklady. Uvedený DVI súbor slúži len pre zobrazenie, ale pre reálne 
   použitie (pri použití formátov pre tlač) zostáva ešte prevod do .ps 
   súboru, v tomto prípade pomocou OzDVIPS. Toto je časovo rovnako náročné,
   ako preklad do DVI súboru.
   
V súbore Mac630-MacPlus-Trilogie-Tiraz.png je ukážka obrazoviek z emulátorov
Macintosh Quadra/Performa 630 ako aj Macintosh Plus. Výstup je rovnaký, len
použité rozlíšenie obrazoviek je iné. Keďže sa v tomto prípade použil systémový
font rodiny New Century, je výstup dobre čitateľný aj pri nižšom rozlíšení.
Pre porovnanie je tu aj obrazovka Macintosh Plus pri použití CS varianty fontu
Computer Modern, ktorý je pri rovnakej veľkosti zväčšenia oveľa horšie 
čitateľný (MacPlus-Trilogie-Tiraz.pk.png), aj keď na CRT monitore tohto 
počítača by to vyzeralo lepšie. Obdobne je to pri zobrazení generovaného obsahu
pri teste diakritiky MacPlus-Trilogie-TestDia.png a 
MacPlus-Trilogie-TestDia.pk.png. V súboroch MacPlus-Trilogie-Doslov_1.png a
MacPlus-Trilogie-Doslov_2.png je zobrazenie rôznych veľkostí písma na jednej
strane, kedy je pri zobrazení pomocou systémových fontov ukázaná dobrá 
čitateľnosť aj pri menších veľkostiach, ktoré sú použité v poznámke pod čiarou.

V súbore MacPlus-Trilogie-csr10.300pk-3_6_9.png je ukážka čísel 3, 6 a 9, ktoré
majú deformované ťahy pri použití písma csr10 pre rozlíšenie 300 dpi. Zväčšenie
je nastavené na 100 %, takže deformácie sú dobre viditeľné. Toto písmo bolo
generované aplikáciou OzMF, čo je integrovaná verzia METAFONT-u ktorú obsahuje
distribúcia OzTeX. Z pamäťových dôvodov nedôjde ku generovaniu bitmapových pk
súborov na Macintosh Plus automaticky pri otvorení DVI súboru. Pokiaľ chcete
tieto deformácie odstrániť, bolo by potrebné inak nastaviť niektoré parametre
pre METAFONT, ktoré sa používajú generovanie .pk súborov v nástroji MakeTeXPK,
alebo je možné použiť .pk súbory z inej (dobovej) distribúcie CSTeX-u,
napríklad z emTeX, ktorá sa používala v 90. rokoch pre DOS alebo OS/2.
  

<!--
Počítač Macintosh Plus mal už rozhranie SCSI, takže bolo možné pripájať
množstvo rôznych zariadení a zároveň poskytovalo, na tú dobu (predstavenie
tohto modelu bolo v roku 1986 a ukončenie výroby v roku 1990), veľkú rýchlosť,
takže nebol problém pripojiť externý disk alebo skener. Toto, v kombinácii s
možnosťou mať až 4 MB RAM, umožnilo používanie novej generácie aplikácií.
Dá sa povedať že práve tento počítač stál pri zrode DTP, keďže cenovo už bol
dostupný aj pre menšie firmy, alebo jednotlivcov. Skúšal som preto porovnať
aj rýchlosť zobrazovania strany v QuarkXPress 3.3, ktorý na tomto počítači 
funguje tiež, s prehliadačom DVI v OzTeX. Je zaujímavé, že v tom Quark-u je
zobrazovanie rýchlejšie, aj keď sa používajú rovnaké systémové fonty, ktoré
sú vykreslovené pomocou QuickDraw.
-->



