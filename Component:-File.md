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

## CSS
CSS was hier niet echt belangrijk enige wat ik hier eigenlijk belangrijk vond was de "display none" bij de input.

```CSS
  input[type="file"] {
        display: none;
      }
```

## JS
Het belangrijkste hier was de JS, dit maakte het functionerend. Wat de JS hier deed is de file de achtergrond maken van de label.

```JS
      let fileImage = document.querySelector("#file");
      let outputImage = document.querySelector("#output");

      fileImage.addEventListener("change", function () {
        let file = this.files[0];
        if (file) {
          var reader = new FileReader();
          reader.onload = function (event) {
            outputImage.style.backgroundImage =
              "url('" + event.target.result + "')";
          };
          reader.readAsDataURL(file);
        }
      });
```