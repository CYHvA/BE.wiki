# Deployment

Write about what deployment services you researched and how you deployed your web application.

## What deployment services did you look at how did you decide what deployment service to use?
I looked at Heroku and DigitalOcean and Heroku is a more friendly platform for beginners and it's easier to navigate with their GUI. DigitalOcean is a more advanced platform and is only navigatable through their CLI. 

## What did you need to set-up or configurate to get your web app up and running?
With Heroku you can simply just connect your GitHub repo with a single button. So the changes that you push to GitHub will be detected by Heroku within several minutes. It will synchronize with the repo automatically. 

## What errors / problems did you encouter when deploying?
Unfortunately the set-up with Heroku and GitHub wasn't possible anymore with a single button. So I had to find a way around to by-pass the error (the error was caused by a databreach on the Heroku's server-side so the feature is broken at the moment.) So I had to install Heroku npm files on my local server and made a connection to their service and my GitHub repo. It is still a sleight work way around since I have to push the local file to GitHub and also push the file to Heroku. The synchronization feature doesn't work at the moment with CLI.

I had an issue with Heroku and deploying the live website connected with a working database. I was looking around for a solution with errorcode H10 and status 502. After a lot of researching and trying different methods out I couldn't figure out what the issue was. I deployed a working version but I forget that the version I deployed was still a static site and there was no database attached to the website. So I found out after watching this video: https://youtu.be/68iCwSmSIvA 

This video simply introduced me to the Procfile, Config Var in Heroku and a start script. These steps solved the issue and I was able to push the website to the server without any errors.  