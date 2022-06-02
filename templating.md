# Templating

## What templating engines did you research?

I researched several templating engines, like EJS, PUG en HAML.

EJS is recommended to beginners, it is very similar to JS and HTML. Most developers are familiar with these languages, so without learning too much different syntaxes. EJS is a beginner-friendly template engine. Besides their beginner-friendlyness it also has very active community, this will be very useful for troubleshooting. 

PUG is also very similar to HTML and is known the be a very minimalistic syntax. The main feature PUG offers is their less time consuming shortcuts. PUG syntax are just HTML but without a closing tag, for example ```p Hello``` will be rendered as ```<p> Hello </p>```. The biggest disadventaged of this feature will be readability. This can be very confusing to read for big projects, this is also not universally readable. 

HAML is very similar to PUG, it also has a very minimalistic syntax. The syntax also don't have a closing tag like PUG, but instead of just using a syntax without markers, HAML uses ```%``` as example: ```%p Hello```will be rendered as ```<p> Hello </p>```. This has the same pros and cons like PUG. But the difference between PUG and HAML are minimal. HAML uses indentations to define its coding structure, but accidently add a space and it will causes errors, one of its biggest flaws. 

## Why did you pick a specific templating engine?

I personally picked EJS, because of the similarity of HTML language. This will be helpful since I am currently familiar with HTML and CSS. So the gap between different writing styles or language is not far off. Reading the code will be less confusing to me and knowning it has a very active community, me as a beginner will be more attracted to a beginner-friendly template engine. 

## What are useful features of the templating engine?
The useful features of a template engine will be using "partials", this means you write a block of code that you add to a different page to avoid rewriting or copying a whole structure of code into a new file. 

Besides the partials, you can mix in languages within one HTML file like JS. ``if else`` statements can be made in the template engine to make it very specific. 

## What additional features / plugins did you configure?

VSCode only understands the standard languages such as JS, HTML or CSS and much more. But installing a specific template engine, VSCode will not understand its language and will not give any feedback to the developer. So I installed EJS language support extension, so VSCode can understand the template engine language. 

