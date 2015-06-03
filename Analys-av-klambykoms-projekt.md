## Om projektet
Christian Nilsson har, likt mig, gått RIA-JS-kursen och därmed också gjort en RIA-app i JavaScript.
Där jag gjorde en kassaapparat gjorde däremot Christian en podcast-spelare. En riktigt snygg, stilren och modern app om jag får säga det själv.
### Kursen hade som kurskrav att man använde sig av några bibliotek nämligen:
* React - Det är ett bibliotek gjort av Facebook som ett hjälpmedel att enkelt skapa dynamiska hemsidor med hjälp av JavaScript. Sättet de använder sig av kallas virtual DOM, det låter dig skapa komponenter som lätt går att återanvända. Och då menar jag väldigt lätt. För att underlätta arbetet för programmerarna som använder sig av deras bibliotek har de har utvecklat ett sätt att mer eller mindre koda HTML-kod som skall ritas ut på skärmen rätt uppochner i JavaScript-filen. Detta kallar de för [JSX](https://facebook.github.io/react/docs/jsx-in-depth.html).
I React skapar man React-klasser som sedan kan användas i JSX som om de vore HTML-taggar. Kort exempel kan likna det här:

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
Om man tittar i koden ser du en tagg som heter <LoadMore>, detta är en tagg han definierat. Så för att göra ett urskuret utdrag ur LoadMore-klassen ser den mer eller mindre ut såhär:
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
* Firebase - Det är en tjänst och ett bibliotek som tillåter dig att spara JSON-formaterad data på deras internet-baserade servrar. Deras event-baserade datahanteringssystem gör det väldigt lätt att implementera flödet till och från deras servrar. Det behöver alltså inte vara mycket svårare än:
```
// Get episodes from firebase
    this.itemsRef = new Firebase(
        'https://blinding-torch-6567.firebaseio.com/podcasts/' + this.getParams().id + '/items');
    this.itemsRef.orderByPriority().on('child_added', this.onItemAdded);
```
* Samt gulp