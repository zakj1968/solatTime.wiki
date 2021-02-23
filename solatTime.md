# Welcome to the solatTime wiki!

At present there are issues with the code. Previously the azan get triggered when solat time reached, however I realized the ESP32 keep crashing
regularly and I found out HTTPClient cause the crashed as a result very frequent fetch to the API provider. I changed the code to fetch on twice in 24 hours but I met with other issue i.e. azan not triggered at all at solat time.

I found out this issue could be due to no active data feeds into the function. What I wanted to do now is to use the data fetched from API into a function and feed this same data until new data come again and again very frequently simulating from frequent fetch from the API. I made a progress but unfortunately is very slow, due to I am doing dual mode of learning while doing. I hope I can settle the issue soon.

# Update
23/2/2021 - Complete rewritten some part of codes. Now on final testing.

