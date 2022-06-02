# Application Structure

Write about how you structured your server and the client / server flow.

## How does the client / server flow work in your application?

Whenever a user goes to the website, they will start on the index page. The index page has been determined by the server.js, which is the "profile" page. The "Profile/Index" page will fetch data from the server that has been setup by MongoDB which is linked also via the server.js. On the "Add Song" page, the user can fill in the form and sends data to the database and after submission the database will re-render the page and the added song will be shown on the index page. 

## What data gets send form the client to the server? 

If the user adds a song to the database, the data has several id's that will be used on the website. Information such as: song name, artist name, released year, genre and which producer has produced the song. 

## What do you do with the data on the server? (clean / filter etc.)

The data in the database will be displayed on the index page. It will show whats inside the database and metadata of an added song. 

## How did you structure your routes (did you mvc)?

The form work as such: the inputs in the form has unique id's, every label has it's own id to communicate with the script. The script will now know which label is which id/category of data. After the collected data, the route will make a connection with MongoDB and sends the data to the database. Once the data has been send, it will re-render the index page and redirect the user to the index page. 

<img width="643" alt="Screenshot 2022-06-02 at 5 33 10 PM" src="https://user-images.githubusercontent.com/94470249/171666071-b545ad30-e21d-4e5a-a5f1-b53198ee9de3.png">

<img width="549" alt="Screenshot 2022-06-02 at 5 32 25 PM" src="https://user-images.githubusercontent.com/94470249/171665907-a6f39be5-71f2-4a78-9f2a-b9d5b000c906.png">

 