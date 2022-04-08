# 🖥️ Onderzoek verschillende browsers
 
## ✍🏼 Introductie:
In onderstaand onderzoek heb ik onderzocht en gedocumenteerde hoe de verschillende gebruikte technieken daadwerkelijk werken in verschillende browsers. Ik heb dit onderzoek uitgevoerd, door de door het door mij gemaakte formulier daadwerkelijk te proberen in verschillende browsers. Voor dit onderzoek heb ik de volgende browsers gebruikt: Google Chrome, Safari en Internet Explorer.

## 📚 Geteste HTML technieken:

1. Heading 1 (h1):
   
   - Safari: Safari ondersteund de H1 tag goed, alleen op oudere versies van Safari is het niet compleet zeker of de H1 tag ondersteund word.
   - Chrome: Chrome ondersteund de H1 tag ook goed, alleen is op de oudere versie van Chrome het niet zeker of de H1 tag ook even goed ondersteund 
     word
   - IE: Internet Explorer ondersteund de H1 tag ook goed, alleen de oude versie van IE kan geen zekerheid geven of de H1 tag werd ondersteund.

2. Formulier (form):

   - Safari: Safari ondersteund de form tag goed, alleen is het vanaf 2010 niet zeker of de form tag ook goed werd ondersteund. De laatste resultaten 
     geven aan dat de form tag vanaf 2021 word ondersteund, maar dit is natuurlijk nogal recent.

   - Chrome: Chrome ondersteund de form tag goed, alleen Chrome browsers van versie 4 tot 9 ondersteunen de form tag niet.

   - IE: Internet Explorer word volgens de Can I Use site niet ondersteund, maar tijdens mijn test kon ik de form tag in HTML gewoon in IE gebruiken 
     zonder problemen.

3. Input:

   - Safari: Safari ondersteund het input element in HTML goed, alleen van versie 3.1 tot 5 is niet bekend of input in die versies ook goed werd
     ondersteund.

   - Chrome: Chrome ondersteund het input element bijna altijd, alleen in versie 4 tot 14 en 21 tot 25 is niet zeker of het input element goed werd 
     ondersteund.

   - IE: Internet Explorer ondersteund het input element ook goed, alleen de versie 6 tot 9 ondersteunen het input element niet.

## 💅🏼 Geteste CSS technieken:

1. Flexbox: 
   
   - Safari: Safari ondersteund de flexbox properties goed, alleen in versie 3.1 tot 6 moet gebruik gemaakt worden van de `-webkit-` prefix.

   - Chrome: In Chrome worden de flexbox properties ook goed ondersteund, alleen in versie 4 tot 20 moet de `-webkit-` prefix worden gebruikt.

   - IE: Internet Explorer ondersteund de flexbox propertys ook, maar alleen met het gebruik van de `-ms-` prefix. Versie 6 tot 9 word zelfs helemaal 
     niet ondersteund.

## 🖖 Geteste JavaScript technieken:

1. Fetch:

   - Safari: Safari ondersteund de fetch api in JavaScript goed, alleen de versie 3.1 tot 10 ondersteund fetch niet.

   - Chrome: Chrome ondersteund de fetch api in JavaScript redelijk. In versie 4 tot 39 is de fetch api helemaal niet ondersteund en in versie 40 en 41 
     door gebruik te maken van `ServiceWorkers` en door Experimental Web Platform Features aan te zetten in `chrome://flags`. Dit is dus verre van 
     ideaal.

   - IE: Internet Explorer ondersteund voor zover bekend de fetch API niet. Dit is jammer, maar er is een manier om hier omheen te programmeren, deze 
     manier lees je hieronder.

   Oplossing:

    - De makkelijkste manier om het probleem met de fetch API op te lossen, is door gebruik te maken van feature detection in JavaScript. De oplossing 
      werkt als volgt: Er word via JavaScript standaard gebruik gemaakt van een endpoint die wijst naar een node back-end, dit zodat het formulier altijd 
      kan worden verstuurd en de data aan de api kan worden toegevoegd. Dit is perfect, omdat hiervoor geen fetch gebruikt hoeft te worden in de browser 
      van de gebruiker. Daarnaast is er een client-side JavaScript bestand wat nagaat of de fetch api in de browser word ondersteund, dit gebeurd door de 
      volgende code te gebruiken: 
    
      <br>

      ```js
        if (window.fetch) {
        // run my fetch request here
        } else {
        // do something with XMLHttpRequest?
        }
      ```

2. querySelector:

   - Safari: De querySelector methode in JavaScript word sinds 2021 door Safari ondersteund, dit is uiteraard nog niet lang en een hoop gebruikers zullen 
     nog op oude versies van Safari zitten. Hier heb ik al een oplossing voor bedacht, deze staat onderaan uitgelegd.

   - Chrome: Chrome heeft eigenlijk hetzelfde 'probleem' als Safari. De querySelector word wel ondersteund, maar nog niet lang genoeg, ook hierbij zullen 
     een hoop gebruikers nog op de oudere versies van Chrome browsen.

   - IE: Internet Explorer daarentegen ondersteund de querySelector al volledig sinds versie 9 - 10 in 2012. Alleen versie 6, 7 en 8 werken niet tot 
     matig.

    Oplossing:
    
    - De makkelijkste manier om het probleem met de querySelector op te lossen is door gebruik te maken van wederom een feature detection, ditmaal op de 
      querySelector zelf. Als de querySelector niet ondersteund word in de browser kan er gebruik worden gemaakt van, bijvoorbeeld door onderstaande code 
      te gebruiken deze methode is al veel langer ondersteund.
 
      <br>

      ```js
       document.getElementById(id)
      ```

      <br>  

    - Om te kijken of de browser de querySelector ondersteund kan onderstaande code worden gebruikt:

      <br>

      ```js
       if (window.querySelector) {
        // If the querySelector exists
        } else {
        // Do something with document.getElementById
        }
      ```

3. addEventListener:

     - Safari: Safari ondersteund de addEventListener methode van JavaScript 
       goed en ook al sinds 2008. 

     - Chrome: Chrome ondersteund de addEventListener methode van JavaScript 
       ook goed. Chrome ondersteund deze methode al sinds 2010.

     - IE: Internet Explorer ondersteund de addEventListener methode van JavaScript best goed, alleen versie 6 tot 8 word niet ondersteund. IE 
       ondersteund de addEventLister methode sinds 2012.
