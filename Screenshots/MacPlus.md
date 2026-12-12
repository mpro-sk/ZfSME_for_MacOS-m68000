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
   editor pre editáciu zdrojového .tex súboru, a platí to aj naopak. Malou
   útechou je fakt, že textový edior BBEdit aj DVI prehliadač OzTeX-u sa po
   opätovnom spustení vrátia na miesto pred ich ukončením.

2. Rýchlosť procesora Motorola 61000 použitá Macintosh Plus bola nízka, keďže
   taktovacia frekvencia bola len 8 MHz. Napríklad generovanie 19 strán 
   najmenšieho formátu 78 x 78 mm, určeného pre obrazovku mobilu s takýmto
   displejom, ktorého obsahom bola okrem úvodnej strany, predslovu a edičnej
   poznámky len kapitola pre kontrolu diakritiky, trval preklad do DVI súboru
   281 sekúnd pri nastavenej pôvodnej rýchlosti na emulátore Mini vMac
   (MacPlus-Trilogie-TestDia-Run.png). Preklad celej zbierky s 901 stranami
   tohto formátu trvalo 440 sekúnd pri nastavenej 16 násobnej rýchlosti 
   emulátora (MacPlus-vMacSpeed.png, MacPlus-Trilogie-Run.png), takže na 
   reálnom počítači by trval preklad skoro 2 hodiny. Pre správne zobrazenie
   generovaných častí z .ref súboru sú pritom potrebné aspoň dva preklady.
   Uvedený DVI súbor slúži len pre zobrazenie, ale pre reálne použitie (pri
   použití formátov pre tlač) zostáva ešte prevod do .ps súboru, v tomto 
   prípade pomocou OzDVIPS.


