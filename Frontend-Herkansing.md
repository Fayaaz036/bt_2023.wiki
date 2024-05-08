Na de laatste zit met Danny heb ik een lijstje gemaakt met aandachtspunten die ik moest verwerken namelijk: 
* Data API werkend krijgen
* Web API implementeren
* Wiki aanvullen met informatie daarover


## * Data API werkend krijgen
De API die ik in eerste instantie heb gebruikt: [Video Game News API](https://rapidapi.com/JpBongiovanni/api/video-game-news/details)
Helaas is die API de lucht uit gegaan, en heb ik en fallback gemaakt. Ik heb mijn eigen Data API in Github gezet, en ik ben daarmee verder gegaan.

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


## Web API implementeren 
### Notification API
Ik heb geprobeerd om een [Notification API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API) te gebruiken zodat er push notification verstuurd kunenn worden naar de gebruiker, maar dat is helaas niet gelukt. Om de stappen te volgen van de API zijn er 3 functies. 
1. Maak een Serviceworker aan 
2. Vraag om toestemming bij de gebruiker
3. Stuur de pushmelding

Ik heb geprobeerd deze API werkend te krijgen, de eerste 2 stappen lukken, en zie ik goed terug in de console, maar de laatste stap wilt maar niet lukken. 

``` js
// Registreer de service worker
if ('serviceWorker' in navigator) {
	window.addEventListener('load', () => {
		navigator.serviceWorker.register('js//service-worker.js')
			.then(registration => {
				console.log('Service worker registered:', registration);
			})
			.catch(error => {
				console.error('Service worker registration failed:', error);
			});
	});
}

// Vraag toestemming voor meldingen
Notification.requestPermission().then(permission => {
	if (permission === 'granted') {
		console.log('Toestemming voor meldingen ontvangen');
	}
});

// Stuur een pushmelding
function sendNotification() {
	if (Notification.permission === 'granted') {
		navigator.serviceWorker.ready.then(registration => {
			registration.showNotification('Hallo van Notifications API!');

		});
	}
}
```
### LazyLoad met IntersectionObserver
[Intersection Observer](https://blog.logrocket.com/lazy-loading-using-the-intersection-observer-api/) is een JavaScript API die het mogelijk maakt om het in- en uit het zicht komen van elementen binnen een viewport te observeren. Wanneer dit wordt gecombineerd met Lazy Loading van afbeeldingen, kunnen afbeeldingen pas worden geladen op het moment dat ze binnen het zichtbare gedeelte van de pagina komen. Dit verbetert de prestaties van de pagina doordat alleen de afbeeldingen die daadwerkelijk worden bekeken, worden geladen, waardoor de laadtijd van de pagina wordt verkort en de gebruikerservaring wordt verbeterd.

``` js
document.addEventListener('DOMContentLoaded', () => {
	if ('IntersectionObserver' in window) {
		let lazyBackgroundObserver = new IntersectionObserver((entries, observer) => {
			entries.forEach(entry => {
				if (entry.isIntersecting) {
					entry.target.classList.remove('fallback')
					lazyBackgroundObserver.unobserve(entry.target)
				}
			})
		})

		lazyBackgrounds.forEach(lazyBackground => {
			lazyBackgroundObserver.observe(lazyBackground)
		})
	}
})
```

Ik verwissel de foto's die moeten ingeladen worden met een Placeholder Image, en zorg er pas voor dat ze laden als ze het scherm inkomen. Dat zorgt ervoor dat als je 20/30 games moet inladen dat niet alles in een keer ingeladen moet worden. 



