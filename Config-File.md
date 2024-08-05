# Understanding the config file

The config file stores your settings and configuration for using `fertilizer`.

This file will automatically be used if it's found at `src/config.json`. If it's in another location (like when using Docker) you can specify it's location with the `-c` flag.

## Location

**Non-Docker:** `src/config.json`
**Docker:** Inside the directory you mounted to `/config` as `config.json`.

## Mandatory settings

- **`red_key`:** The API key you've generated for RED
- **`ops_key`:** The API key you've generated for OPS

## Direct torrent injection settings (optional)

> [!IMPORTANT]
> Be sure to read the Wiki on direct torrent injection before messing around with these settings

> [!NOTE]
> You can only set up one client for direct injection. For example, don't set up both `deluge_rpc_url` and `qbittorrent_url`

- **`inject_torrents`:** Enables direct torrent injection when set to `true`. Defaults to `false`
- **`injection_link_directory`:** Where to link the files that have been downloaded by the original torrent. Required if `inject_torrents` is enabled
- **`deluge_rpc_url`:** The URL used to connect with Deluge. The usual format is `http://:<password>@<host>:<port>/json` but you can skip the `:<password>@` portion if you don't use a password. 
    - Examples: `http://:supersecret@localhost:8112/json` or `http://deluge:8112/json`
- **`qbittorrent_url`:** The URL used to connect with qBittorrent provided in the format `http://<username>:<password>@<host>:<port>`. However, many setups bypass authentication for local/whitelisted IPs so you may be able to omit the `<username>:<password>@`.
    - Examples: `http://admin:supersecret@localhost:8080` or `http://qbittorrent:8080`