Welcome to the mautrix-whatsapp wiki!

## Quick Guide
For a more detailed list click the titles.

### [Bridge Setup](https://github.com/tulir/mautrix-whatsapp/wiki/Bridge-setup)
1. Run `go get maunium.net/go/mautrix-whatsapp` to install mautrix-whatsapp in `$GOPATH` (if unset, it defaults to `~/go`, the binary will be `$GOPATH/bin/mautrix-whatsapp`).
2. Get the config file, [`example-config.yaml`](https://github.com/tulir/mautrix-whatsapp/blob/master/example-config.yaml), name it `config.yaml` and update it to your liking.
3. Run `mautrix-whatsapp -g` to generate the appservice registration.
4. Add the path to the registration file to your synapse config.
5. Run `mautrix-whatsapp` to start this bridge

### [Authentication](https://github.com/tulir/mautrix-whatsapp/wiki/Authentication)
1. Start a chat with the bridge bot. The bot should say "This room has been registered as your bridge management/status room."
2. Type `login`.
3. Scan the QR code. Using WhatsApp - in the Chats screen > Menu > WhatsApp Web.
4. the bot should inform you of a successful login and the bridge should start creating portal rooms.

## Discussion
Matrix room: [#whatsapp:maunium.net](https://matrix.to/#/#whatsapp:maunium.net)

In case you need to upload your logs somewhere, be aware that they contain your contacts' and your phone numbers. Strip them out with `| sed -r 's/[0-9]{10,}/📞/g'`