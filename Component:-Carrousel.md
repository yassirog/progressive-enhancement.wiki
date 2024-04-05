Ik heb hier een carrousel gemaakt, wat "iets" is, waar je horizontaal doorheen kan scrollen om zo meerdere informatie te laten zien op 1 pagina.

## HTML
Ik heb hier meerdere div's gebruikt met een width van 100% met een overflow-x scroll.
Hierdoor kan je scrollen door de divs die naast elkaar zitten, omdat er weer een div in zit die display flex heeft en flex-direction row. Daarnaast heb ik een scroll-snap-type: x mandatory, omdat het mooier is als je scrollt dat het "snapt".

```HTML
 <div class="slider">
      <div class="slides">
        <div class="slide" id="kaas">
          <h1>"Websites leren bouwen, én praktijkervaring opdoen?"</h1>
        </div>
```

## CSS
Ik zei het hierboven al, dat ik een overflow-x heb gemaakt met "scroll", waardoor je door de verschillende divs kon scrollen. Daarnaast display flex en flexdirection row.

```CSS
      .slider {
        width: 100%;
        overflow-x: scroll;
        overflow-y: hidden;
        white-space: nowrap;
        scroll-snap-type: x mandatory;
      }

      .slides {
        display: flex;
        flex-direction: row;
        scroll-snap-type: x mandatory;
      }
```
