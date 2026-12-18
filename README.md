# Learning log — Anders Gemeubileerd (herkansing)

Mijn digital garden gaat over unieke meubels en decorstukken die je niet zomaar overal in huizen ziet. Dit is mijn herkansing van "Het web is voor iedereen". Ik schrijf per sessie direct na het werk op wat ik deed en waarom, en ik bouw mijn website opnieuw.

Repository: https://github.com/kopjethee/Lina-AndersGemeubileerd

**Inhoud**

1. [Log per sessie](#log-per-sessie)
2. [Checkout vragen](#checkout-vragen-eerste-weken)
3. [Ontwerpproces](#ontwerpproces)
4. [Bronnen en AI-gebruik](#bronnen-en-ai-gebruik)
5. [Feedback en wat ik ermee deed](#feedback-en-wat-ik-ermee-deed)

---
### do 17 dec - Toggle practicum Light Dark vasilis


<img width="1866" height="965" alt="image" src="https://github.com/user-attachments/assets/20d078fb-65ab-4898-8642-29bbc80c1fd6" />
<img width="1053" height="622" alt="image" src="https://github.com/user-attachments/assets/73ea6fa9-4a1d-4c4d-8ad3-5ca5883aa7b7" />


Ik moest echt heel lang zoeken naar hoe ik met pictures de ligjt en dark mode kon fixen, want ik had maar 1 picture element in mijn html maar ik heb er uiteindelijk 2 neergezet.


### Vr 11 dec - Zelfevaluatie, Retrospect & feedback

**Zelfevaluatie**
<img width="1600" height="1080" alt="WhatsApp Image 2026-12-11 at 09 42 05" src="https://github.com/user-attachments/assets/db3f18e9-3593-4485-9769-89c89ea20a25" />
**retrospect**
<img width="2048" height="1151" alt="image" src="https://github.com/user-attachments/assets/ff1246c4-c4e1-416f-a70c-bc2c59a7e545" />
<img width="2048" height="1376" alt="image" src="https://github.com/user-attachments/assets/79b9b3ce-b494-4c32-ad46-71c66c30a7bc" />
<img width="1600" height="1164" alt="WhatsApp Image 2026-12-18 at 03 42 15" src="https://github.com/user-attachments/assets/02f02cbd-5ff4-44f6-9703-81ea3e60d1ac" />


**Algemene feedback**

Er is nog werk aan de winkel (vooral de practica en de implementatie daarvan en het formulier) maar ik heb er vertrouwen in dat dat gaat lukken!
Kayleigh en Charley

**Feedback oriënteren & begrijpen:**

Je hebt nog geen formulier geïmplementeerd, dat moet je gaan doen. Je moet nog een aantal practica doen, een toggle implementeren voor de light/dark mode. 

Je hebt wel de screenreader test gedaan en aan de hand daarvan de beschrijving aangepast. Kleurentest gedaan voor contrast. En text-shadow aangepast voor slechtzienden.

Waarom heb je aria-labels toegepast? Dat raden wij af. 

**Jouw website is fluide / adaptief - feedback**

Zie de punten bij je ontwerpproces. Er is nog werk aan de winkel (vooral de practica en de implementatie daarvan en het formulier) maar ik heb er vertrouwen in dat dat gaat lukken.


### Do 10 dec — Feedback verwerken, toegankelijkheid testen en categoriepagina's

Vandaag heb ik de feedback van 4 en 7 dec verwerkt en mijn site getest op toegankelijkheid. Het begon met de homepage: de foto vult nu het hele scherm, zonder header en zonder scrollen, zodat het echt voelt alsof je in de woonkamer staat. Op de categoriepagina's wordt "Anders Gemeubileerd" een kleine knop bovenaan om terug te gaan naar de woonkamer. Die pagina's heb ik aangemaakt (belichting, stoelen, tafels, sofa's, decor en songtekst), nog zonder inhoud. De grid met meubels komt nog op de categorieen en daar ga ik de practica nog voor volgen.

**Feedback verwerkt**
- De titel staat groter en met een gouden randje voor diepte via meerdere text-shadow's. In dark mode is het randje bruin.
- De knoppen hebben nu een hoverstate en consistente hoofdletters.
- Gradients uit de practica: een `linear-gradient` en een `radial-gradient` op de bruine achtergrond, en een vignet (ook een `radial-gradient`) over de foto. Ik heb ze geschreven in `oklch`, zoals in de oefening, met meerdere gradients per element en `background-size`, `-position` en `-repeat`.
- Het vignet maakt de site bewust uncanny, in plaats van nieuwe afbeeldingen te laten genereren.
- Als je door de site tabt, zag je niet welke knop geselecteerd was door de gouden rand. De geselecteerde knop wordt nu groter en goud gevuld, met een donkere band en een lichte ring.

**Screenreader-test (Verteller in Chrome)**
Verteller las eerst per teken, tot ik de weergave op items zette en scan mode gebruikte. Daarna hoorde ik: een kop niveau 1 ("Anders Gemeubileerd"), de afbeelding met mijn beschrijving, een navigatie-landmark "Categorieën", een lijst met zes items en daarna de zes links met een duidelijke naam. Alles klopte. Dingen die nog niet goed zijn: de volgorde van de knoppen in de HTML is niet gelijk aan hun volgorde op de foto, dus als je tabt, springt de focus heen en weer.

**Toetsenbord-test**
De skip-link werkt, en je kan makkelijk tabben door de site, alle belangrijke elementen worden geselecteerd en onnodige elementen worden overgeslagen.

**WCAG-checklist**
<img width="1152" height="2048" alt="image" src="https://github.com/user-attachments/assets/69b12302-eca8-47b9-bb7b-076b1b007a2a" />
<img width="1152" height="2048" alt="image" src="https://github.com/user-attachments/assets/2d2fea87-b207-4b81-98a2-30b130b463c7" />
<img width="1152" height="2048" alt="image" src="https://github.com/user-attachments/assets/1e27720d-22fd-4fa2-a363-02715a04050c" />
<img width="1152" height="2048" alt="image" src="https://github.com/user-attachments/assets/664f4653-23a1-4c90-8583-a112b85045db" />
<img width="1152" height="2048" alt="image" src="https://github.com/user-attachments/assets/5f0b75ba-511b-4fb0-a574-693f37b51e36" />


**Toegankelijkheidsproblemen die ik heb opgelost**

| Probleem | Oplossing |
| --- | --- |
| Alt-tekst van de foto zei alleen "beginwoonkamer" | Beschrijving van wat er te zien is |
| Zes losse links, geen idee hoeveel er zijn | Links in een `ul` met `li`'s en een `aria-label` op de nav |
| Geen skip-link | Link bovenaan die pas zichtbaar wordt als je tabt |
| Focus niet te zien door de gouden rand | Knop wordt groter en goud gevuld, met ring |
| Tekst op de knoppen te laag contrast op de lichte delen van de foto | Dekking van de bruine knop verhoogd naar 0,8 |
| Inconsistente hoofdletters op de knoppen | Alle knoppen met een hoofdletter |

**Checkout-vragen**
1. WCAG staat voor Web Content Accessibility Guidelines. A11y is een afkorting van "accessibility": de a, 11 letters, de y.
2.  Ik vond screenreader lastiger, want ik moest de elementen zo groeperen dat je niet alleen losse letters hoorde, en soms hoorde ik dingen die ik niet eens zag op de site. Dus het was wel even zoeken in het begin
3.  Ik vind het het lastigst om rekening te houden met mensen die kleurenblind zijn, omdat mijn website om kunst gaat, en ik het lastig vind om dingen over te brengen in de taal van kunst, als het niet overeenkomt door de ogen van iemand die de beschrijving van elementen alleen kan lezen en horen, maar misschien niet helemaal kan begrijpen.


### Ma 7 dec
**Bi weekly geek 2**
<img width="1600" height="1052" alt="image" src="https://github.com/user-attachments/assets/4419f753-16b5-416c-a952-3eae3534ec77" />
<img width="1600" height="1040" alt="image" src="https://github.com/user-attachments/assets/edb113da-675f-496d-9bb8-55b2387ac8b3" />
**Feedback**
Vasilis heeft me verteld dat ik de buttons anders moet vormgeven, want als je door de website tabt krijg je niet duidelijk te zien welke button geselecteerd is door de bestaande rand om alle knoppen heen.

Vandaag ben ik bezig geweest met mijn titel groter en pakkender maken. Ik heb hem in eerste instantie groter gemaakt, maar in donker modus vind ik hem toch iets te veel wegvallen aan de rechterkant. Dus ik heb het duidelijker gemaakt met schaduw en een randje.

**before**
<img width="1297" height="467" alt="image" src="https://github.com/user-attachments/assets/418bf153-e9b5-4676-8798-826ea7f48413" />

**After**
<img width="1207" height="467" alt="image" src="https://github.com/user-attachments/assets/17d8e10d-6989-4541-a894-44291a4cf50d" />

### Vr 4 dec 
**Feedback**

Ik heb met Justus, Charlie en Nicky gepraat en de volgende feedback van hen ontvangen:
- De titel moet meer naar voren komen. Hij was eerst groter, maar niet duidelijk genoeg. Een rand of diepte kan dat misschien oplossen.
- Ik moet de practica over CSS gradients toepassen op de bruine achtergrond van mijn site.
- De knoppen op de webversie moeten een hoverstate krijgen.
- Ik moet consistenter zijn met hoofdletters, vooral bij de knoppen.
- 
Ik begin met de titel, de hoofdletters en de hover, want die kan ik meteen aanpassen. Daarna doe ik de practica en pas ik een gradient toe op de achtergrond. Over de uncanny afbeeldingen heb ik ervoor gekozen om de afbeeldingen te laten  zoals ze zijn en maak liever de hele site uncanny.
- **Wr3 Validator**:
ik heb mijn code eerder ook laten checken door ai met het schrijven, wanneer iets niet werkte en ik het probleem niet kon vinden. Dus problemen heb ik snel opgelost en heb ik geen fouten meer (los van de imgsrc eerder in de log en de button tekstkleur)
<img width="546" height="1021" alt="image" src="https://github.com/user-attachments/assets/507ef3a4-522f-4776-8f7a-f872da7307a3" />


Vandaag heb ik mijn homepage responsive gemaakt. De woonkamer van gisteren was te breed, dus op een telefoon wordt hij te klein om iets op te klikken plus het ziet er niet uit. Daarom heb ik ook een staande versie van de kamer gemaakt die ik op de telefoon laat zien. Met `<picture>` kiest de browser gelukkig zelf de goede foto. Voor light en dark mode heb ik ook donkere versies van beide foto's (`prefers-color-scheme: dark`), dus het zijn er in totaal vier. De foto's heb ik in Squoosh verkleind zodat de pagina niet te zwaar wordt en te lang duurt met laden.

Daarna de knoppen. Elke meubel is een gewone link in een `<nav>`. Omdat de twee foto's een andere indeling hebben, heb ik twee sets percentages: 1 voor de telefoon en 1 binnen @media. De knoppen zijn halfdoorzichtig bruin met een gouden randje, zodat je de foto er nog doorheen ziet.

De titel staat nu midden op het plafond, in twee regels waarvan de tweede schuin naar rechts staat, zoals in mijn schets. Het eerste formaat was te groot en liep over de kast waardoor het onduidelijk werd, dus ik heb de lettergrootte met `clamp()` kleiner gemaakt. Ik heb ook het contrast van de titel op het plafond gemeten voor alle vier de foto's, want het plafond is in light en dark mode een andere kleur. De titel is donkerbruin op de lichte foto's en beige op de donkere. ik heb https://web.dev/learn/html gebruikt (wepdev)



Wat ik tegenkwam: mijn donkere foto's laadden eerst niet. Er stond `imgsrcset` in plaats van `srcset`, en een bestandsnaam zonder het cijfer 1 dat in de echte bestandsnaam zat. Ik ontdekte het door w3c validator te gebruiken. Ookbleek dat mijn knoptekst in light mode onleesbaar was, omdat ik de tekstkleur had laten wisselen terwijl de knop aaltijd bruin is. Daarom heb ik een aparte kleur voor de knoptekst gemaakt.
<img width="1192" height="810" alt="image" src="https://github.com/user-attachments/assets/63176b5f-afe5-4d7f-8358-f286fa412799" />

- **Kleur (en waarom):** Warm bruin en beige, gebaseerd op de woonkamer en mijn moodboard.
 Het contrast tussen tekst en achtergrond is 9,05 dus ruim boven de 4,5 die volgess WCAG moet. Alle kleuren staan als custom properties nu in root.
- **Typografie (en waarom):** Voor de titel gebruik ik Ms Madi omdat het een sierlijk handschrift is dat past bij art nouveau en bij mijn schets.
  
- **Vorm/beeld:** Een woonkamer als homepage, met organische vormen uit art nouveau die ook terugkomen in de ronde knoppen. De afbeeldingen zijn gegenereerd met Gemini, met meubels van Pinterest erin geplaatst (zie Bronnen).
- **Meerdere richtingen:** Op 20 november maakte ik schetsen; een woonkamer met knoppen op de meubels, en een versie voor de telefoon. Mijn keuze: de woonkamer-homepage met ronde knoppen op de meubels, omdat je dan echt het gevoel hebt dat je thuiskomt en het meest laat zien wat mijn onderwerp is. Ik ben tussentijds van art deco naar art nouveau gegaan, omdat die stijl meer bij mijn smaak past.
- **Ontwerpprincipes:** Visuele hiërarchie: de titel staat bovenaan en is het grootste, daarna de foto, daarna de knoppen. Gestalt: de knoppen hebben dezelfde vorm, kleur en rand, dus je ziet ze als 1 groep.
Fluïde layout: foto en titel schalen mee met de schermbreedte (`clamp()`, procenten).
Lesstof "Responsive afbeeldingen" en "Naar een responsive design", _Het web is voor iedereen_, HvA (DLO)
- Michael Burrows, "Add CSS animated hotspot links to a responsive image", https://dev.to/michaelburrows/add-css-animated-hotspot-links-to-a-responsive-image-275i
- Jim Frenette, "CSS responsive hotspots", https://dev.to/jimfrenette/css-responsive-hotspots-1j25
- MDN, "Layout and the containing block", https://developer.mozilla.org/docs/Web/CSS/Containing_block
  

### Do 3 dec — Woonkamer voor mijn homepage

Vandaag heb ik de woonkamer voor mijn homepage gemaakt. Ik wilde dat je bij binnenkomst het gevoel krijgt dat je thuiskomt in een unieke woonkamer, en dat elk meubelstuk later een knop wordt naar een pagina met die categorie meubels. Daarom heb ik met Gemini eerst een lege woonkamer laten genereren in de sfeer van mijn moodboard, in een breed formaat voor een landingspagina. Daarna heb ik op Pinterest losse afbeeldingen van meubels uit verschillende categorieën opgezocht (onder andere een bank, stoel, tapijt, tafel, kast en grammofoon) en Gemini gevraagd om die in dezelfde kamer te zetten, zonder iets extra toe te voegen. Het maakte niet uit of de kamer daardoor wat leeg oogt, want de meubels moeten los herkenbaar blijven om er knoppen op te kunnen zetten. 
<img width="2048" height="1384" alt="image" src="https://github.com/user-attachments/assets/cfa2ef72-8d38-4601-89ff-a0d2eafd98e5" />
Prompt 1: "kan je zo'n woonkamer maken, maar dan leeg zonder meubels nog. in de vibe van het moodboard. maar dus helemaal leeg. en maak het in het formaat dat het de hele breedte pakt van een gemiddelde landingspage website"

Prompt 2: "kan je met deze items een complete woonkamer maken zonder extra meubels of dingen toe te voegen? ik moet er namelijk straks buttons op coderen zodat men per item kan klikken en dan naar een pagina wordt gestuurd met die categorie spullen. het maakt niet uit of het leeg lijkt." Daarna: "in de woonkamer die je eerder gegenereerd hebt"
<img width="1584" height="672" alt="7a61c4ae-92dd-42b7-83bb-83c003f337bc" src="https://github.com/user-attachments/assets/f222d216-610f-4f11-bb41-02bf8404968c" />
<img width="1584" height="672" alt="c52b41fa-d3dd-4a6a-8ef9-2658e59df7d8" src="https://github.com/user-attachments/assets/572045bb-d3bf-4e65-a842-7a21b9751883" />

De gegenereerde woonkamer (Gemini) is de afbeelding van mijn homepage, met de meubels die ik zelf heb uitgekozen erin geplaatst, zodat ik er knoppen op kan coderen.
### Ma 23 nov
**Bi-weekly geek 1**
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/82a4adf1-1b6a-4b0f-bc3e-b15a89da4ec8" />
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/1b17c1c1-b3dc-42d6-b136-ff1c9ff30c37" />


### Vr 20 nov 

**Wat deed ik:** Een nieuwe GitHub-repo gemaakt met het sjabloon van school als basis, zodat mijn herkansing een schone geschiedenis heeft.
**Waarom:** Ik wil een schone start met een duidelijke tijdlijn, zodat mijn proces in de herkansing zichtbaar is.
Ik heb feedback op mijn schetsen gekregen en op hoe ik mijn idee verder moet uitwerken met tips over Light/Dark mode
<img width="2048" height="1152" alt="Telefoon schatsen" src="https://github.com/user-attachments/assets/17fa8e8d-a22d-4431-b1e3-766d96b959f3" />
<img width="1651" height="1152" alt="Eerste schets" src="https://github.com/user-attachments/assets/d7e56690-7a5c-4773-9c46-bd987f367fcb" />

---

### Ma 16 nov 

**De opdracht (sprint 1):** Maak een digital garden waarin mensen kunnen ervaren hoe ik mijn onderwerp beleef, voel, zie en hoor. Eerst een visueel en inhoudelijk onderzoek, daarna schetsen vertalen naar HTML en CSS, en tot slot kritisch bekijken en verbeteren. Deze week: bestaande digital gardens analyseren, een eigen verkenning schrijven en 50 afbeeldingen verzamelen.

**Opdracht 1 — Rangschikken (webby-analyse)**
<img width="1600" height="1148" alt="image" src="https://github.com/user-attachments/assets/c5066bc9-bead-41e8-a0e7-d14a61bf5d7f" />

- **Wat deed ik:** Ik analyseerde twee websites met het werkvel: plett.dev en paavandesign.com.
- **plett.dev:** Minimalistisch en zwart-wit met grijs. Goed bruikbaar op klein en groot scherm, met een directe knop voor dark/light, hover states en een duidelijke hiërarchie van koppen. Wel gaf de site geen kleur of gradients en is hij niet met alleen het toetsenbord te bedienen.
- **paavandesign.com:** Professioneel en sustainable, met donkerblauwe koppen op een crèmekleurige achtergrond. Hover-animaties (kopjes klappen uit, afbeeldingen springen omhoog of lichten op) en een interessante layout die toch duidelijk blijft.
- **Waarom (wat vond ik webby):** Hover states, animaties en een layout die reageert op schermgrootte vind ik webby. Plett.dev is meer typisch webby door de simpele opmaak en typografie, paavandesign door de animaties.
- **Wat neem ik mee:** Animaties zoals bij paavandesign wil ik in mijn eigen garden, maar met meer kleur en plaatjes dan plett.dev.

**Opdracht 2 — Eigen verkenning**

- **Wat wil ik zelf maken / wat vond ik interessant:** Ik vind het scrollen op een app als Pinterest bijvoorbeeld leuk, maar je wordt wel altijd overspoeld door advertenties of andere ongevraagde dingen als je naar iets specifieks zoekt. Daarom wil ik mijn tuintje een plek maken waar je alleen maar 1 soort categorie ziet, waar ik zelf veel interesse voor heb, en dat zijn unieke meubels. Dus ik maak mijn tuintje met meubilair waar ik uren naar kan kijken. Eigenlijk vind ik heel veel verschillende dingen interessant als het gaat om bijvoorbeeld kunst, maar om mezelf niet te overspoelen met teveel werk en ideeen heb ik ervoor gekozen 1 niche te gebruiken zodat het werken overzichtelijk blijft.
- **Welke webby dingen wil ik gebruiken:** De dingen die ik zie als webby, wil ik juist eigenlijk niet gebruiken. Omdat het nu gaat om een fysiek product wil ik de bezoeker van de site het gevoel geven dat ie echt in de woonkamer zit en vanuit de woonkamer kan navigeren naar externe pagina's. Dan vind ik het niet gepast om met pixelart / typografie te werken.
- **Gebruik ik content van een ander? Hoe maak ik het mijn eigen verhaal:** Ik zal waarschijnlijk foto's van meubilair gebruiken dat door anderen is gemaakt. Ik maak dat mijn eigen verhaal door het te specificeren naar dezelfde categorie meubels, maar dan van verschillende ontwerpers, op 1 plek, met MIJN smaak. Dus dan zie je eigenlijk wat ik mooi vind in een overzicht, wat het dan mijn verhaal maakt.
- **Hoe is mijn onderwerp te ervaren (beleven, voelen, zien, horen):** Ik heb er voor gekozen een woonkamer te maken als landingspage, dus je ervaart het als thuiskomen in een unieke woonkamer. Ik hoop dan ook een warm gevoel te kunnen overbrengen.

**Opdracht 3 — Inspiratie verzamelen**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c19c7ebd-4fea-4532-9274-f2d11fe294fb" />
<img width="1697" height="772" alt="Schermafbeelding 2026-12-02 183700" src="https://github.com/user-attachments/assets/4ad60eb7-90c8-4993-ba81-adac3c8e4db3" />


- **Wat deed ik:** Ik heb afbeeldingen en links verzameld voor mijn visuele onderzoek naar unieke meubels (zie de collage hierboven).
- **Onderzoeksvragen die ik beantwoordde:** heden en verleden, associaties, symboliek/iconen, subcultuur, subonderwerpen. _(invullen wat ik vond)_
- **Wat leerde ik / patronen die ik zag:** _(invullen)_

**Wat ik geleerd heb (eigen woorden):** Ik heb geleerd hoe ik mijn onderwerp nu kan uitleggen en uitwerken tot een website.

**Bronnen:**
Bron: Pinterest - unique furtniture
https://youtu.be/-A6C6AlTE1I?si=s7BIyaH9plgpoSEM

## Checkout vragen (eerste weken)

**Wat is een digital garden?**
Een digital garden is een persoonlijk plekje op het internet, waar er geen regels zijn, want de eigenaar van de garden doet wat hij of zij wil. Echt een stuk menselijker, in plaats van de standaard formats die de gemiddelde internetgebruiker gewend is en waarbij ze alles al automatisch aanklikken omdat ze weten wat ze kunnen verwachten. Een digital garden is iets unieks, wat ontdekt wordt en niet vanzelfsprekend is.

**Leg uit wat een website "webby" maakt en welke websites jou het meeste inspireren.**
Ik vind het gebruik van grote pixels echt webby. Dus geen gladde vormen, maar echt typische digitale elementen.

**Vertel waar jij mee aan de slag wilt gaan bij het maken van jouw eigen digital garden.**
Ik wil aan de slag gaan met aparte elementen, iets wat je niet verwacht en net genoeg entertaint om je weer niet te irriteren. Een soort balans tussen die twee. Het lijkt me ook leuk om veel humor in mijn digital garden te verwerken, omdat ik persoonlijk veel van grappen houd. Als het lukt wil ik bewegende elementen erin stoppen.
mijn niche is unieke meubels en decorstukken geworden, omdat ik gek ben op unieke stukken.

---
## Wo 11 november

**Oefening formulier maken voor ipad opdracht Nicky**

<img width="732" height="822" alt="image" src="https://github.com/user-attachments/assets/f7efb014-f40e-40c8-8e8c-ec9e661193dc" />

## Ontwerpproces

- **Sfeerwoord:** warm
- **Concept:** Een woonkamer als landingspagina, zodat je ervaart dat je thuiskomt in een unieke woonkamer en vanuit daar naar andere pagina's navigeert.
- **Kleur (en waarom):** Warme kleuren die je een warm gevoel geven en ook passen bij het thema.
- **Typografie (en waarom):** Ms madi voor de sierleytters en comic relief voor de rest
- **Vorm/beeld:** zie schetsen
- **Meerdere richtingen:** Op 20 november maakte ik schetsen
- **Ontwerpprincipes:** nog niet

---

## Bronnen en AI-gebruik

**Afbeeldingen:** Pinterest (zoekterm "unique furniture"). Gegenereerde afbeeldingen door Gemini.

**Lettertypes:** [Ms Madi](https://fonts.google.com/specimen/Ms+Madi) (titel) en [Comic Relief](https://fonts.google.com/specimen/Comic+Relief) (tekst), via Google Fonts. Times New Roman voor de kopjes en knoppen.

**Tools:** W3C-validator, Squoosh, Wepdev, Chrome DevTools, Pinterest, Web3Forms, Narrator (Windows-screenreader)

**AI:** Claude heeft me geholpen met uitleg waar ik vastliep, De code heb ik allemaal zelf in mijn bestanden gezet. En er zijn enkele afbeeldingen in de site gegenereerd met AI

**Lesstof:** Lesstof _Het web is voor iedereen_, HvA (DLO).
- Lesstof "Responsive afbeeldingen" en "Naar een responsive design", _Het web is voor iedereen_, HvA (DLO)
- Lesstof "Toggles" en "Formulieren", HvA (DLO)
- Michael Burrows, "Add CSS animated hotspot links to a responsive image", https://dev.to/michaelburrows/add-css-animated-hotspot-links-to-a-responsive-image-275i
- Jim Frenette, "CSS responsive hotspots", https://dev.to/jimfrenette/css-responsive-hotspots-1j25
- MDN, "Layout and the containing block", https://developer.mozilla.org/docs/Web/CSS/Containing_block

**Overige bronnen per onderwerp:**
- Responsive foto's: DLO - [MDN, picture](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture), [Squoosh](https://squoosh.app/)
- Licht en donker: DLO - [MDN, color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/color-scheme), [MDN, light-dark()](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark), [MDN, :has()](https://developer.mozilla.org/en-US/docs/Web/CSS/:has)
- Lettergrootte: [MDN, clamp()](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp), [Utopia](https://utopia.fyi/type/calculator/)
- Gradients en schaduw: DLO - [MDN, linear-gradient()](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/linear-gradient), [MDN, radial-gradient()](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/radial-gradient), [MDN, text-shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/text-shadow)
- Focus en toetsenbord: [MDN, :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible), [WebAIM, Skip Navigation Links](https://webaim.org/techniques/skipnav/)
- Toegankelijkheid: [Microsoft, Narrator-handleiding](https://support.microsoft.com/en-us/windows/complete-guide-to-narrator-e4397a0d-ef4f-b386-d8ae-c172f109bdb1), [The A11y Project, checklist](https://www.a11yproject.com/checklist/), [W3C, Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- Formulier: DLO - [Web3Forms](https://web3forms.com/), [Web3Forms docs](https://docs.web3forms.com/getting-started/installation), [MDN, Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API)
- Domein: [GitHub Docs, custom domain voor GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)



---

