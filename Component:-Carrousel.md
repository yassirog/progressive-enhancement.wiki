Ik heb hier een carrousel gemaakt, wat "iets" is, waar je horizontaal doorheen kan scrollen om zo meerdere informatie te laten zien op 1 pagina.

## HTML
Ik heb hier meerdere div's gebruikt met een width van 100% met een overflow-x scroll.
Hierdoor kan je scrollen door de divs die naast elkaar zitten, omdat er weer een div in zit die display flex heeft en flex-direction row. Daarnaast heb ik een scroll-snap-type: x mandatory, omdat het mooier is als je scrollt dat het "snapt".