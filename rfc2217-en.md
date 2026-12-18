# RFC 2217 serial forwarding

[简体中文](https://github.com/XiaoPb/janus/wiki/rfc2217)

## Open and use

On the TCP connection page, choose an RFC 2217 client or server. For a client, enter the remote endpoint and serial settings, then verify them in the status bar. For a server, pick a local serial port and find the actual listener port in the list.

## Things to know

The server forwards a real serial port to one client, with no virtual COM device or interactive server tab. RFC 2217 has no encryption or authentication; use a trusted network or VPN.

![RFC 2217 screen](https://raw.githubusercontent.com/wiki/XiaoPb/janus/images/rfc2217.jpg)
