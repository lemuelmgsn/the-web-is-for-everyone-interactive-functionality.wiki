# Caniuse test

### Text-decoration

https://caniuse.com/?search=text-decoration

![image](https://github.com/lemuelmgsn/the-web-is-for-everyone-interactive-functionality/assets/144004180/8ad39279-a1c2-4c4b-bb30-d216eb66e491)


***

## Bouwen

Ik heb hier alle sterretjes in een partial gezet zodat ik niet steeds opnieuw dezelfde code hoef te kopieren en te plakken.

```
html
<div class="ster">
    <div class="rate">
        <input type="radio" id="star5" name="rate" value="5"/>
        <label for="star5" title="text">5 stars</label>
        <input type="radio" id="star4" name="rate" value="4"/>
        <label for="star4" title="text">4 stars</label>
        <input type="radio" id="star3" name="rate" value="3"/>
        <label for="star3" title="text">3 stars</label>
        <input type="radio" id="star2" name="rate" value="2"/>
        <label for="star2" title="text">2 stars</label>
        <input type="radio" id="star1" name="rate" value="1"/>
        <label for="star1" title="text">1 star</label>
    </div>
</div>
```

Daarnaast heb ik met pop-over een formulier gemaakt om notities in te schrijven en om beoordelingen te geven. 

```
        <div popover id="mydiv">
          <div class="popover-div">
               <h2>Notities:</h2>
            <br>
            <p>Algemene score: </p> <%- include('./partials/ster-notitie') %>
            <hr>
            <ul>
                <li>Keuken </li><%- include('./partials/ster-notitie') %>
                <li>Tuin </li><%- include('./partials/ster-notitie') %>
                <li>Ligging </li><%- include('./partials/ster-notitie') %>
                <br>
                <li>Badkamer </li><%- include('./partials/ster-notitie') %>
                <li>Prijs </li><%- include('./partials/ster-notitie') %>
                <li>Oppervlakte </li><%- include('./partials/ster-notitie') %>
            </ul>
           
            <button popovertarget="mydiv" popovertargetaction="hide" class="close-button">Close</button>
          </div>  
        </div>
```