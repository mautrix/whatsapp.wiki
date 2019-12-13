Welcome to the mautrix-whatsapp wiki!

## How The Components Fit Together
![Diagram of components: matrix, bridge, whatsapp, clients](https://gazizova.net/pub/mautrix-whatsapp.png)
(Image by [Азат](http://matrix.to/#/@azata:gazizova.net))

This bridge is the component labeled "mautrix-whatsapp bot".

## Setup
* [Bridge setup](https://github.com/tulir/mautrix-whatsapp/wiki/Bridge-setup)
    * [Bridge setup with Docker](https://github.com/tulir/mautrix-whatsapp/wiki/Bridge-setup-with-Docker)
* [Android VM setup](https://github.com/tulir/mautrix-whatsapp/wiki/Android-VM-Setup)

## Usage
* [Authentication](https://github.com/tulir/mautrix-whatsapp/wiki/Authentication)

## Discussion
Matrix room: [#whatsapp:maunium.net](https://matrix.to/#/#whatsapp:maunium.net)

In case you need to upload your logs somewhere, be aware that they contain your contacts' and your phone numbers. Strip them out with `| sed -r 's/[0-9]{10,}/📞/g'`
