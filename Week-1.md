## Analyseren:

De focus van deze sprint ligt op Progressive Enhancement, toegankelijkheid en testresultaten gebruiken voor het verbeteren van een ontwerp. Hierbij moeten we voor de opdrachtgever een interactieve toepassing ontwerpen en maken die voor iedereen toegankelijk is.


***

## Ontwerpen

Ik ben als eerst begonnen met het schetsen van een wireflow en UML diagram zodat het voor mezelf duidelijker voordat ik begin met bouwen. 

<img src="https://github.com/lemuelmgsn/the-web-is-for-everyone-interactive-functionality/assets/144004180/0f9a9fd4-e486-4db4-abc1-dcae65b861e9" width="800" height="500">

<img src="https://github.com/lemuelmgsn/the-web-is-for-everyone-interactive-functionality/assets/144004180/3f459436-84d7-4257-9c7b-3c21e4701ce2" width="800" height="500">

Daarnaast heb ik ook een soort herontwerp gemaakt a.d.h.v de onderstaande user story('s).

* As a User, I want to be able to create custom ratting points so that so I have a better control over qualities of the object that I value.

* As a User, I want be able to create custom lists of houses that can then be shared with another user so that we can together and on asynchronous way veto or approve houses that we like.

### Figma/hi-fi & uitleg idee

Hierna heb ik ook een Figma hi-fi schets gemaakt van de wireflow en interacties die je kan doen. Hierbij had ik als idee om op je overzichtspagina van een huis de beoordelingen te zien van mensen waarmee je de lijst deelt. Als je dan op diegene zijn beoordeling klikt kom je op de pagina die je ernaast ziet met de ingevulde gegevens van dat persoon. Onderin zie je een knopje waar je dan zelf een beoordeling kan geven en word je naar dezelfde pagina gestuurt waar je het dan zelf kan invullen.

![image](https://github.com/lemuelmgsn/the-web-is-for-everyone-interactive-functionality/assets/144004180/b9f2800d-baba-41ed-9df0-5a2115ec87b4)

***
## Bouwen

Ik ben als eerst begonnen met alle code kopiëren van de [repository](https://github.com/lemuelmgsn/server-side-rendering-server-side-website) van de vorige sprint naar deze repository.

`
<%- include('./partials/head') %>


<main>


    <h1 class="fav-h1">Bewaarde huizen</h1>
    <form>
        <p>Filter op:</p>
        <select>
            <option>Prijs</option>
            <option>Bewaardatum</option>
            <option>Datum</option>
            <option>Plaats</option>
        </select>
    </form>
    <!-- <a href="http://localhost:8000/">Terug naar home</a> -->


<section class="house-template">    
    <% data.forEach(house => { %>
        <article class="grid-container">


            <div class="image">
                <p><img class="house-image" src="https://fdnd-agency.directus.app/assets/<%= house.poster_image %>" alt="image house"></p> 
            </div>


            <div class="content">
                <h2 class="h2-link"><a href="/detail/<%= house.id %>" class="house-link"><%= house.street %> <%= house.house_nr %> <%= house.nr_addition %></a></h2>
                <p><%= house.postal_code %>, <%= house.city %></p> 
                <p class="price"> €<%= house.price %></p> 
                <p><%= house.agent %></p> 
                <ul class="content-ul">
                    <li>Aantal kamers: <%= house.rooms %></li>
                    <li><%= house.m2 %> m2</li>
                    <li><%= house.m2_garden %> tuin m2</li>
                </ul>
                <br>
            </div>


            <div class="ster">
                <div class="rate">
                    <p>Mijn beoordeling</p>
                    <input type="radio" id="star5" name="rate" value="5" />
                    <label for="star5" title="text">5 stars</label>
                    <input type="radio" id="star4" name="rate" value="4" />
                    <label for="star4" title="text">4 stars</label>
                    <input type="radio" id="star3" name="rate" value="3" />
                    <label for="star3" title="text">3 stars</label>
                    <input type="radio" id="star2" name="rate" value="2" />
                    <label for="star2" title="text">2 stars</label>
                    <input type="radio" id="star1" name="rate" value="1" />
                    <label for="star1" title="text">1 star</label>
                </div>
            </div>


            <div class="verwijderen">
                <button>Verwijderen  &#x2715;</button>
            </div>


            <div class="beoordelingen">
                <p>Beoordelingen van: </p>
                <br>
                <p>Persoon 1  <div class="rate">
                    <input type="radio" id="star5" name="rate" value="5" />
                    <label for="star5" title="text">5 stars</label>
                    <input type="radio" id="star4" name="rate" value="4" />
                    <label for="star4" title="text">4 stars</label>
                    <input type="radio" id="star3" name="rate" value="3" />
                    <label for="star3" title="text">3 stars</label>
                    <input type="radio" id="star2" name="rate" value="2" />
                    <label for="star2" title="text">2 stars</label>
                    <input type="radio" id="star1" name="rate" value="1" />
                    <label for="star1" title="text">1 star</label>
                </div> </p>
                
                <p>Persoon 2  <div class="rate">
                    <input type="radio" id="star5" name="rate" value="5" />
                    <label for="star5" title="text">5 stars</label>
                    <input type="radio" id="star4" name="rate" value="4" />
                    <label for="star4" title="text">4 stars</label>
                    <input type="radio" id="star3" name="rate" value="3" />
                    <label for="star3" title="text">3 stars</label>
                    <input type="radio" id="star2" name="rate" value="2" />
                    <label for="star2" title="text">2 stars</label>
                    <input type="radio" id="star1" name="rate" value="1" />
                    <label for="star1" title="text">1 star</label>
                </div> </p>


                <p>Persoon 3  <div class="rate">
                    <input type="radio" id="star5" name="rate" value="5" />
                    <label for="star5" title="text">5 stars</label>
                    <input type="radio" id="star4" name="rate" value="4" />
                    <label for="star4" title="text">4 stars</label>
                    <input type="radio" id="star3" name="rate" value="3" />
                    <label for="star3" title="text">3 stars</label>
                    <input type="radio" id="star2" name="rate" value="2" />
                    <label for="star2" title="text">2 stars</label>
                    <input type="radio" id="star1" name="rate" value="1" />
                    <label for="star1" title="text">1 star</label>
                </div> </p>


                <p>Persoon 4  <div class="rate">
                    <input type="radio" id="star5" name="rate" value="5" />
                    <label for="star5" title="text">5 stars</label>
                    <input type="radio" id="star4" name="rate" value="4" />
                    <label for="star4" title="text">4 stars</label>
                    <input type="radio" id="star3" name="rate" value="3" />
                    <label for="star3" title="text">3 stars</label>
                    <input type="radio" id="star2" name="rate" value="2" />
                    <label for="star2" title="text">2 stars</label>
                    <input type="radio" id="star1" name="rate" value="1" />
                    <label for="star1" title="text">1 star</label>
                </div> </p>
            </div>


        </article>
   <% }); %>
`


***

## Integreren

De website staat ook gelijk live via deze link: https://fragile-lamb-panama-hat.cyclic.app
