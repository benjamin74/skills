---
name: rayobyte-proxy
description: Use when sending HTTP requests through Rayobyte residential proxies (scraping, geo-targeted or rotating IPs), or debugging a Rayobyte connection. Trigger on "Rayobyte", "residential proxy", "rotating IP", "use proxy".
---

# Rayobyte residential proxies

- Credentials: env variables `RAYOBYTE_USER` and `RAYOBYTE_PASS` (already set; never print or hardcode them).
- Gateway: `us-east.gw.rayobyte.com:8000`. It does not determine the exit country.
- Options are appended to the **password**, never the username: `-country-FR` (exit country), `-session-abc123-duration-10` (keep the same IP for 10 min; id is 1-16 letters/digits). Without a session, each request gets a new IP.
- Use a timeout of at least 60 s. Retry 2-3 times with backoff on `504/552/554/557` or a dropped connection. Do not retry `400/407/451/551/556` (`407`: check the account balance first, then the credentials; `551`: no IP matches the targeting).

## Check first: outbound port 8000 must be open

The machine making the calls must allow **outbound TCP 8000**, otherwise nothing works:

```bash
timeout 5 bash -c '</dev/tcp/us-east.gw.rayobyte.com/8000' && echo "OK" || echo "BLOCKED"
```

If blocked, ask the operator to open it in the firewall (with CSF: add `8000` to `TCP_OUT` in `/etc/csf/csf.conf`, then `csf -r`, as root).

## Sample calls

```bash
# Prints the exit IP
curl -m 60 -x "http://us-east.gw.rayobyte.com:8000" -U "$RAYOBYTE_USER:$RAYOBYTE_PASS-country-FR" https://api.ipify.org
```

```php
$user = $_ENV['RAYOBYTE_USER'] ?? getenv('RAYOBYTE_USER');
$pass = $_ENV['RAYOBYTE_PASS'] ?? getenv('RAYOBYTE_PASS');

$ch = curl_init('https://api.ipify.org');
curl_setopt_array($ch, [
    CURLOPT_PROXY => 'us-east.gw.rayobyte.com:8000',
    CURLOPT_PROXYTYPE => CURLPROXY_HTTP,
    CURLOPT_PROXYUSERPWD => "{$user}:{$pass}-country-FR",
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_TIMEOUT => 65,
]);
$body = curl_exec($ch); // false on failure: see curl_error($ch)
$proxyStatus = curl_getinfo($ch, CURLINFO_HTTP_CONNECTCODE); // proxy's own code on https:// URLs (407, 551...)
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE); // target's code
```
