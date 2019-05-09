# 2019-05-09

## Vad har jag gjort
Jag har gått igenom mitt dokument och dokumenterat vad funktionerna gör på ett troligen korrekt sätt.
## Vad har varit svårt
Där jag inte hade exempel på hur jag skulle komentera satt jag fast tills jag fick hjälp över hur jag borde hantera det. detta var saker som min bild uppladdning och funktionerna som visade separata saker på redan existerande sidor som produkterna i home. 
## Vad ska jag gör till nästa gång
Jag ska fixa till så att hela sidan är säker och ger meddelanden om fel så jag kan fullfölja mina kommentarer och kunna fokusera på hur jag kan optimera sidan.
# 2019-05-03

## Vad har jag gjort
Jag har fixat så att man kan ha en varukorg som användare och att man kan lägga till produkter i korgen samt ta bort saker från korgen och börjat göra så att min sida inte krashar utan hanterar errors. Den har också börjat kunna ge meddelanden till dig om vad som du gjort fel som orsakade en crash.
## Vad har varit svårt
Att förstå mig på hur jag skulle koppla model och appen för att slippa göra redirects i min model.rb. 
## Vad ska jag gör till nästa gång
Jag ska försöka bygga upp mer gates på sidan så att användaren vet vad som gick fel varje gång och göra den mer hack säker.
# 2019-05-02

## Vad har jag gjort?
På sidan kan man nu see produkter på home sidan och när en ny produkt lagts upp eller tas bort uppdateras detta. Jag har försökt göra så man kan lägga in produkter i en varukorg men det har inte fungerat då jag inte förstår hur det ska fungera.
## Vad har varit svårt?
Att förstå hur jag ska koppla mina databaser för att lägga till något i varukorgen och detta har ännu inte blivit löst.
## Vad ska jag göra imorgon.
Allt.
# 2019-04-25

## Vad har jag gjort idag?
Jag har idag fått hjälp med att fixa så att sidan kan ta emot bilder och ladda upp bilder till databasen med ett nytt namn. Jag har använt mig av byebug för att förstå problemen och programmet krachar inte nu längre när en produkt läggs till. 
## Vad har varit svårt?
Det har varit svårt att förstå var jag skulle hämta slut strängen till bilderna men med hjälp från david och en split kan jag nu börja introducera olika bildtyper utan restriction på hur många tecken identifikationen har.
## Vad ska jag göra till nästa gång?
Jag ska börja med att lista alla produkterna och arbeta med en kundvagn som produker ska kunna läggas i innan de köps.
# 2019-04-11

## Vad har jag gjort idag?
Under veckan och idag har jag fixat så att man kan registrera en användare och logga in på sidan. Med detta har jag lagt till en authentification så att man inte kan surfa in på sidan utan att logga in först. Jag har skapat en post så man kan lägga upp produkter på sidan som är kopplade till användarens ID. Detta gör jag så att man kan senare enklare genomföra köpdelen av sidan. Under lektionen idag har jag med hjälp av david struktuerat så man ska kunna ladda upp bilder på sidan i samband med produkterna. Det gör att sidan tar från en temp fil och kopierar över filen till en pulic mapp med ett nytt namn för att sidan inte ska krrasha om två bilder med samma namn laddas upp. jag har också kollat på hur man ska bygga en sökmotor på sidan.
## Vad har varit svårt?
Svårt idag har varit att förstå exakt hur jag skulle strukturera sidans authentification samt hur exakt det fungerar att ladda upp en bild. med hjälp från david har jag idag mer förståelse över hur man gör för att ladda upp bilder samt hur authentificationen jag använde mig av fungerade. Jag har haft problem med hur jag ska strukuera min CSS på bäst sätt men också hur en sökmotor är uppbyggd. 
## Vad ska jag göra till nästa gång?
Nästa gång ska jag strukuera simpel CSS kod för att kunna lista produkterna på sidan samt koppla produkterna till profilsidan så en person ska kunna se och ändra i produkter hen har laddat upp på sidan. efter detta och om bilderna fungerar som de ska så ska jag börja kolla på hur en sökmotor fungerar och försöka strukuera ett sätt att kunna leta reda på key words i min data bas att utgå efter i sökningen . om det är tid över ska jag kolla exakt hur java scriptet ska utformas så jag kan skapa själva köp och sälj delen av sidan som är sjäva syftet.
# 2019-04-04

## Vad har jag gjort idag?
Idag har jag strukturerat mitt första er diagram utkast som jag lagt in på misc filen i projektet. Jag har byggt upp innloggnings sidan för hemsidan samt registrerings sidan och använt mig av en model.rb för att bättre strukturera min kod. Då jag mötte problem i hur jag skulle strukturera min registrerings sidan började jag bygga upp länkar för resten av sidan efter inloggning som home sidan där man ska kunna söka, lägga upp och köpa produkter. jag byggde också upp grunden för att lägga upp en produkt. 
## Vad har varit svårt?
Idag har jag haft problem med hur jag skulle bygga upp koden med hjälp av model.rb då jag är ovan vid detta sättet att strukturera kod. Jag har ännu inte löst sidan för att registrera en användare då den har någon redirect fel som jag ska lösa nästa tillfälle. Senare fastnade jag på hur jag skulle bygga en sök motor på sidan och gick vidare till att strukturera en create sida för produkterna men kommer behöva hjälp med att fixa hur man ska kunna lägga upp bilder på sidan. 
## Vad ska jag göra till nästa tillfälle?
Jag ska fixa så att man ska kunna registrera användare och logga in samt göra så att en simpelt inlägg ska kunna laddas up på sidan. om jag har tid ska jag kolla vidare på hur man gör en sökmotor men annars ska jag ta inspiration från evil corp projektet och göra så att varje ny produkt läggs i en lista med max 5 synliga på en gång. liggandes på varnadra följande på sidan under sök baren.
# 2019-03-28

## Vad har jag gjort idag?
Jag har idag gått igenom mitt projekt och börjat på mitt ER diagram samt mitt Sekvensdiagram. 

## Vad har varit svårt?
Jag mötte många problem under dagen då jag har tidigare lite förståelse över hur man borde göra diagram samt att min chrome blev rensad och alla viktiga tidigare sidor försvann. Detta satte mig mentalt tillbaka och efter lång tid med att få tillbaka den förlorade informationen blev det inga framsteg. 

## Vad ska jag göra nästa tillfälle?
Jag ska skriva klart mina diagram och börja strukturera arkitekturen för min kommande sida.