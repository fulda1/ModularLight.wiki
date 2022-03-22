V naší stavebnici potřebujeme moduly, které přivádí napájení a pak moduly, které ovládají jednotlivé LED. Nejprve se zaměříme na napájecí moduly. V nejjednodušším případě stačí napájecí vývody USB konektoru připojit na naše stohovatelné konektory a napájení je hotové. Takovéto napájení bude určitě dostatečné pro LED, které pouze svítí, nebo které používají nějaký samostatný efekt. Pro moduly, které mají vytvářet složitější efekt, bude nutné použít nějaké sofistikovanější rozhraní.  
  
Pro sofistikovanější rozhraní se můžeme inspirovat například u protokolu DCC. Ten umožňuje distribuovat napájení a data zároveň „po dvou drátech“. Pro komplexnější efekty tedy použijeme napájecí modul založený na přepínání polarity napájecího napětí, který v sobě bude obsahovat logiku pro vytváření požadovaného efektu.  
  
Modulů pro ovládání LED budou v zásadě existovat tři druhy. Vychází to už z počátečního rozdělení.  
  
Jednoduchý modul, který obsahuje jen svítící LED. Vzhledem k tomu, že připojení provádíme pomocí dvou drátů bez označení polarity (a v případě použití digitálního rozhraní je napájení dokonce střídavé), použijeme na modulu ještě usměrňovací můstek a drobný filtrační kondenzátor. Tím se zvedne užitnost modulu a uživatel není nucen sledovat polaritu vedení. Pokud potřebuje dejme tomu použít prodlužovací vedení, prostě vezme „nějaké dráty“ a „nějak to propojí“ a zařízení bude ve většině případů fungovat.  
  
Modul LED s vlastním efektem není o mnoho složitější. Napájení je stejné jako u předchozího, jen LED není připojení přímo, ale je připojená na výstup mikrořadiče (procesoru), který obsahuje předpis pro blikání LED. Vzhledem k minimálním nárokům na mikrořadič nám velmi dobře poslouží ty nejmenší a nejlevnější řadiče typu PIC10F200 nebo podobné.  
  
Poslední modul pro LED blikající v komplexním efektu bude zase velmi podobný s předchozím. Jediný rozdíl zde bude v tom, že mikrořadič musí navíc sledovat polaritu napájecího napětí. To v našem případě bude znamenat pouze zavedení napájecího napětí „před usměrněním“ na vstup procesoru. Tak jak je běžné pro nejzákladnější DCC dekodéry. Program pro mikrořadič pak bude vyhodnocovat signál a nastavovat jas LED podle příkazů, které dostane od napájecího modulu.  
  
Malé [VIDEO](https://youtu.be/WeDALpaFwZQ) s ukázkou jednotlivých modulů.