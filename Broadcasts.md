# Broadcasts

## How it works

## Prerequisites
libevent

## Apache configuration
Apache doesn't support WebSocket properly, need to setup a proxy.

Enable proxy_wstunnel_module module then add this to your vhost:
```
ProxyPass /ws ws://127.0.0.1:8100 retry=0
ProxyPassReverse /ws ws://127.0.0.1:8100 retry=0
ProxyRequests off
ProxyTimeout 15
```
## General configuration

### Apache settings
websocket_address = "ws://localhost/ws"

### Run
`php bin/websocket_run.inc -p 8100 > /dev/null &`

