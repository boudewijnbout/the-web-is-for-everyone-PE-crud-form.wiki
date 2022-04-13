Ik begon met de bouwfase door de GitHub repository vanuit school te forken en een basic node applicatie op te zetten. Hierna heb ik een aantal dependicies geïnstalleerd en een heel standaar formulier in HTML gemaakt. Vervolgens ben ik gaan werken aan het maken van de Node-JS backend, zodat het formulier kan worden verstuurd, ook zonder JavaScript. Toen dit eenmaal werkte ben ik gaan werken aan de front-end JavaScript. Hier heb ik gebruik gemaakt van JavaScript modules en cutting the mustard. Ik begon met het schrijven van een aantal functies, één voor het ophalen van de data uit het formulier en één voor het versturen van de data uit het formulier naar de Chippr API.

Toen dit beide werkte was ik eigenlijk klaar met het project, maar ik wilde nog een success berichtje toevoegen, zodat de gebruiker iets van feedback kreeg als hij het formulier had verstuurd.

## Code conventies

Ik maakte gebruik van een aantal basis principes voor het schrijven van comments, deze zijn als volgt:

### HTML

In HTML maakte ik gebruik van de volgende comment: `<!-- Comment Naam -->`. Deze comment gebruiken wij voor elke section, wrapper en ieder ander element, hierdoor ontstaat er in onze optiek beter leesbare code en is de structuur van het bestand duidelijker.

### CSS

In CSS maakte ik gebruik van de volgende comments: 

<img src="https://github.com/boudewijnbout/saml-zelftestapp-campaign-website-flow/blob/main/assets/images/screenshot-big-comment-css.png">

Bovenstaande comment methode gebruikte ik om grote gedeeltes zoals een header of een nieuwe section af te bakenen in mijn CSS bestand. Ik vind dit persoonlijk erg fijn werken, omdat bij het scrollen door het CSS bestand je oog heel erg wordt getrokken door de grote comments, daarnaast kan je met het zoeken in het CSS bestand ook makkelijker vinden wat je zoekt door het grote comment blok.

Ik gebruikte in CSS ook de enkele regel comment: `/* Comment Naam */`. Deze gebruikte ik in dit project voor het aangeven van kleine dingen, zoals een child van een parent in CSS of voor een ander klein element wat geen groot comment block nodig heeft.

### JS

Ik heb voor JavaScript gebruik gemaakt van de JSDocs methode van documenteren, hieronder staat daar een voorbeeld van:

```js
/**
 * Submit create project form with form data to API.
 *
 * @function submitForm
 * @param {e} event Submit event of the form.
 */
function submitForm(e) {
  e.preventDefault();

  // Get form data
  let data = getFormData();

  // Request Options
  const options = {
    method: "POST",
    body: data,
    headers: {
      "Content-Type": "application/json",
    },
  };

  // Send a request to the API   
  fetch(apiUrl, options).then((res) => {

    successMessage.classList.add("visible");

    return console.log(res.json);
  });
}
```

Ik heb in JavaScript ook nog gebruik gemaakt van de enkele regel comments, aangeduid met: `//`. Deze gebruik ik om kleine hintjes te geven in mijn code.