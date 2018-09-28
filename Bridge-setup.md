## Requirements
### Compilation
* Go (1.10+ recommended)

### Runtime
* A Matrix homeserver that supports application services (e.g. [Synapse](https://github.com/matrix-org/synapse))
* A WhatsApp client on a phone (the bridge uses the web API to prevent getting banned). Virtual Androids may or may not work.

## Setup
1. Fetch sources and compile with `go get maunium.net/go/mautrix-whatsapp`
2. Copy `example-config.yaml` to `config.yaml`
3. Update the config to your liking.
4. Generate the appservice registration with `mautrix-whatsapp -g`.
   You can use the `-c` and `-r` flags to change the location of the config and registration files.
   They default to `config.yaml` and `registration.yaml` respectively.
5. Add the path to the registration file to your synapse `homeserver.yaml` under `app_service_config_files`.
6. Run the bridge with `mautrix-whatsapp`.

## Upgrading
1. `go get -u maunium.net/go/mautrix-whatsapp`