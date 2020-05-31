## Prerequisites
* config file
* * enable relaybot
* * set relaybot management room: f.i. use the direct chat from your matrix admin account to the whatsapp-bridge, you can find the internal room id easily in Riot under a room's Settings/Advanced/Internal room ID: '!xxxxxxxxxx@server.com'
* * any reply to commands starting with 'relaybot' will be sent to the management room, regardless which user sent the command
* * permissions for a user to issue relaybot commands (f.i. "*": relaybot)
* * if you want to be remain the bridge feature for the person doing the relaying, that matrix user MUST be in the array, e.g. `invites: ["@brideuser:example.com"]`. Do not forget the quotation marks around the user.

## Steps
The following steps will get you a working bridge between a matrix room and a whatsapp room/group where the bridge will relay any messages from all users in either the matrix or whatsapp room to each other. In whatsapp all messages will be sent by the account who is logged in with a prefix for the source matrix user (see message_formats in the config file). On the matrix side the bridge will still create matrix users corresponding to the whatsapp users when they send a message.
* invite the whatsapp bridge to a direct message in matrix and do a normal `login`
* you can also use this room as management room in the config file, remember to restart the bridge if you change the config file
* check that you are logged in correctly by sending a `ping`, you should get a reply that your connected OK
* create a group in whatsapp (or have yourself invited to one) which you want to have relayed
* if you are logged in correctly, the bridge should now invite you to that room on the matrix side
* send a `relaybot help` either in the direct chat to the whatsapp bridge, or via `!wa relaybot help` in any room where the bridge is inside
* you should get a usual looking list of the bridge's commands sent in the management room
* enable relaybot mode by `!wa relaybot login` and scan the QR code as usual with the same phone, you will get some warning that the other session has logged out, that's fine
* now the bridge should have switched to relaybot mode instead of bridge mode. You can confirm this by `!wa ping` where you should get "You're not logged into WhatsApp". And `!wa relaybot ping` where you should get "Connection to WhatsApp OK"
* Now if you write in the chat on the matrix side with your matrix user the bridge should already relay your messages with the prefox of your username
* The only thing left is to invite as many matrix users in the relayed matrix room as you wish:
* * Since you have no admin rights in that matrix room you can simply use the client-server-api (https://matrix.org/docs/guides/client-server-api) with the AS-token from your bridge to invite users:
`curl -XPOST -d '{"user_id":"@buddy:buddyserver.net"}' 'https://matrix.buddyserver.net:443/_matrix/client/r0/rooms/!MYROOMID:buddyserver.net/invite?access_token=XXXXXXXXXXXXXXXXXX' -w "\nHTTP status code: %{http_code}\n"`
* * where `@buddy:buddyserver.net` is the user to be invited, `matrix.buddyserver.net:443` the homeserver and port, `MYROOMID:buddyserver.net` the internal matrix room id, and `XXXXXXXXXXXXXXX` the bridge's AS token (find it in the registration file)
* * if HTTP status code is equal to `200` the request was successful