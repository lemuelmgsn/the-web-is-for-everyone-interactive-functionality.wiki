
# Sprintreview 2 - 4-4-2024

## Het werk dat ik heb laten zien:

<img src="https://github.com/lemuelmgsn/the-web-is-for-everyone-interactive-functionality/assets/144004180/f71d6000-74be-4ab0-88dd-ad576a982be9" width="500" height="600">

<img src="https://github.com/lemuelmgsn/the-web-is-for-everyone-interactive-functionality/assets/144004180/085dc224-0eb8-4ff1-9e96-2d6519d5b466" width="500" height="600">

## Feedback

* Styling:

 Ik kreeg als feedback om wat meer op te letten op de (huis)styling van mijn pagina. Hierbij namen ze als voorbeeld om meer de huisstijl kleuren toe te passen.
***


* Ruimte/Text:

 De opdrachtgevers vonden de text/content op de kaartjes een beetje te krap en gaven als feedback om wat meer op de lay-out te letten en de content wat meer ruimte te geven. 

Ook kregen we feedback dat de prijs beter kan met puntjes en komma's.
***


* Mobile gebruikers:

 Voor het scrollen van beoordelingen van gebruikers is het wat minder handig voor mobiele gebruikers omdat zij dan binnen een scrollbare website weer binnen iets moeten scrollen en dat kan best irritant/moeilijk zijn.

# Testen & Bouwen

Toen ik het css attribuut popover had gebruikt in mijn code had ik het op andere browsers getest of het daar ook zou werken. Bij Firefox word het nog niet ondersteund dus heb ik hiervoor een alternatief gebouwd d.m.v links. 

## Met popover:
![image](https://github.com/lemuelmgsn/the-web-is-for-everyone-interactive-functionality/assets/144004180/76a0a7ca-d33a-4e7f-bb88-09b76a1a757f)
![image](https://github.com/lemuelmgsn/the-web-is-for-everyone-interactive-functionality/assets/144004180/f6a1923a-6e26-4f69-aca6-3b7eab0336a5)

## Met links:
![image](https://github.com/lemuelmgsn/the-web-is-for-everyone-interactive-functionality/assets/144004180/56f99c91-38d3-4e99-a00e-b354fd645b87)
![image](https://github.com/lemuelmgsn/the-web-is-for-everyone-interactive-functionality/assets/144004180/4dff3c49-3aee-4bfb-afaf-7403753bb373)
Als je dan op terug klikt word je terug gestuurd naar de /fav-lijst url

## Hoe het eruit ziet op FireFox:
![image](https://github.com/lemuelmgsn/the-web-is-for-everyone-interactive-functionality/assets/144004180/a09b3f77-863b-48f3-bb5c-338f8b29d8fd)


Als je dan op terug klikt word je terug gestuurd naar de /fav-lijst url

***

Om het popover effect te maken heb ik de partial <%- include('./fav-lijst') %> gebruikt en heb ik hiermee een aparte pagina gebouwd voor de popover vragenlijst.

Hieronder staat hoe ik het gedaan heb:

```
HTML

<%- include('./fav-lijst') %>

<section class="rating-section">
    <form method="POST"></form>

<a href="/fav-lijst">Terug</a>
<h2>Beoordeling:</h2>


<ul>
    <li>Keuken</li>
    <li>Tuin</li>
    <li>Ligging</li>

    <li>Badkamer</li>
    <li>Prijs</li>
    <li>Oppervlakte</li>
</ul>

<textarea></textarea>
<input type="submit">


</section>

<%- include('./partials/foot') %>
```

Om ervoor te zorgen dat de vragenlijst gecentreerd is en altijd in beeld blijft heb ik de volgende styling toegepast

```
CSS
.rating-section{
    position: fixed;
    z-index: 999;
    top: 20%;
    left: 35%;

    /* styling */
    margin: 1em;
    padding: 1em;
    background-color: #fff;
    border: 5px solid var(--primary-orange);
    border-radius: 5px;
    height: 300px;
    width: 400px;
}
```

Door links te gebruiken inplaats van het css attribuut popover links te gebruiken is het voor gebruikers die het css attribuut (nog)niet ondersteunen mogelijk om toch een popover te hebben met gebruik van links.




