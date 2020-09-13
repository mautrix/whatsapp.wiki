## Prerequisite
1. Check that "normal" bridging is working properly by following [these instructions](https://github.com/tulir/mautrix-whatsapp/wiki/Authentication)
2. Logout from "normal" bridging in your ``bridge management/status room``
3. Optional? Give administrator rights to the bridge account in the home server database, so that it can create portals in a dedicated whatsapp community

## Configuration
1. Create a new room for relaybot management beforehand, e.g. named ``Relaybot management room``
2. Enable the relaybot and set the management room ID in [the relaybot config](https://github.com/tulir/mautrix-whatsapp/blob/v0.1.4/example-config.yaml#L221-L227).
3. Optionally, add your matrix account to the [`invites` list in the config](https://github.com/tulir/mautrix-whatsapp/blob/v0.1.4/example-config.yaml#L228-L229) to get invited to the automatically created portal rooms by the relaybot.
3. Make sure the users you want to let into rooms have at least the `relaybot` permission in [the permissions section](https://github.com/tulir/mautrix-whatsapp/blob/v0.1.4/example-config.yaml#L207-L219).
4. You may also want to set [`allow_user_invite`](https://github.com/tulir/mautrix-whatsapp/blob/v0.1.4/example-config.yaml#L175-L177) to `true` so that you can invite more users to portals created by the bridge. Beware to set it before the portal is created! Alternatively, admin rights can be given later individually in a portal, see below item 3. 
5. Restart the bridge and invite the bridge bot to the ``Relaybot management room``.

## Logging in
1. Commands in the ``Relaybot management room`` will always affect the relaybot instead of your own account, so simply use the normal `login` command to make the relaybot log into WhatsApp. Could also be that you have to use `!wa login` 
2. Like with normal login, the relaybot will sync all whatsapp chats. For newly created portals, everyone in the `invites` list (mentioned earlier) will be invited with priviledge 95.
3. Invite as many authorized matrix users as you want to created portals from one invited account. If you do not have rights to invite (e.g. priviledge 95), then type `!wa set-pl @user:server_name 100` in the portal from your bridge admin account. 

## Creating new WhatsApp groups from a Matrix room
There are currently a few bugs that affect this:
* You can only invite the bridge bot to an empty room ([#208](https://github.com/tulir/mautrix-whatsapp/issues/208))
* You can only create groups in encrypted rooms due to a bug in the bridge ([#209](https://github.com/tulir/mautrix-whatsapp/issues/209)).

1. Invite the bridge bot to the Matrix room.
2. Invite the ghosts of any WhatsApp users you want in the group right away.
3. Make sure the room has a name.
4. Run `!wa create` (or `!wa relaybot create` to create it through the relaybot)

## Bridging existing Matrix rooms to existing whatsapp group
Bridging existing rooms is not currently implemented. However, you can fairly easily modify the database to point the bridge at a different room.

TODO: the bridge bot probably needs inviting at some point

1. Find the JID of the whatsapp group you want to bridge using `!wa relaybot list groups` (or just `list groups` in the relaybot management room).
2. Find the internal ID of the target matrix room (Room settings → Advanced → Internal room ID in Element Web).
3. Stop the bridge.
4. Run `UPDATE portal SET mxid='<target room id>' WHERE jid='groupid@g.us';` in the database.
5. Start the bridge. The bridge should automatically sync the group members from WhatsApp and messages should be bridged in both directions.