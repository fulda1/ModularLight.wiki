Z hlediska hardware teoreticky potřebujeme pět typů modulů. Dva napájecí a tři pro LED. Nicméně modul pro LED s vlastním efektem a modul pro LED řízenou z napájecí stanice je víceméně totožný. Pokud použijeme vývodově kompatibilní mikrořadiče (nejmenší řadič typu PIC10F200 nemá dost prostředků na vyhodnocení DCC signálu, ale o něco větší PIC10F322 již ano), pak nám stačí vytvořit jednu desku, kterou osadíme jiným řadičem a pro jednoduší variantu ne-osadíme rezistor pro sledování polarity napájení.  
  
# Základní napájecí modul
Základní napájecí modul je velmi triviální záležitost. Jedná se jen o dva konektory. Jeden pro připojení USB a druhý pro připojení modulů s LED. Tedy náš stohovatelný konektor.  
