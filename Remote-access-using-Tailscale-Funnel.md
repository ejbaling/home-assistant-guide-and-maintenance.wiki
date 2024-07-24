1. Install the Tailscale add-on.
2. Go to the Log tab and authenticate using the url provided.
3. Go to the Configuration tab, enable Tailscale Funnel and Tailscale Proxy.
4. Add to configuration.yaml 
```
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 127.0.0.1
```
5. Restart the system running Home Assistant.
6. Open Tailscale admin and look for the Home Assistant machine name (e.g. machine-name)
7. Access Home Assistant using the url https://<machine-name>.<tailnet-name>

## Ensure to enable the following in Tailscale's DNS tab
* MagicDNS
* HTTPS Certificates

 