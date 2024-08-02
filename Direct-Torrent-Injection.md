# Direct Torrent Injection

> [!WARNING]
> This is advanced functionality. Experience with tools like [cross-seed](https://www.cross-seed.org) is recommended. If you're new to this tool or cross-seeding in general, make sure you're comfortable with the basic functionality of this program first.

> [!IMPORTANT]
> This is considered experimental and only recommended for Docker users. By using this and providing feedback, you're helping me improve this tool for everyone BUT you're taking all the usual risks inherent to experimental features. 

Direct torrent injection is only available for Deluge, but an adapter for qBittorrent is in progress.

## Before you start

- Make sure you've read, understood, and applied the concepts around the `/data` directory found in the [installation guide](https://github.com/moleculekayak/fertilizer/wiki/Installation#docker)
- Make sure you've read and understood the concepts in the [config file guide](https://github.com/moleculekayak/fertilizer/wiki/Config-File#direct-torrent-injection-settings-optional)

## Setup

- In your config file, set appropriate values for `inject_torrents` and `injection_link_directory`
- In your config file, set authentication details for your torrent client. Currently that's only `deluge_rpc_url`

That's it! Your connection to your torrent client will be validated before every `fertilizer` command (except `--help`, of course)

## Concepts

The distinction between your "output directory" (the `-o` flag in the CLI) and the `injection_link_directory` configuration setting can be confusing.

## Real-world example

Since you've read the blurb on the `/data` directory, I won't reiterate that here other than to say that this only works if there's a `/data` directory mapped to your torrent client and it's the _exact_ same directory you've mounted to `/data` for `fertilizer`.

For my setup, I have an instance of Deluge provided by the `binhex-delugevpn` container. It maps the `/shares/bittorrent` directory on my host to the `/data` directory within the container. If I were to run `ls /shares/bittorrent` on the host, you'd see it holds directories related to torrenting like `complete` and `incomplete`.
