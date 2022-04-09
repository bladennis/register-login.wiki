De component die ik heb gemaakt voor de matchingsapp is het inloggen en registreren. Aan de server side wordt de data in de database verstuurd en gelezen. De client side moet ervoor zorgen dat de gegevens op een goede manier manier worden verstuurd. Hiervoor moet de gebruiker geholpen worden. 

## HTML (Handlebars)
Ik maak gebruik van Handlebars voor de verschillende pagina's. Ik heb een main layout aangemaakt waar de styling, fonts en script worden ingeladen zodat ik dat niet op elke pagina hoef te doen. 

Om de inlog en registreer pagina te maken maak ik gebruik een form tag met de de actie die zegt naar welke pagina de gebruiker gaat, een post methode om de data te versturen en een id om de form later te kunnen selecteren. Ik gebruik een legend voor de titel van de form. Boven de invoervelden staat een label voor wat er ingevuld moet worden. De gebruiker zet de data in een input tag. De input heeft een type, bijvoorbeeld password en dan laat hij de data zien in bolletjes. Er is een ID om later het element in JavaScript te selecter, een name die nodig is om de data goed in de database te zetten en als laatst een placeholder met een hint in het invoerveld wat je moet typen. Elk label met een input heeft ook een p tag waar feedback komt te staan als er iets fout gaat. En als laatste is er een input type submit om data te versturen / op te halen.

Een stukje code die de structuur van de html laat zien:
```
<form action="/pagina" method="post" id="form">
    <fieldset>      
        <legend>Titel</legend>

        <label for="e-mail">E-mail</label>
        <input type="email" id="email" name="email" placeholder="Enter email">
        <p id="error"></p>

        <input type="submit" value="Login" id="login">
    </fieldset>
</form>
```

## Styling (CSS / SASS)
Mijn matching app heeft niet veel styling omdat het 2 forms zijn met dezelfde styling. Ik heb sass geïnstalleerd en daarmee geëxperimenteerd maar ik heb het uiteindelijk weggehaald omdat ik voor mijn feature nog niet de meerwaarde ervan zie. Ik gebruik nu weinig styling die ik nu over elke pagina gebruik dus lijkt het mij niet nodig. Voor het team project zal ik dit zoizo wel gaan gebruiken, omdat ik dan dan echt de styling kan opdelen. 

Om de formulieren te styling heb ik vooral kleuren gebruikt. Ik heb variabelen gebruikt waarmee ik makkelijk alle kleuren kan veranderen voor als ik een ander kleur thema voor mijn site wil.

Variabelen setup:
```
:root {
  --color-main: orange;
  --color-form: white;
  --color-input-text: rgb(126, 126, 126);
  --color-input-focus: #333;
  --color-input-placeholder: lightgray;
  --color-input-border: #ccc;
  --color-button-text: white;
  --color-button-hover: rgb(150, 98, 1);
}
```

## Javascript (Progressive Enhancement / API)
Met als laatst Javascript zorg ik voor Progressive Enhancement. De de HTML heb ik de structuur van de form bepaald, met CSS is deze gestyled en door JavaScript gebruiksvriendelijk. Met JavaScript pak ik de invoervelden en de p tag voor de feedback. Hiermee ga ik feedback aan de gebruiker geven als de hij/zij op de knop submit klikt. Bij elk veld moet je data hebben ingevuld om het formulier te versturen. Als er iets fout gaat wordt er tekst in de p tag gezet die de gebruiker feedback geeft over het formulier ingevuld moet worden.

Feedback voorbeeld.
```
form.addEventListener('submit', (e) => {
  let messages = [];
  if (email.value === '' || email.value == null) {
    messages.push('Email is required');
  }

  if (messages.length > 0) {
    e.preventDefault();
    errorEmail.innerText = messages.join(', ');
  }
});
```

Ik vond het lastig wat voor api ik moest gaan gebruiken voor mijn feature. Uiteindelijk kwam ik op het idee op een api van het huidige weer te gaan gebruiken. Op de achtergrond heb ik een afbeelding met een gradient daarover, en het idee was om de gradient kleur te laten veranderen aan de hand van wat er in " weather > main" staat. Als er bijvoorbeeld sunny staat moet de achtergrond geler worden. Ik maak gebruik van de locatie Amsterdam, omdat te voorkomen dat mensen hun locatie hebben uitstaan.

de api:
https://openweathermap.org/api

<img width="1552" alt="Schermafbeelding 2022-03-18 om 17 49 46" src="https://user-images.githubusercontent.com/94405795/159186183-ac8d3b81-cfb0-4092-9227-2a37dc08044e.png">

[Bronnen](https://github.com/DennisHvA/Blok-tech/wiki/Recources)
