# OpenFlight Radar Workbench

Startup script used:

scripts/start-kiosk.sh --debug \
  --radar-port /dev/ttyAMA0 \
  --ops-baud 230400 \
  --trigger sound \
  --sound-pre-trigger 10 \
  --iwr6843 \
  --iwr6843-self-trigger \
  --iwr6843-self-trigger-snr 7 \
  --iwr6843-tee-m 1.9 \
  --iwr6843-net-m 10 \
  --iwr6843-self-trigger-offset-m 0.35 \
  --iwr6843-ball-height-m 0.040 \
  --iwr6843-flight net \
  --iwr6843-radar-height-m 0.050 \
  --iwr6843-port /dev/ttyUSB0 \
  --iwr6843-config config/iwr6843_l3dump_wide_24f2ms_53bin_iq16_window_hann.cfg \
  --camera-capture \
  --camera-capture-width 320 \
  --camera-capture-height 200 \
  --camera-capture-fps 450 \
  --camera-capture-pre-ms 150 \
  --camera-capture-post-ms 100 \
  --battery geekworm \

Measured 1.9 m from the radar front to the area of the range mat that I was hitting at the beginning of the session, did not remeasure throughout the session. I did change both the trigger SNR value and the self-trigger-offset-m value throughout the session, and that was mainly to try to limit the amount of false triggers from backswings.
  --session-location range

