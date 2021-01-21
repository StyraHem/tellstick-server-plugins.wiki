Shelly är WiFi enheter som gör ditt hem smart. Det finns allt från inbyggnadspuckar, kontakter, lampor och sensorer (temp/luftfuktighet). Prisvärt och enkelt att installera samtidigt som det är dubbelriktad kommunikation för säker styrning.

Shelly produkter köper du hos; [Kjell & Company](https://www.kjell.com/se/sortiment/hem-kontor-fritid/smarta-hem/wi-fi/shelly), [StyraHem.se](https://www.styrahem.se/c/126/shelly), m.nu, Dustin och [Loh Electronics](https://www.lohelectronics.se/hemautomation/wifi-1448), [NetOnNet](https://www.netonnet.se/search?query=Shelly) med fler.

Mer information finns på engelska här:
https://github.com/StyraHem/tellstick-server-plugins/blob/master/shelly/README.md

## Facebook support-grupp

Vi har skapat en grupp på Facebook där vi kan diskutera och hjälpas åt med denna integration. 

https://www.facebook.com/groups/shellyfortellstick

## Installera Shelly plugin for Tellstick

Din Tellstick måste köra version 1.3.1 eller senare.

För att installera Shelly plugin för Tellstick behöver du ladda ner filen på din dator.

[Download Shelly Plugin 0.2.0 beta 9](https://github.com/StyraHem/tellstick-server-plugins/releases/download/0.2.0b9/Shelly-0.2.0b9.zip)

Eftersom det är en beta måste den installeras manuellt.

Nu måste du ta reda på ip-adressen till din Tellstick.
- Du kan hitta ip-adressen till din Tellstick i mobil-appen Telldus Live (lokalt IP). 
- Använda en appen Fing (Android/iOS). Den skannar av ditt nätverk och du hittar den som Telldus Technologies.
- Titta efter adressen på din DHCP server.

Gå in på den adressen med din webbläsare och logga in med dina uppgifter. Namn och lösenord är samma som du har på Telldus Live.

- Välj Plugins (beta) i menyn till vänster.
- Klicka på knappen "Manual upload" uppe i vänstra hörnet.
- Välj filen som du laddade ner tidigare.
- Ibland måste Tellsticken startas om, det finns en knapp för det högst upp.
- Nu har du fått en ny meny till vänster som heter Shelly. Där ska alla dina Shelly-enheter automatiskt synas.
- Här kan du döpa (rename) om enheterna för att enklare känna igen dem.

Nu är du färdig med installationen och enheterna ska även finnas i Telldus Live.

[Här finns mer information om Shelly plugin och hur man kan använda den från LUA skript.](https://github.com/StyraHem/tellstick-server-plugins/blob/master/shelly/README.md)

Skicka gärna feedback m.m. till info@styrahem.se

[[https://github.com/StyraHem/tellstick-server-plugins/blob/master/shelly/img/screencapture1.png]]