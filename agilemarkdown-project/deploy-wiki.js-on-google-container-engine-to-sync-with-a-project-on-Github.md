Title: deploy wiki.js on google container engine to sync with a project on Github  
Created: 2018-05-10 02:22 PM  
Modified: 2018-05-10 02:22 PM  
Author: Matt Reider  
Status: planned  
Assigned: falconandy
Estimate: 5  

# Deploy wiki.js on google container engine to sync with a project on Github

## Problem statement

Github wiki is great, but it costs money to add users to our Github org - and it isn't worth the expense if all they want to do is look at the wiki and add ideas for things.

Whatever we do, it needs to be secure, using OAuth against our Google account to only let internal users look / edit things.

## Potential solution

We could deploy (wiki.js)[https://github.com/Requarks/wiki] to the cloud. It already supports Git, so we can point it at a github server. It also supports OAuth.

It would be good to test an installation of this on Google Container Engine using a docker image, and a cluster of one server, with a mongo DB server for attachments.

I am happy to provide these resources so you can deploy and test it.

Our company uses Kubernetes, so if this is in a docker image, with the right settings, we can easily deploy it on our own infrastructure.

## Comments

  @falconandy let me know what you think of this bit.
  
  @mreider I worked with Docker images and wrote a few custom Docker images. I deployed them to Heroku and to an AWS Ubuntu instance. 
I never worked with neither Google Container Engine nor Kubernetes - but I think, it's not a problem. Just need a bit of time for learning.
Also I never worked with wiki.js - I don't know what features it has. Not a problem too.
