systemd unit example:

Located in `/etc/systemd/system/mautrix-whatsapp.service`
```
[Unit]
Description=mautrix-whatsapp bridge
After=network.target

[Service]
User=mautrix-whatsapp
WorkingDirectory=/home/mautrix-whatsapp/
ExecStart=/home/mautrix-whatsapp/mautrix-whatsapp/mautrix-whatsapp
Restart=always

[Install]
WantedBy=multi-user.target
```

You may need to adjust the `User` the bridge is running as, the `WorkingDirectory` to the folder containing `config.yaml` and `ExecStart` to the path where the binary is located.

After creating or modifying the unit you need to run `systemctl daemon-reload`.

Enable (and immediately start) the service using `systemctl enable --now mautrix-whatsapp`.