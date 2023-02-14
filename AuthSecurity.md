The quick install script let you install Simple Torrent with oneline commnad, but it didn't provide proper securities. Additional setps are required after Proof-of-Working.
`bash <(wget -qO- https://raw.githubusercontent.com/FarrukhFaraz/simple-torrent/master/scripts/quickinstall.sh)`

The script install a systemd unit as /etc/systemd/system/cloud-torrent.service:
[Unit]
Description=Cloud torrent download manager
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=~
Environment=AUTH=user:ctorrent
Environment=PORT=3000
ExecStart=/usr/local/bin/cloud-torrent -c ./cloud-torrent.json --host 0.0.0.0 --disable-log-time
Restart=always
RestartPreventExitStatus=42
RestartSec=

[Install]
WantedBy=multi-user.target