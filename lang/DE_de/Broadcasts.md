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

Be aware that wstunnel mod isn't available yet in most distribution as a stable package.
You can also temporary open the binding port (8100 here) to internet access and use it directly, but it will not pass most http proxy.
## General configuration
See http://socketo.me/docs/deploy#serverconfiguration

### Ampache settings
websocket_address = "ws://localhost/ws"

### Run
`php bin/websocket_run.inc -p 8100 > /dev/null &`

