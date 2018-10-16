Welcome to the mautrix-whatsapp wiki!
## Quick Guide
For a more detailed list click the titles.
### [Bridge Setup](https://github.com/tulir/mautrix-whatsapp/wiki/Bridge-setup)
1. `go get maunium.net/go/mautrix-whatsapp`
2. Copy example-config.yaml to config.yaml and update the config to your liking.
3. `mautrix-whatsapp -g` Generates the appservice registration `-c` and `-r` flags to change the default location of the config and registration files. They default to config.yaml and registration.yaml respectively.
4. Add the path to the registration file to your synapse `homeserver.yaml` under `app_service_config_files`.
5. `mautrix-whatsapp`

### [Authentication](https://github.com/tulir/mautrix-whatsapp/wiki/Authentication)
1. Start a chat with the bridge bot. The bot should say "This room has been registered as your bridge management/status room."
2. Type `login`
3. Scan the QR code. Using WhatsApp - in the Chats screen > Menu > WhatsApp Web.
4. the bot should inform you of a successful login and the bridge should start creating portal rooms.
## Discussion
Matrix room: [#whatsapp:maunium.net](https://matrix.to/#/#whatsapp:maunium.net)
