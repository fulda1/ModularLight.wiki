Jak již zaznělo, použitý protokol je velmi inspirovaný protokolem DCC, respektive variantou SSD.
# Elektrický standard
Elektrický standard je velmi zjednodušený. Protokol spoléhá na to, že zařízení jsou napájená napětím 5 V se stejnosměrným proudem. Napájení je přímo použito pro napájení řídících procesorů a budičů. Zároveň platí omezení, že po průchodu budičem a opětovném usměrnění nesmí hladina napětí poklesnout pod úroveň 3,3 V, aby bylo možné bezpečně napájet i procesor v dekodérech.
# Kódování bitu
Kódování bitu je stejné jako u DCC, bit se kóduje pomocí dvou změn polarity signálu. Obě změny (půlvlny) mají stejnou délku. Pro bit hodnoty 1 je délka změny v rozmezí 53 – 61 μs, pro bit hodnoty 0 je délka změny v rozmezí 95 – 900 μs (dlouhé časy zde nemají přidanou hodnotu, bylo by možné se spokojit s rozmezím 95 – 120 μs).
# Struktura paketu
Struktura paketu je zde stejná jako u DCC. Na začátku paketu je takzvaná preambule. Tedy minimálně deset po sobě jdoucích bitů s hodnotou jedna. Následuje oddělovací bit s hodnotou nula. Pak datové bity prvního bajtu, zase oddělovací bit s hodnotou nula, datové bity druhého bajtu a tak dále až za posledním datovým bitem je zakončovací bit s hodnotou jedna.  
![Paket](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/paket.svg)  
Poslední bajt v paketu je vždy kontrolní. Logické XOR všech bajtů v paketu (včetně posledního) dává hodnotu 0x00. Maximální délka paketu je 6 bajtů. Každý dekodér musí být schopen přijmout paket o délce 6 bajtů.
# Adresa
Každý dekodér má svou adresu a vykonává příkazy určené pro tuto adresu. Adresa nemusí být unikátní, pokud má více dekodérů stejnou adresu, reagují na stejné příkazy.  
  
Adresa dekodéru má délku čtyři bity, povolené jsou tedy adresy 0 – 15 (desítkově), nebo 0x0 – 0xF (šestnáctkově). Žádná adresa není vyhrazená jako globální. Každá adresa v rozsahu je rovnocenná. Příkaz, který má být vykonán všemi dekodéry se pozná už podle operačního kódu příkazu.
# Příkaz a adresa
Může existovat až 16 typů příkazů. Příkaz je vždy obsažen v horních čtyřech bitech prvního bajtu. Ve spodních čtyřech bitech je obsažená adresa. Pokud pro daný příkaz nemá adresa význam, je použita hodnota 0. Bajt vzniklý z příkazu a adresy je vždy na začátku paketu a označujeme jej jako hlavičku paketu.  
  
[hlavička] = CCCC AAAA  
CCCC – příkaz. Může existovat až 16 příkazů.  
AAAA – adresa dekodéru, pro který je příkaz určen. Může existovat až 16 adres.  
Za hlavičkou mohou následovat parametry a pak kontrolní součet. Počet parametrů je pro každý příkaz pevně definovaný.  
  
{paket} = {preambule} 0 [hlavička] 0 {[parametry] 0} [XOR] 1
# Kombinování příkazů
Příkaz je možné kombinovat pro více adres. Platí to pro příkazy, které mají jako parametr jeden, nebo dva bajty. Pokud má příkaz jeden bajt parametru, pak je první bajt chápán jako parametr pro příkaz pro dekodér s adresou uvedenou v hlavičce. Druhý parametr je pak parametr stejného příkazu pro dekodér s adresou o jednu větší, než je adresa v hlavičce. Třetí parametr je parametr pro adresu o dvě větší a čtvrtý parametr je pro dekodér s adresou a tři větší. Pokud dojde k přetečení adresy, začíná se zase adresou 0 (za adresou 15 následuje adresa 0). Více než čtyři parametry nelze kombinovat, aby nedošlo k překročení délky paketu 6 bajtů.  
  
