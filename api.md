# API 
In this part I will explain what API's I used for this project, why I used them and what resources I used for this assessment regarding API's.

I found several web API's that might be useful to my project such as: 

* [Intersection Observer](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
* [Geolocation](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)
* [HTML Drag & Drop](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)
* [CSS Font Loading](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Font_Loading_API)

I also found some third-party API's that might be useful like:

* [Place Dog](https://place.dog/)
* [KSoft.Si Lyrics (Lyrics API)](https://docs.ksoft.si/api/lyrics-api)
* [Lyrics.ovh (Lyrics API)](https://lyricsovh.docs.apiary.io/#)
* [Spotify Metadata](https://developer.spotify.com/documentation/web-api/)

These API's are web-API's, which means these API's are build within the support browser. Features the browser already has build within to improve the experience while using the product. For the web-API, I used "Intersection Observer". Because it can be used for a lot of different stuff such as lazy loading the images or lazy-loading text, it also enhances the overall look because of the small animation it provides. 

## So how did I implement the "Intersection Observer" Web API ? 

First of all, I simply made a new ```.js``` file to start coding. The new js file, I simply linked it with the ```profile.ejs``` page to initiate the script on the ```profile.ejs``` page. With this code: 
```html
 <script src="/js/observer.js"></script>
```
I added a class to the section that I wanna observe, the observed section is classed as ```.blocks``` as you can see in the code below:
```html
 <article>
        <% tracklist.forEach(function(track) { %>
            <section class="blocks">
                <img src="images/no-photo.jpg" class="img" alt="foto">
                <div id="thumbnail"></div>
                <div class="container">
                    <h2><%=track.title%></h2>
                    <h3>Artist:</h3>
                    <p><%=track.artistname%></p>
                    <h3>Released Year:</h3>
                    <p><%=track.year%></p>
                    <h3>Genre:</h3>
                    <p><%=track.genre%></p>
                    <h3>Producer:</h3>
                    <p><%=track.producer%></p>
                </div>
            </section>
        <% }) %>
    </article>
```

After the connection I wrote this code:

```js
// Target DOM .blocks class in profile.ejs
const target = document.querySelectorAll(".blocks");

// Maken van een IntersectionObserver met waarde "entries"
const observer = new IntersectionObserver(
  (entries) => {

    // Voor elke "entry" uit waarde "entries"
    entries.forEach((entry) => {

      // Als vieport = is Intersected dan voeg .show class toe
      if (entry.isIntersecting) {
        entry.target.classList.add("show");
      }
    });
  });

  //Voor elke item vanuit target/.blocks > "block"
  target.forEach((block) => {

  // Observeer elke "block"
  observer.observe(block);

  //Voeg vervolgens ".hidden" class toe
  block.classList.add("hidden");
});
```
This code works as explained: 

I made a new ```const``` which is using ```new IntersectionObserver``` a method provided by the browser. This is observing the section I have targetted with ```const target = document.querySelectorAll(".blocks");```
```js
const observer = new IntersectionObserver(
  (entries) => {
```

And for each ```entry``` if the ```entry``` has crossed or is in the viewport it will load and adds a class ```.show```
```js
// Voor elke "entry" uit waarde "entries"
    entries.forEach((entry) => {

      // Als vieport = is Intersected dan voeg .show class toe
      if (entry.isIntersecting) {
        entry.target.classList.add("show");
      }
    });
```
The ```.show``` class is shown as the code below: whenever an object get a class added ```.show``` it will show up with a transition and goes from ```opacity: 0``` to ```opacity: 1```

```css
.show {
    opacity: 1;
    transition: all 500ms;
}
```
And whenever the item is hidden from the viewport it will show as ```.hidden```. The ```.hidden``` class is shown as the code below:

```css
.hidden {
    opacity: 0;
    transition: all 500ms;
}
```

As the last part, all the items start with ```.hidden``` to hide all items, whenever it gets detected within the viewport it will start with ```.show```
```js
 //Voor elke item vanuit target/.blocks > "block"
  target.forEach((block) => {

  // Observeer elke "block"
  observer.observe(block);

  //Voeg vervolgens ".hidden" class toe
  block.classList.add("hidden");
```
