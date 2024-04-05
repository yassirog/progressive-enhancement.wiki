Ik heb hier een file upload button gemaakt, hierin kun je een afbeelding in zetten en de div achtergrond verandert naar deze afbeelding.

## HTML
Ik heb hier een form gemaakt, omdat we een bestand uploaden en hier inzit een <input> met de type FILE, en hij accept alleen maar images.

```HTML
    <form method="post">
      <label for="file" id="output">Selecteer n foto</label>
      <input type="file" id="file" name="file" accept="image/*" />
      <button type="submit" class="fdnd-button">Uploaden</button>
    </form>
```