Het faq component is een details element met als functie om informatie te tonen aan de gebruiker door feedforwards te tonen dat de koptekst open geklapt kan worden om meer informatie te tonen.

## HTML
Ik was eigenlijk gelijk begonnen met een div te maken en daarna een <details> te gebruiken, omdat dat als tip werd gebruikt. 
Voor alle "faq tab" heb ik een div met de class answer gemaakt.
```HTML
    <div class="faq">
      <details>
        <summary>1. Wat is frontend development?</summary>
        <div class="answer">
          Een frontend developer ontwerpt en bouwt websites in HTML, CSS en
          JavaScript. Deze frontend talen leer je bij ons, je hebt dus geen
          voorkennis nodig.
        </div>
      </details>
    </div>
```

## CSS
Ik heb kleine styling gebruikt, omdat ik vooral op de html wou focussen ik vond hier alleen de border en padding belangrijk.

```CSS
      .faq {
        border: 1px solid #ccc;
        margin-bottom: 20px;
        padding: 10px;
      }
```