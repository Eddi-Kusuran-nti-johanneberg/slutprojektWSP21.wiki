# Welcome to the slutprojektWSP21 wiki!

# 01/28:
### Idag har jag skapat ett ER-Diagram och skapat flera skisser. 
### ER-Diagrammet består av entiteterna: användare (users), karaktärer (characters), utrustning (items).
## Användare (users)
### Har attributen: id, användarnamn (username) och lösernorddigest (pwdigest)
### Har kardinaliteten: En-till-många med karaktärer då en användare kan skapa flera karaktärer men en karaktär kan inte ägas av flera användare
## Karaktärer (characters)
### Har attributen: id, namn (name), statistik (stats)
### Har kardinaliteten: Många-till-många med utrustning då en karaktär kan äga många olika saker men t.ex ett stålsvärd kan ägas av flera olika karaktärer.
## Utrustning (items)
### Har attributen: id, namn (name), antal (amount) och statistik (stats)
## Skisser
### Skisserna visar skärmen då man ska logga in och skärmen då man ser över sina karaktärer man har skapat.

# 02/04
### Idag har jag skapat en databas utifrån mitt ER-diagram och förbättrat min filstruktur.
### Alla attributen i databasen satte jag som "Not null" och attribut så som id blev "Primary key" och "Unique". Användarnamn blev också "Unique" detta blev dock inte karaktär namnen då det är ok om flera skapade karaktärer har samma namn.
### Angående filstrukturen så har jag förberett en mapp för css och slim filer. Dessutom skapade jag en misc fil för bilder och liknande.

# 02/11
### Idag har jag modifierat både min databas och mitt ER-diagram.
### En ny table har lagts till som heter characters_items_relations. Denna tar hand om relationerna mellan olika karaktärer och vilka "items" de kan äga.

# 02/18
## Sportlov

# 02/25
### Idag har jag tyvärr inte kunnat jobba något då jag har haft alldeles för mycket i andra ämnen som jag var tvungen att fokusera på.

# 03/04
### Idag har jag byggt ett skelett för min hemsida och skapat flera slim filer för kommande sidor.
### Dessutom har jag skapat kod i ruby filen för kommande registrerings och inloggnings funktion