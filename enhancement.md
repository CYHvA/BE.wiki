# Progressive Enhancement

Progressive Enhancement is a term used in developing code. A progressive enhancement helps making the product more accessible with different platform such as desktop, mobiles, tablet and different operating systems. If for example a product is optimized for Chrome because Chrome has a specific feature where the product works flawlessly. The product will not work flawlessly on other platform such as Firefox or Safari. A different example is, 90% of the website are currenly working with different javascripts for different functions such as forms, animations, api's, etc. Without Javascript, will the website essential parts still work ? Are there any setbacks or alternatives that still does the same thing but in a different way ? 

![src: https://miro.medium.com/max/1400/1*GML-gS1uXZHrEOh_cb01Lg@2x.png](https://miro.medium.com/max/1400/1*GML-gS1uXZHrEOh_cb01Lg@2x.png)

_src: https://miro.medium.com/max/1400/1*GML-gS1uXZHrEOh_cb01Lg@2x.png_

## How did I use "Progressive Enhancements" with my API's ?

It's important that even without Javascript the user should still get the same result and the most important data. My web API is a "Intersection Observer", it lazy-loads section that are outside the viewport. This will reduce the internet usage (which means faster response) and also give a cool effect/feedback to the user whenever it pops up. So whenever Javascript turns off, it simply loads everything at once and removes the lazy-load and feedback. And for the third-party API it simply fetches images that the API provides and if Javascript turns off it will replace it with a default image given within the HTML.

**When Javascript is on**
![image](https://user-images.githubusercontent.com/94470249/176542479-d15cf234-8741-4182-b228-c8d00db73eb2.png)

**When Javascript is off**
![image](https://user-images.githubusercontent.com/94470249/176542204-aea73921-7ba1-4a69-8adc-dfe768c8dc8e.png)

With following code below I will explain how this code works with Javascript turning off: 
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

This is the script for the "Intersection Observer", I explained how this works in "API". But whenever javascript turns off, this script is not functional anymore. So no code from this script will get rendered. 

```css
.blocks {
    background-color: #edede9; 
    display: flex;
    align-items: center;
    padding-left: 4em;
}

.hidden {
    opacity: 0;
    transition: all 500ms;
}

.show {
    opacity: 1;
    transition: all 500ms;
}
```

But by using opacities that gets added whenever Javascript is turned on, it will execute a ```.hidden``` or ```.show``` on the section. But in default it will just show as a regular object written in ```.blocks```. 


This is solution is similar to the web API. If the script runs, it will delete the default image given within the HTML and it will replace it with the fetched image. 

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

This code just removes the default image, selected by ```section.children[0]```. This is used because it will only render 1 image on the first section. 
```js
  //Aanwijzen van de 1e foto en die weghalen
  const image = section.children[0];
  image.remove();

  //Omdat de eerste foto is verwijdered, is de telling weer op 0 en word de API geplaatst
  const thumb = section.children[0];
```

And whenever Javascript is turned off, these following code will replace the API with a default image given within the database. (See ```<img src="images/no-photo.jpg" class="img" alt="foto">)```

```html
<section class="blocks">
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
```