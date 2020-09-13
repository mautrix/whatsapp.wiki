## Configuration
1. Enable the relaybot and set the management room ID in [the relaybot config](https://github.com/tulir/mautrix-whatsapp/blob/v0.1.4/example-config.yaml#L221-L227). You should create a new room for relaybot management beforehand.
2. Optionally, add yourself to the [`invites` list in the config](https://github.com/tulir/mautrix-whatsapp/blob/v0.1.4/example-config.yaml#L228-L229) to get invited to the automatically created portal rooms for the relaybot.
3. Make sure the users you want to let into rooms have at least the `relaybot` permission in [the permissions section](https://github.com/tulir/mautrix-whatsapp/blob/v0.1.4/example-config.yaml#L207-L219).
4. You may also want to set [`allow_user_invite`](https://github.com/tulir/mautrix-whatsapp/blob/v0.1.4/example-config.yaml#L175-L177) to `true` so that you can invite more users to portals created by the bridge. Alternatively, bridge admins can use `!wa set-pl` to gain admin privileges in bridge-owned rooms.
5. Restart the bridge and invite the bridge bot to the relaybot management room.

## Logging in
1. Commands in the relaybot management room will always affect the relaybot instead of your own account, so simply use the normal `login` command to make the relaybot log into WhatsApp.
2. Like with normal logins, the relaybot will sync chats. For newly created portals, everyone in the `invites` list (mentioned earlier) will be invited.

## Creating new WhatsApp groups
There are currently a few bugs that affect this:
* You can only invite the bridge bot to an empty room ([#208](https://github.com/tulir/mautrix-whatsapp/issues/208))
* You can only create groups in encrypted rooms due to a bug in the bridge ([#209](https://github.com/tulir/mautrix-whatsapp/issues/209)).

1. Invite the bridge bot to the Matrix room.
2. Invite the ghosts of any WhatsApp users you want in the group right away.
3. Make sure the room has a name.
4. Run `!wa create` (or `!wa relaybot create` to create it through the relaybot)

## Bridging existing rooms
Bridging existing rooms is not currently supported. However, you can fairly easily modify the database to point the bridge at a different room.

TODO: the bridge bot probably needs inviting at some point

1. Find the JID of the chat you want to bridge using `!wa relaybot list groups` (or just `list groups` in the relaybot management room).
2. Find the internal ID of the target room (Room settings → Advanced → Internal room ID in Element Web).
3. Stop the bridge.
4. Run `UPDATE portal SET mxid='<target room id>' WHERE jid='groupid@g.us';` in the database.
5. Start the bridge. The bridge should automatically sync the group members from WhatsApp and messages should be bridged in both directions.