# Welcome to the solatTime wiki!

At present there are issues with the code. Previously the azan get triggered when solat time reached, however I realized the ESP32 keep crashing
regularly and I found out HTTPClient cause the crashed as a result very frequent fetch to the API provider. I changed the code to fetch twice in 24 hours but I met with other issue i.e. azan not triggered at all at solat time.

I found out this issue could be due to no active data feeds into the function. What I wanted to do now is to use the data fetched from API into a function and feed this same data until new data come again. The data feed will run at few seconds interval thus simulating frequent fetch from the API. I made a progress but unfortunately is very slow. I hope I can settle the issue soon.

# Update
23/2/2021 - Finished rewritten some part of codes. Now on final testing. Expect some smaller changes in codes in coming days.

# Update 
4/3/2021 - Basic features are working as expected with minor issue to be ironed out later. I'll update about hardware installation here in coming days, in Sya Allah.

# Update

27/3/2021 - New features added:
Configuration parameters for wifi connection and Zone API code via web page. The setup is done once when the gadget moves to new location or if there is changes in wifi parameters. The description how to set it up will be available in the readme section. I may take few days to complete the documentation. 2.Small changes in existing code.
I would call this as version 2.

# Update 15/4/2021 Ver 2.1
I updated server (ESP32) notification when websocket connection is established. Also updated server notification of websocket connection status. During one-time wifi credentials and zone code setup, the server will notify when connection is established. Please wait for the connection before click on submit button. It also notify if connection failed and when the data is successfully saved. Press ESP32 reset button when the data was successfully saved.

# Update 26/04/2021. Version 2.2
In this version external rtc (DS3231) is removed. The system time now obtained from NTP server at every time of system restart. The system automatically restarted at 1 am in the morning. Fetched NTP time then update ESP32's internal rtc. 
