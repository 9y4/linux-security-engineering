# Day 04 — Linux Network Troubleshooting

I tested network connectivity, DNS resolution, and HTTPS communication, then diagnosed a simulated DNS failure.

## 01. Network Configuration

```bash
ip -br addr
ip route
ss -lnt
```

I verified the active interface, default gateway, and listening TCP sockets.

![Network](evidence/Lab_day4.png)

## 02. Connectivity & DNS

```bash
ping -c 4 1.1.1.1
dig example.com +short
ping -c 4 example.com
```

Both connectivity tests completed with zero packet loss, and DNS resolution succeeded.

![Connectivity](evidence/Lab_day4_2.png)

## 03. HTTP, HTTPS & TLS

```bash
curl -I http://example.com
curl -I https://example.com

openssl s_client -connect example.com:443 \
-servername example.com </dev/null 2>/dev/null |
openssl x509 -noout -subject -issuer -dates
```

| Check | Result |
|---|---|
| HTTP | 200 OK |
| HTTPS | HTTP/2 200 |
| Certificate | example.com |
| Expiration | February 22, 2027 |

![TLS](evidence/Lab_day4_3.png)

## 04. Troubleshooting

```bash
ping -c 2 1.1.1.1
dig example.invalid
curl -I https://example.invalid
```

Direct IP connectivity succeeded, but DNS returned `NXDOMAIN` and curl reported error 6.

**Root cause:** The requested domain intentionally does not exist.

![Troubleshooting](evidence/Lab_day4_4.png)

## Takeaway

Testing connectivity and DNS independently helped isolate the failure before investigating higher network layers.
