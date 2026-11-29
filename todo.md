# To do for PiCompose-Package-Core

Open points and work that was postponed. Remove an entry in the change that settles it.

1. **Test on Raspberry Pi OS Trixie:** Install the package on a Raspberry Pi OS Trixie system with the Docker repository, start `picompose.service`, check the compose projects, the hostname service and the PipeWire configuration (the configuration files are installed before the PipeWire packages, check that PipeWire picks them up). Nothing was tested on hardware.
2. **Test the recording rule of Linux-Voice-Assistant on a device:** `/etc/pipewire/pipewire-pulse.conf.d/linux-voice-assistant.conf` matches `application.name = "linux_voice_assistant"`. Check with `pactl list source-outputs` that the recording of Linux-Voice-Assistant has this name and `node.dont-reconnect = "true"`, then unplug the USB microphone and check that the recording is not moved to another source (`pactl list source-outputs`, WirePlumber log "dont-reconnect, not moving") and that Linux-Voice-Assistant exits through its microphone watchdog (linux-voice-assistant pull request 672) and is restarted. Not tested on hardware.
