# Registreren en Hashen

## Intro
Ik heb mij bezig gehouden met het aanmaken van een registratiesysteem. Hierbij
 heb ik de wachtwoorden gehashed en opgeslagen in de database. 

## Welke stappen heb ik ondernomen:
###Stap 1- Maak verbinding met de database:

``` js
const userName = process.env.USERNAME
const passWord = process.env.PASSWORD
const port = process.env.PORT

// Mongodb url
const url = `mongodb+srv://${userName}:${passWord}@Database.ymup0ov.mongodb.net/?retryWrites=true&w=majority`

// Making connection with Mongodb
mongoose.set('strictQuery', false)
mongoose
	.connect(url, { useNewUrlParser: true, useUnifiedTopology: true })
	.then(() => {
		console.log('connected to MongoDB')
	})
	.catch(e => {
		console.log('error', e)
	})
```

###Stap 2- Maak een Userschema aan voor Mongoose:
Hier geef zet je de datatypes vast die opgeslagen worden in de database.
``` js
const userSchema = new mongoose.Schema({
	Email: String,
	Like: Array,
	Password: String,
	Profilepic: {
		data: String,
		contentType: String,
	},
	Username: String,
})

const Users = mongoose.model('Users', userSchema, 'Users')
module.exports = { Users }
```
###Stap 3- Begin met de Email-duplicate check:
De variabelen worden vastgesteld 
``` js
const checkUser = await Users.find({ Email: req.body.email })
const uname = checkUser['Username']
```
De eerste fase checkt of het emailadres al is geregistreerd of niet. Zo ja, geef een error
``` js
Users.findOne({ Email: req.body.email }, async function (err, result) {
	if (err) throw err
	if (result) {
		// doe hier iets om te melden dat het e-mailadres al in gebruik is
		console.log('email komt al voor')
		res.render('register', {
			errorMessage: 'Email al in gebruik',
			errorClass: 'errorLogin',
		})
	}
```

###Stap 4- Stuur de ingevulde info naar de database en Hash het wachtwoord:
``` js
else {
// als de email niet in gebruik is, voor onderstaande commando uit
const hashedPwd = await bcrypt.hash(req.body.password, saltRounds)
	Users.insertMany([
	{
		Username: req.body.username,
		Password: hashedPwd,
		Email: req.body.email,
		Profilepic: { data: req.file.filename, contentType: 'image/png' },
	},
	]).then(() => console.log('user saved'))
	res.redirect('register-succes')
	}
```
###Stap 5- Krijg je feedback over je taak.
Dit is de code van de EJS template
``` html
<img src="../images/succes.png" alt="Succes" id="succesimg">

<h2>Registratie succesvol!<br>
    U word automatisch doorgestuurd naar het inloggen  </h2>

<h3>Word u niet doorgestuurd?<br>
    <a href="/"><span class="logintext">Klik hier om verder te gaan</span></h3>

```

Hier is de code die de pagina forward naar het inloggen. Helaas kreeg ik dit stukje niet werkend vanuit de index, maar wel vanuit de EJS template.

``` js
    setTimeout( () => {
        // na een timeout van 5 sec doorsturen
        window.location = "/";
    }, 5000)
```


## Bronnen
* [Bcrypt Module](https://www.npmjs.com/package/bcrypt)
* [Mongoose Schemes](https://mongoosejs.com/docs/guide.html)

