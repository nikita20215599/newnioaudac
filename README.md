# Audac NIO240 Q-SYS Plugin

This plugin controls the Audac NIO240 via TCP/IP.

## Features
- Control Input and Output Mute and Gain.
- Stereo Pairing for Inputs and Outputs (Links 1-2, 3-4).
- Runtime configuration of IP Address and Port.
- Pins exposed for external control in Q-SYS Design.
- Custom Layout inspired by Audac Touch.

## Usage
1. Load the `AudacNIO.qplug` into Q-SYS Designer (Documents/QSC/Q-SYS Designer/Plugins).
2. Drag the plugin into your design.
3. Set the IP Address and Port of your NIO240 device.
4. Toggle "Connect".
5. Use the controls to manage audio.

## Logos
The plugin layout includes placeholders for "AUDAC" and "User Logo". Since image files cannot be embedded directly without base64 encoding, text labels are used. To add actual images:
1. Open the plugin in Lua editor or edit the XML.
2. Replace the `<Label>AUDAC</Label>` with a `<Graphic>` control containing your base64 encoded image or use a UCI image resource.
