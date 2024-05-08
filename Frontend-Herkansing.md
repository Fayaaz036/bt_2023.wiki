Na de laatste zit met Danny heb ik een lijstje gemaakt met aandachtspunten die ik moest verwerken namelijk: 
* Data API werkend krijgen
* Web API implementeren
* Wiki aanvullen met informatie daarover


## * Data API werkend krijgen
Voor de herkansing heb ik de opdracht gekregen om mijn Data API die expired was werkend te krijgen, helaas is die API offline gehaald en kon ik die niet meer gebruiken. Daarom heb ik gekozen om zelf een Data API te maken. Hierin heb ik de data staan die ik wil laten inladen op mijn pagina. 
### Data op Github

```json 
{
    "ID": 1,
    "Title": "Echoes of Eternity",
    "Releasedate": "15 april 2023",
    "Genre": "RPG",
    "Description": "Echoes of Eternity dompelt spelers onder in een meeslepende wereld vol mysterie en avontuur. Met prachtige graphics en uitdagende gameplay biedt deze RPG een onvergetelijke ervaring. De diepgaande verhaallijn en boeiende personages zorgen ervoor dat je keer op keer terug wilt keren naar deze magische wereld.",
    "Rating": 5,
    "GameImage" : "https://www.blacklibrary.com/Images/Product/DefaultBL/xlarge/BLPROCESSED-Echoes-of-Eternity-Cover-ebook-2022.jpg"
  },
```

### Collect de data

Deze data haal ik binnen naar de server door middel van een Fetch request. Deze haalt de data op en zorgt ervoor dat de opgehaalde data door word gegeven aan de webpagina. 


```js
try {
	const reactie = await fetch(getVideoGamesNews);
	const data = await reactie.json();
	req.session.user = { userID: checkUser[0]['_id'] }
	const currentUser = await Users.find({ _id: req.session.user.userID })

	res.render('home', { articles: data });
	// Haal nieuws op via de API, en laat zien in console dat de data binnnekomt
	console.log(data);
		} catch (error) {
	// geef een error als het niet werkt. 
			console.error("Post data mislukt", error);
			res.status(500).send('Oops! Something went wrong.');
			}
```

### Verwerk de data
De data die ik heb binnengekregen kan ik nu verwerken op de pagina. Als voorbeeld heb ik de voorpagina gepakt met de games uit de Github Data API. 

``` html 
<div>
        <% articles.forEach(function(article) { %>
                <a class="albumCard" id="albumcard" href="/<%= article.ID %>" target="_blank">
                        <div class="albumImage lazy-background fallback" style="background-image: url('<%= article.GameImage %>')"></div>
                        <div>
                                <p><%= article.Title %></p>
                        </div>
                </a>
        <% }); %>
</div>
```
