# Narwal Z10 (Cloud) — Home Assistant integration

A personal, cloud-based Home Assistant integration for the Narwal Freo Z10,
which has no local control. It signs in to the Narwal cloud with your own
account, discovers your robot, and exposes status, the floor map, room-by-room
cleaning and automation-friendly commands.

It installs under its own name (`narwal_z10`) so it runs alongside a separate
local Narwal integration without conflict.

## Setup
1. Install via HACS as a custom repository (category: Integration), then restart.
2. Settings → Devices & services → Add integration → **Narwal Z10 (Cloud)**.
3. Enter your Narwal account email, password and region; pick your Z10.

Your credentials, product key and device id are stored only in Home Assistant,
never in this repository.

## Credits
Derived (MIT) from [nadavbaumer/narwal-ha](https://github.com/nadavbaumer/narwal-ha)
by Nadav Baumer, with protocol work from the Narwal Home Assistant community.
Licensed under the MIT License.
