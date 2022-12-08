## Preparation
After each reboot of your machine run:

1. `sudo systemctl start 5gmag-rt-modem`
2. `sudo systemctl stop 5gmag-rt-modem`

Make sure that you have the latest nginx config enabled in `/etc/nginx/sites-enabled/5gmag-rt-wui`. Compare it to the config that is provided here: https://github.com/5G-MAG/rt-common-shared/blob/feature/mbms/mbms/common-config/5gmag-rt-wui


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

If you want to play the recorded content in a loop consider increasing the cache values to avoid segments with the same url being deleted immediately:

```` 
  cache: { 
    max_segments_per_stream: 30;
    max_file_age: 1200;    /* seconds */
    max_total_size: 128; /* megabyte */
  }
```` 

## FLUTE ffmpeg watchfolder with signaling server

### HLS seamless switching
Set the config file for the rt-mbms-examples project in `flute-ffmpeg\config\default.cfg` to:

````
general : {
          multicast_ip = "238.1.1.111";
          multicast_port = 40101;
          mtu = 1500;
          rate_limit = 1200000;
          watchfolder_path = <PATH_TO_YOUR_FFMPEG_OUTPUT>;
          path_to_transmit = ""
          stream_type = "hls";
          transmit_service_announcement = true;
          dash: {
              number_of_init_segments = 3;
              resend_init_in_sec = 30;
              service_announcement = "../files/bootstrap.multipart.dash";
          };
          hls: {
              service_announcement = "../files/bootstrap.multipart.hls";
              media_playlists_to_ignore_in_multicast = []
          }
          webserver_port: 3010;
}
```` 

For seamless switching to work the `watchfolder_path` needs to point to a webserver that hosts the segments.


## FLUTE ffmpeg with local SA


