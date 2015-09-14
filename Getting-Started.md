> this is a draft of what should eventually be on our website, or at least in the surrounding documentation

## What's cjdns?
* https://www.youtube.com/watch?v=QDdwDKNWqFI

## Installing cjdns
* Arch: pacman -s cjdns
* Everyone else: git clone, etc, etc.

## Verify how well it works

* ping a well known address
  - `ping6 check.fc00.io`
* try to view hyperboria-only websites in your browser
  - debug for firefox/chrome/etc

## Installing CLI tools for cjdns

* cjdcmd-ng install

## Example use cases

* setting up cjdns with autopeering on a Local Area Network (LAN)
* connecting to peers over UDP
* configuring your device to accept inbound peers
  - what to do if you're behind Network Address Translation (NAT)

## Once it's running

* connecting to irc.fc00.io
* setting up a webserver accessible over the mesh
  - serving a nodeinfo.json record
* connecting to IPFS bootstrap nodes on the mesh
