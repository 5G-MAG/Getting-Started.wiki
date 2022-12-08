## Preparation
After each reboot of your machine run:

1. `sudo systemctl start 5gmag-rt-modem`
2. `sudo systemctl stop 5gmag-rt-modem`


## Playback of legacy recordings

Set the configuration in `etc/5gmag-rt-conf` to use the legacy format:

```` 
  seamless_switching: {
    enabled: false;
    truncate_cdn_playlist_segments: 3
  }
  bootstrap_format: "5gmag_legacy";
  local_service: {
    enabled: false;
    bootstrap_file: "";
    mcast_address: "238.1.1.95:40085";
    lcid: 1;
    tmgi: "00000009f165";
  }
```` 

## FLUTE ffmpeg watchfolder with signaling server

## FLUTE ffmpeg with local SA


