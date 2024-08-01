# Installation

## Direct Download

1. Download and extract `fertilizer.zip` from the [latest release](https://github.com/moleculekayak/fertilizer/releases/latest)
2. Install dependencies with `pip install -r requirements.txt`
3. Generate API keys for RED and OPS then add them to `src/config.json`

## Docker

1. Create new directories needed for the container to run and ensure they're writable by the container:
    - A directory for configuration files which will be mapped to `/config`
2. Identify existing directories needed for the container to run and ensure they're writable by the container:
    - A directory containing input torrents which will be mapped to `/torrents`
        - NOTE: This directory should contain the torrents your client is actively working on. For Deluge this is called the `state` directory, for qBittorrent this is called the `BT_backup` directory.
    - A directory that will store output files which will be mapped to `/data`
        - IMPORTANT: If your torrent client is setup using Docker and you want to use torrent injection, it's critical that your `/data` directory here is mapped to the same `/data` directory as your torrent client. For example, my Deluge client maps `/data` to `/shares/bittorrent` so I use `/shares/bittorrent` here as well. You can specify where the different types of output data gets stored in later steps
3. `docker run --rm -v /host/path/to/config:/config ghcr.io/moleculekayak/fertilizer:alpha`
    - This command will fail, but it should create a `config.json` in your specified config directory
4. Generate API keys for RED and OPS then add them to `config.json` in your specified config directory

## Portainer

Coming soon!

## Unraid

Coming soon!