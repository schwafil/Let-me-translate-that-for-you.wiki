
## Choosing the Translate API

Translate API from Google is unfornutanely paid. More precise - it has a trial version, but for registration it is needed to specify a credit card. So I'll rather use  [Yandex translate](https://translate.yandex.com/) service, which is free and provides an API key. 

### Test of the API
[https://translate.yandex.net/api/v1.5/tr.json/translate?lang=en-de&key=trnsl.1.1.20161109T192427Z.955c26961d3048cc.c884c448b42906146b4ef6013aa9a653d6a40a0a&text=Hello World](https://translate.yandex.net/api/v1.5/tr.json/translate?lang=en-de&key=trnsl.1.1.20161109T192427Z.955c26961d3048cc.c884c448b42906146b4ef6013aa9a653d6a40a0a&text=Hello World)

## Basic website design 
Implement using html, Javascript and maybe CSS styles. Simple desing to ease use of this app. Connect to Yandex API

##  Facebook API + Express Server

Use the FB API to let user store his translations for later use. In order to implement this, server is needed to store user data. Use OpenShift cloud and deploy a Express server API there. API functions - create user, add/delete translations

## Animation + link generation

To implement style of lmgtfy, link generator is needed - to share the translation easily. Animation to make it look like automatic translation (to show user how easy it is to translate text on the Internet). Simple Javascript will do the magic. 