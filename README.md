# PipeWire 128 Buffer Config

Forces PipeWire to use a fixed 128-sample quantum (buffer size) for lower audio latency.

## Installation
Copy `99-force-128.conf` to `/etc/pipewire/pipewire.conf.d/` and restart PipeWire:
`systemctl --user restart pipewire pipewire-pulse` to check status `pw-top`
