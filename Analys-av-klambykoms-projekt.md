## Kort sammanfattning om projektet
Jag har gått en RIA-JS-kurs där jag gjorde en kassaapparat.
Även [Christian Nilsson](https://github.com/klambycom/) har gått denna och därmed också gjort en RIA-app i JavaScript. Han har lyckats göra en riktigt stilren, modern och snygg podcast-spelare som han kallar [Podcat](https://github.com/klambycom/Podcat). Vi ska titta närmare på hur appen fungerar och hur han kodat den.

### Kursen hade som kurskrav att man använde sig av några bibliotek, nämligen:

* [React](https://facebook.github.io/react/) - Det är ett bibliotek gjort av Facebook som ett hjälpmedel att enkelt skapa dynamiska hemsidor med hjälp av JavaScript. React låter dig skapa komponenter med innehåll som lätt går att uppdatera. Bakomliggande använder de sig av något de kallar de för [virtual DOM](https://facebook.github.io/react/docs/glossary.html). Mer info om React och virtual DOM kan man hitta [här](http://blog.reverberate.org/2014/02/react-demystified.html). Virtual DOM är ett metod som låter programmeraren skicka in allt data som ska renderas på skärmen för att sedan räknas ut vad skillnaden är, och endast skillnaderna får så kallade [DOM update calls](http://www.w3schools.com/js/js_htmldom_html.asp). Detta för att optimera hastigheten för webbläsaren. För att underlätta arbetet för programmerarna som använder sig av deras bibliotek har de utvecklat ett sätt att mer eller mindre koda HTML-kod som skall ritas ut på skärmen rätt uppochner i JavaScript-filen. Detta kallar de för [JSX](https://facebook.github.io/react/docs/jsx-in-depth.html).
I React skapar man React-klasser som sedan kan användas i JSX som om de vore HTML-taggar för att på ett enkelt sätt återanvända dina klasser på flera ställen. Kort exempel kan likna det här:
 ```
var Feed = React.createClass({
  render: function () {
    return (
        <div id="feed">
          <h1>Feed</h1>
          <div>{episodes}</div>

          <LoadMore onMore={this.handleLoadMore} perPage={15} total={this.state.items.length}>
            Load more episodes
          </LoadMore>
        </div>
        );
  }
});
```
 Om man tittar i koden ser du en tagg som heter \<LoadMore\>, detta är en tagg han definierat. Så för att göra ett urskuret utdrag ur LoadMore-klassen ser den mer eller mindre ut såhär:
 ```
var LoadMore = React.createClass({
  render: function () {
    if (this.state.page * this.props.perPage < this.props.total) {
      return (
          <a href="#" className="show-more" onClick={this.handleClick}>{this.props.children}</a>
          );
    }

    return <span></span>;
  }
});
```
 I dessa två kodutdrag kan man se att man lätt kan skriva dynamiska värden genom att kapsla in det önskade dynamiska värdet i "{}" och däri mata in en JavaScript-variabel som berättar innehållet i texten.

* [Firebase](https://www.firebase.com/) - Det är en tjänst och ett bibliotek som tillåter dig att spara JSON-formaterad data på deras internet-baserade servrar. Deras event-baserade datahanteringssystem gör det väldigt lätt att implementera flödet till och från deras servrar. Det behöver alltså inte vara mycket svårare än:
 ```
// Get episodes from firebase
this.itemsRef = new Firebase('https://accontName.firebaseio.com/podcasts/' + this.getParams().id + '/items');
this.itemsRef.orderByPriority().on('child_added', this.onItemAdded);
```
 Här skapar den ett nytt Firebase-objekt kopplat till JSON-objektets underobjekt podcasts och plockar där dess underobjekt vid namnet av ett unikt id. Därefter kopplas eventet 'clild-added' som innebär att om det läggs till en podcast i servern kommer alla klienter som är uppkopplade få ett "meddelande" och eventet körs. I det här fallet är det metoden onItemAdded som är metoden som skall köras. Värt att nämna är att även vid kodstart körs eventet, vilket innebär att man inte behöver duplicera koden bara för att man ska få alla podcasts vid programstart OCH vid uppdatering.

* Samt [Gulp](http://gulpjs.com/) - Gulp är ett system som hjälper till med alla dessa mer eller mindre triviala men ändå så väldigt upprepande uppgifter. Ett utmärkt exempel är till exempel om man, som i Christians fall använder sig av SASS, så måste man "kompilera" detta till vanlig CSS. Detta görs egentligen lätt med ett kommando, men det måste kommas ihåg att göra varje gång. När man samtidigt lägger till uppgiften att "browserify":a koden, som innebär att du lägger ihop alla filerna till en stor JavaScript-fil som räknar ut alla beroenden och löser ut allt detta åt en, så blir det plötsligt två kommandon som måste köras varje gång du har ny kod som ska testas.
Därför sätter du ihop detta i en gulp-fil med olika sådana här uppgifter, kopplar dessa samman och behöver enbart köra en uppgift och den sköter resten. Ett urklipp ur Christian gulp-fil ser ut som följer:
 ```
gulp.task('browserify', function () {
  return gulp.src(paths.main)
    .pipe(browserify({ transform: 'reactify', debug: true }))
    .pipe(concat('main.js'))
    .pipe(gulp.dest(paths.dist));
});
gulp.task('default', ['browserify', 'copyindex', 'sass']);
```
 Att tillägga är dessutom att det är möjligt att göra dessa uppgifter mer eller mindre helt automatiserade genom att skapa en lyssnare. Detta är något jag gjorde i min uppgift. Detta innebär att jag enbart behövde köra min gulp-task en gång vid start av varje kodsession och sedan kände den av när jag sparade mina filer och körde då, när jag sparade, de uppgifter som var kopplade till den typen av fil. Samt att jag dessutom fick den att ladda om min webbläsare åt mig automatiskt efter detta.

## Om Podcat
Podcat är en app för att skapa spellistor av podcasts eller med hjälp av sökfunktionen hitta färdiga podcast-flöden med färdiga flöden med (oftast är det episoder av) podcasts. som man kan prenumerera på och lyssna på. Man kan även lägga in egna flöden i RSS-format in i spelaren om man har en lista som inte redan finns med i hans register. Den har även en flik som heter playlist, som mer fungerar som en uppspelningskö där man kan lägga olika episoder från olika flöden och skapa en egen kö av vad man vill lyssna på.

### Hur har Christian skapat sin app?
En stor skillnad vi har på våra projekt är att han använder sig av väldigt många, något mindre, kodfiler och klasser. Något som är god praxis, och något som jag i den här kursen hade lite svårt att göra själv, och något som jag bör träna på gällande JavaScript, som inte är mitt modersmål inom programmering. 

Något annat som jag själv inte använde till mitt projekt, men som Christian antagligen fick ganska stor nytta av, var ett bibliotek som heter React router. Ett bibliotek som jag nu något i efterhand känner skulle underlätta lite om jag använde det i mitt eget projekt. Detta bibliotek används för att underlätta sidhantering genom att koppla en URL med en React-klass.
Kodurklipp ur Christians kod för att sätta dessa värden blir något i stil med:

```
<Route name="app" path="/" handler={App}>
    <NotFoundRoute handler={NotFound} />
    <Route name="playlist" handler={Playlist} />
    <Route name="feed" handler={Feed} />
    <Route name="podcast" handler={Podcast} path="podcast/:id" />
    <DefaultRoute handler={Explore} />
</Route>
```

JavaScript-variablerna som finns inlagda i handler är sidan som skall renderas, och där det står path så skickas även ett id med som React-klassen kan använda, i det här fallet för att veta vilket podcast-flöde som ska visas när sidan dyker upp. Exempel på hur det fungerar är om URL:en pekar in på "mappen" '/feed' så renderas React-klassen Feed, som innehåller en lista med alla avsnitt av alla dina prenumererade feeds sorterade i datumordning.

En tredje, relativt stor skillnad vi hade på våra projekt var användandet av biblioteket [Reflux](https://github.com/spoike/refluxjs). Reflux hjälper dig med kommunikationen mellan vyn och resten av programmet. Utgår man från ett vanligt MVC-projekt så blir det lätt många beroenden mellan olika vyer och modeller och det är bland annat lätt att råka ut för oändliga loop-beroenden som är svåra att spåra. Istället så låter Reflux aktioner gå via en så kallad dispatcher, som ser till att skicka rätt aktion vidare till rätt store. En stores roll kan liknas lite vid rollen modell har i MVC, men de har koll på tillståndet på flera objekt. Efter att storen har gjort sina uppgifter, till exempel beräkningar, så uppdateras vyn.

Man kan se en graf på ungefär hur det fungerar här:

![Flux-diagram](https://facebook.github.io/flux/img/flux-simple-f8-diagram-explained-1300w.png)

Christian använde sig av Reflux i de flesta events när användaren interagerar med appen. Ett exempel podcast-spelaren där han skapar aktionerna:
```
var actions = Reflux.createActions([
  'play',
  'pause',
  'toggle',
  'reload'
]);
```
Där han senare använder sig av dessa aktioner som om de vore helt vanliga funktioner, han kallar till exempel på
```
PlayerActions.play(items[0].audio_url, autoplay);
```
för att berätta för alla stores som lyssnar att han ska spela upp ljudfilen som har 'items[0].audio_url' som url.
Han har sedan en store som lyssnar på just detta eventet:
```
onPlay: function (url, autoplay) {
    // Change src if current url is not already playing
    if (AudioPlayer.src !== url) {
      AudioPlayer.src = url;
    }

    // And play unless autoplay is false
    if (typeof autoplay === 'undefined' || autoplay === true) {
      AudioPlayer.play();
    }

    this.trigger(!AudioPlayer.paused);
},
```
Därefter kommer eventet ut till klasserna som i sin tur lyssnar på det eventet:
```
mixins: [Reflux.listenTo(PlaylistStore, 'onPlay')],
onPlay: function (episode, type) {
    this.changeEpisode(episode, (type !== 'add' && type !== 'remove' && type !== 'move'));
},
```
Reflux är ett system vars implementering jag för tillfället inte helt greppar. Jag känner dock att jag nu, efter att noga ha kollat igenom Christians kod, samt läst mycket om det på internet, börjar fatta hur hela systemet fungerar, och även detta hade varit ett bra tillägg till min app.

Såvitt jag kan se lagrar han enbart en sak av det användaren gör på Firebase-servern, nämligen listan på podcasts som är tillagda av användare och kan synas under "New podcasts" på startsidan. All annan lagring som sker, som 'Playlist', 'Feed' och 'Your subscriptions' lagras i stället i local storage. Vilket innebär att så fort du byter webbläsare eller dator så måste du fylla på dina subscriptions igen. (Alternativet hade väl varit att implementera ett användarkonto-system, vilket hade inneburit mycket extra arbete, så jag står definitivt bakom valet)

Kollar man igenom beroendena projektet har så har jag nu fått med de stora beståndsdelarna i Christians applikation. Så summan av kardemumman: Jag har mycket att lära gällandes JavaScript, och jag förstår också nu varför det inte är mitt favoritspråk. Det kan mycket väl bero på att jag suttit så mycket i objektorienterade språk att jag blivit arbetsskadad av det, men i mina ögon är det för ostrukturerat eller öppet (det är den närmsta förklaringen jag kan ge). Det finns inget som definierar det ena från det andra. Ett exempel är hur Reflux låter sina event hoppa framåt i ledet, och för mig som inte är så väl insatt i koden är det svårt att följa tråden. Speciellt när den automatiskt skapade så kallade 'listenables', som jag till slut efter mycket research, förstod att det var de tidigare definierade eventen, med tillägget 'on' i början. Detta gjorde mig mycket förvirrad och gjorde koden, i min åsikt, mycket svårare att tyda.
Gällande att JavaScript i mina ögon är ostrukturerat har React hjälpt mig mycket med att få mig att se JavaScript mer strukturerat, mycket tack vare deras fina klasser, och det fick mig att faktiskt gilla språket igen. När jag började den här kursen tyckte jag faktiskt, om jag ska vara ärlig, att JavaScript var ett skitspråk. Men nu tycker jag att det är ett språk värt att tala om igen.