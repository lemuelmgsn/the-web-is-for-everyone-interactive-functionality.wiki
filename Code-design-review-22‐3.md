Feedback:

Om de ratingsterretjes werkend te maken moet ik het volgende doen:

<% include('partials/star-rating.ejs', {personNumber: 1}) %>

id= "star3 <%= person.id %> "
name= "rate[<%= person.id %>]" name moet uniek zijn maar in dezelfde groep hetzelfde

lege array maken om favorieten/ster ratings op te slaan


feedback voor iedereen:

* svg icons in partials zetten.
* html valideren voor bugs en als je ergens mee vastloopt
* focus: .sterren {
outline: 3px solid red
}

Sprint review 2

Weer opletten op de styling, meer huisstijl toepassen

De text op de kaartjes zijn een beetje te krap dus meer opletten op de ruimte

ook rekening houden  met scroll ding van andere gebruikers rating omdat het op mobile moelijker is om te scrollen binnen het scrollen

