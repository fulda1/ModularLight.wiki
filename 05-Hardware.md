Z hlediska hardware teoreticky potřebujeme pět typů modulů. Dva napájecí a tři pro LED. Nicméně modul pro LED s vlastním efektem a modul pro LED řízenou z napájecí stanice je víceméně totožný. Pokud použijeme vývodově kompatibilní mikrořadiče (nejmenší řadič typu PIC10F200 nemá dost prostředků na vyhodnocení DCC signálu, ale o něco větší PIC10F322 již ano), pak nám stačí vytvořit jednu desku, kterou osadíme jiným řadičem a pro jednoduší variantu ne-osadíme rezistor pro sledování polarity napájení.  
  
# Základní napájecí modul
Základní napájecí modul je velmi triviální záležitost. Jedná se jen o dva konektory. Jeden pro připojení USB a druhý pro připojení modulů s LED. Tedy náš stohovatelný konektor.  
![Power schema 1](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/Power1.svg)  
![Power photo 1](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/basic_power.jpg)

  
# Základní LED modul
Základní LED modul je podobně triviální záležitost. Již jsme si vysvětlili význam usměrňovacího můstku na vstupu modulu. Je důležitý proto, aby modul nebyl závislý na polaritě vstupního signálu a aby jej bylo možné napájet také střídavým proudem. Usměrňovací můstek B1 je použit velmi malý typu BAS300x, nebo je možné použít BAS400x. Rezistor R1 je předřadný rezistor pro LED. Lze použít i jinou hodnotu, pokud potřebujeme, aby LED svítila více nebo méně. Kondenzátor C1 je spíše symbolický.  
![LED schema 1](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/LED1.svg)  
![LED photo 1](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/basic_led.jpg)
  
# Rozšířený LED modul
Rozšířený LED modul již vypadá o něco komplikovaněji. Není se však čeho bát. V podstatě je zde navíc pouze procesor a pár nutných rezistorů. Ve schématu je použit procesor PIC10F200 (IC1). Podle programu je možné použít libovolný procesor z rodiny PIC10F20x pro jednoduché samostatné efekty, nebo PIC10F32x pro řízení z napájecí stanice. Rezistor R5 přivádí signál z napájecí stanice do procesoru. Pro jednoduché efekty není potřeba. Na desce je přítomen programovací konektor X2. Ten je užitečný, pokud si osadíte několik desek a program s efekty do nich nahráváte až později. Dále je zde rezistor R6 a LED L2. Ty jsou zde „tak nějak do budoucna“, zatím jsem nevytvořil program, který by je používal. Na druhou stranu na desce jsou v prostoru, který by jinak byl nevyužitý, takže na tom nezáleží.  
  
Při osazování procesoru IC1 se vždy řídíme použitým programem.  
![LED schema 2](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/LED2.svg)  
![LED photo 2](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/effect_led.jpg)
![LED photo 3](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/protocol_led.jpg)

  
# Rozšířený napájecí modul
Rozšířený napájecí modul je poslední modul v naší řadě. Je to asi nejkomplexnější modul z naší stavebnice. Pro přepínání polarity napětí v našem stohovatelném konektoru je použit budič sběrnice TC4427 (IC5). Je to jednoduchý budič, schopný trvale dodávat dodat až 0,5A, což je pro blikající led víc, než je potřeba. Budič je napájen přímo z pěti voltů dodaných USB napáječem. To není příliš obvyklé, ale pro naše použití je to dostatečné. Dále je zde procesor PIC16F15313 (IC2). To je velmi levný procesor, který však disponuje překvapivě velkým množstvím hardwarových prostředků. Je tedy vhodný pro vytváření signálu. Procesor má 4 volné vývody, na kterých je připojen kódový přepínač S1. Hlavní význam tohoto přepínače je při nastavování adresy (o tom bude řeč později). Teoreticky by bylo možné jej využívat i v programech pro vytváření efektů (například změna rychlosti efektu), ale žádný takový efekt jsem nevytvořil. Pozor na jednu drobnost, tento kódový přepínač může propojit programovací vstupy Vpp, ISCPDAT, nebo ICSPCLK na signálovou zem (Vss). Pokud chceme procesor programovat v zařízení, kde je tento přepínač osazen, musí na něm v čase programování být nastavená poloha 0, jinak zápis programu neproběhne správně. Na desce plošných spojů je přepínač tak trochu stranou. To je proto, aby bylo možné tuto část desky odstřihnout, pokud přepínač pro daný efekt nepotřebujeme.  
![Power schema 2](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/Power2.svg)  
![Power photo 2](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/protocol_power.jpg)
