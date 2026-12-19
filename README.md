# Szia – Gustavs ungerska glosor

Glosapp för svenska ↔ ungerska. Tio ord per runda, två lägen (para ihop och fyrval), kategorier, repetition med växande mellanrum, nivåanpassning, statistik och ordlista.

Allt ligger i `index.html`. Framstegen sparas i webbläsaren (localStorage) och kan exporteras/importeras under Statistik.

## Lägen
- **Para ihop** – tio ungerska och tio svenska ord att matcha
- **Fyrval** – fyra alternativ, valfri riktning
- **Lyssna** – hör ordet uppläst och välj rätt betydelse (kräver ungersk röst på enheten)
- **Blanda** – slumpar mellan lägena
- **Oändligt** – fyrval utan slut, med poäng och svit; fel svar måste rättas innan nästa ord
- **60 sekunder** – så många rätt som möjligt på en minut, med rekord

## Synka online
Under Statistik → Synka online kopplar du appen till ett privat GitHub-repo. Där sparas framstegen i `progress.json` efter varje avslutad runda, när appen öppnas och när du lämnar den. Token sparas bara i webbläsaren.
