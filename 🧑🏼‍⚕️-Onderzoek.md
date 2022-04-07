# 👨🏼‍💻 Onderzoek web technieken

## ✍🏼 Introductie:
In onderstaand onderzoek is onderzocht en gedocumenteerd hoe de verschillende gebruikte technieken worden ondersteund in verschillende internet browsers. Dit is een belangrijke stap in het proces van progressive enhancement toepassen op een website en/of web app. Het is dan ook interessant om als voorbode te noemen dat er bijna altijd wel een kleine paar procent is op de wereld die een browser gebruikt die een aantal van de door mij gebruikte technieken niet ondersteund.

## 📚 Gebruikte HTML technieken

1. Heading 1 (h1):
   - C.I.U Score: `50.43%`.
   - Uitleg: Deze score lijkt laag, maar er is voor het H1 element geen fallback. Het h1 element zal alsnog blijven werken op de pagina, 
     alleen zal de semantische waarde hoogstwaarschijnlijk omlaag gaan.

2. Formulier (form):
   - C.I.U Score: `95.81%`.
   - Uitleg: Word op bijna alle huidige (moderne) browsers ondersteund. Interessant om te noemen is wel dat IE (Internet Explorer) helemaal geen gebruik 
     kan maken van het form element.

3. Input: 
   - C.I.U Score: `96.36%`.
   - Uitleg: Word op zo goed als alle browsers ondersteund, alleen niet op oudere versies van IE (Internet Explorer), Opera en Firefox.

## 💅🏼 Gebruikte CSS technieken

1. Flexbox: 
   - C.I.U Score: `96.5%`.
   - Uitleg: Word op meeste browsers ondersteund, maar hierbij is het soms wel nodig om in CSS een prefix te gebruiken. Zo moet je voor IE bijvoorbeeld 
     gebruik maken van de -ms- prefix, bij firefox gebruik maken van -moz- en bij safari en oudere versies van chrome gebruik maken van -webkit-.

2. Grid:
   - C.I.U Score: `93.53%`.
   - Uitleg: Grid maakt net als flex-box gebruik van prefixes om beter ondersteund te worden op oudere browsers. Het is alleen wel merkbaar dat flex-box 
     al langer bestaat, omdat grid op *echt* oudere browsers helemaal niet word ondersteund, terwijl flex hierbij nog gebruik kan maken van prefixes.

## 🖖 Gebruikte JavaScript technieken

1. Fetch: 
   - C.I.U Score: `93.65%`.
   - Uitleg: Word op sommige oudere browsers ondersteund d.m.v het gebruik van een prefix, maar fetch is op sommige browsers, zoals IE en Opera Mini 
     helemaal niet te gebruiken, ongeacht de versie.

2. querySelector:
   - C.I.U Score: `96.58%`.
   - Uitleg: Word over het overgrote gedeelte van de browsers ondersteund, alleen oudere versies van firefox en IE werken helemaal niet, of hebben een 
     prefix nodig.

3. addEventListener: 
   - C.I.U Score: `96.56%`.
   - Uitleg: Word op bijna alle browsers ondersteund zonder prefix. Alleen een oudere versie van IE ondersteund de addEventListener functie niet.