Podobně lze sloučit dva příkazy, které mají dva bajty parametrů.  
# Seznam příkazů
0x0 – NOP. Tento příkaz nemá určenou adresu a nemá žádná data. Dekodéry jej mohou ignorovat  
  
0x1 – Nastavení adresy (programování adresy). Adresa „A“ uvedená v příkazu je již nová adresa. Tento příkaz má právě jeden parametr. Parametr je zopakování adresy, tedy 0x0A. Adresa v parametru a adresa v hlavičce musí být stejná. Dekodér po obdržení tohoto příkazu začne blikat tolikrát, jaká je jeho aktuální (nová) adresa. Pokud dekodér již zahájil blikání na základě předchozího příkazu, nejprve dokončí blikání. Tyto příkazy nemá smysl slučovat.  
  
0x2 – Nastavení intenzity světla na hodnotu X. Tento příkaz má jeden parametr. Mohou tedy být sloučeny až čtyři příkazy za sebou. Parametr určuje intenzitu světla. Hodnota 0 znamená úplně zhasnutou LED, hodnota 0xFF znamená maximální intenzitu světla.
  
Další příkazy zatím nebyly definovány.  
# Detail příkazů
## 0x0 – NOP
Tento příkaz nemá žádnou informační hodnotu. Je určený pouze k tomu, aby master mohl napájet sběrnici. Dekodéry mohou tento příkaz ignorovat. Pokud mají započatou nějakou činnost, pokračují v této činnosti beze změny.  
  
Tento příkaz nemá žádnou cílovou adresu, data v cílové adrese jsou ignorována. Nejčastěji se používá adresa 0, ale jakákoli jiná adresa je považována za správnou.  
![NOP](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/pr_NOP.svg)  
xxxx – Libovolná adresa, nemá žádnou hodnotu. Nejčastěji se používá adresa 0000.
## 0x1 – Nastavení adresy
Nastavení adresy (programování adresy). Adresa je jediná věc, která se na dekodéru nastavuje. Dekodér musí ověřit všechny kontrolní informace, než provede zápis adresy.  
  
Příkaz má právě jeden parametr a nelze jej kombinovat. Parametr opakuje adresu, která se má zapsat do dekodéru. Adresa uvedená v hlavičce a v prvním parametru musí být stejná, je to vždy nová adresa. Dekodér rozpozná příkaz podle hlavičky, adresu použije jako novou adresu.  
  
Při obdržení příkazu 0x1 dekodér zahájí blikání, počet bliknutí odpovídá aktuální adrese. V případě, že dekodér rozpozná paket 0x1, který má rozdílnou adresu v hlavičce a v datech, potom zahájí blikání podle aktuální adresy, ale neprovede změnu adresy.  
![ADR](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/pr_ADR.svg)  
aaaa – Adresa, která má být zapsána do dekodéru jako nová adresa.
## Nastavení intenzity světla
Tento příkaz má jeden parametr, novou hodnotu intenzity. Hodnota 0 znamená zhasnutou LED, hodnota 0xFF znamená maximální intenzitu. Mezi těmito hodnotami se předpokládá lineární rozdělení.  
  
Příkaz je možné slučovat, pokud tedy dekodér obdrží příkaz s jedním parametrem, pak se jedná o příkaz pouze pro dekodér s adresou uvedenou v hlavičce. Pokud dekodér obdrží příkaz se dvěma parametry, pak je první parametr určen pro dekodér s adresou uvedenou v hlavičce a druhý parametr je určen pro dekodér s adresou o jednu větší (při přetečení za adresou 15 následuje adresa 0). Analogicky pro tři a čtyři adresy.  
![PWM](https://raw.githubusercontent.com/fulda1/ModularLight/main/images/pr_PWM.svg)  
aaaa – Adresa prvního dekodéru, kterému je příkaz určen  
xxxx xxxx – Intenzita světla pro dekodér s adresou „aaaa“  
yyyy yyyy – Intenzita světla pro dekodér s adresou „aaaa+1“ (po adrese 15 následuje adresa 0)  
zzzz zzzz – Intenzita světla pro dekodér s adresou „aaaa+2“ (po adrese 15 následuje adresa 0)  
iiii iiii – Intenzita světla pro dekodér s adresou „aaaa+3“ (po adrese 15 následuje adresa 0)  
