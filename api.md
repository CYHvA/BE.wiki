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

## But how did I use a third-party API ?

The first part is similar as the web API, starting with making a new ```.js``` file to add the third-party API to the website. I first wanted to use an API that has something related with the initial concept, but I couldn't think about any progressive enhancement as a solution so I picked [Place Dog](https://place.dog/) as my third-party API to imitate as an album cover. This API is a simple API that randomize a picture of a dog as ```.json```. I wrote this following code: 

```js
const blocks = document.querySelectorAll('section.blocks')

// Voor elke section binnen class block
blocks.forEach(section => {
  //Aanwijzen van de 1e foto en die weghalen
  const image = section.children[0];
  image.remove();

  //Omdat de eerste foto is verwijdered, is de telling weer op 0 en word de API geplaatst
  const thumb = section.children[0];

  fetch('https://place.dog/200/200')

  // Deze API hoeft niet omgezet te worden naar een .json omdat het al een .json API is
  // De "thumbNail" vullen met de "data"(API) en geef ik de URL mee
  .then( data => {
    thumb.innerHTML = `<img src="${data.url}"/>`
  })

  // Hiermee catch ik de error op als er een error is.
  .catch( error => console.error(`Error fetching message: ${error.message}`)
  );
});
```
I first had it working on a single object, the API only generate one url as picture and doesn't have an array with different url's I can choose from. So my solution goes as following: 

```js
const blocks = document.querySelectorAll('section.blocks')

// Voor elke section binnen class block
blocks.forEach(section => {
```

With the first line, I simple called a ```document.querySelectorAll``` to target ```section.blocks```. After I targetted the object I wrote a ```forEach``` loop to apply a picture in every single object. For the "progressive enhancement" part I made wrote this following lines:
```js
 //Aanwijzen van de 1e foto en die weghalen
  const image = section.children[0];
  image.remove();

  //Omdat de eerste foto is verwijdered, is de telling weer op 0 en word de API geplaatst
  const thumb = section.children[0];
```

Whenever Javascript is running it will remove the default image and replaces it with the API image afterwards: 
```js
fetch('https://place.dog/200/200')

  // Deze API hoeft niet omgezet te worden naar een .json omdat het al een .json API is
  // De "thumbNail" vullen met de "data"(API) en geef ik de URL mee
  .then( data => {
    thumb.innerHTML = `<img src="${data.url}"/>`
  })

  // Hiermee catch ik de error op als er een error is.
  .catch( error => console.error(`Error fetching message: ${error.message}`)
  );
```
With this code I simply fetch data from ```fetch('https://place.dog/200/200')``` and push the data to ```data``` with ```.then( => data``` and using ```thumb.innerHTML``` to manipulate the HTML by inserting a link fetched from the API. The ```data.url``` is used by the provided data scheme from the API.
```js
thumb.innerHTML = `<img src="${data.url}"/>`
```

## What trouble did I had with the API's ?

I had certain issues with the API's, like realizing that a lot of modern third-party API's are already converted to ```.json```, so by converting ```.json``` to a ```.json``` with ```.then( data => .json())``` it will create an error. It gives a error like ```Unexpected token in JSON at position 0``` with a ```console.log(data)```. After watching several video's I translated the ```.json``` file and watched it via Network tab within the Inspector. There you can read the .json file in text, depending which language it is. But it had all foreign characters and nothing was readable. So I thought to myself, "Maybe it's already a .json file" and removed the conversion line and it worked. 

I also had trouble with the third-party API, it used to render only once in the first section. So I had to re-write and rethink the logic behind the whole process. So by thinking it out loud, it seems to help me with resolving the logical issues. 

Sources I used:
* [https://youtu.be/aUjBvuUdkhg](https://youtu.be/aUjBvuUdkhg)
* [https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
* [https://www.youtube.com/watch?v=7f2HNadULOs](https://www.youtube.com/watch?v=7f2HNadULOs)
* [https://youtu.be/2IbRtjez6ag](https://youtu.be/2IbRtjez6ag)
* [https://youtu.be/0t0R8x0wVe8](https://youtu.be/0t0R8x0wVe8)
* [https://youtu.be/cuEtnrL9-H0](https://youtu.be/cuEtnrL9-H0)