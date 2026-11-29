# Ports "0" Means All Ports in a DigitalOcean Cloud Firewall

I asked `doctl` for an outbound rule on every port:

```bash
doctl compute firewall create --name my-fw \
  --outbound-rules "protocol:tcp,ports:all,address:0.0.0.0/0"
```

The firewall that came back showed this in its JSON:

```json
{
  "protocol": "tcp",
  "ports": "0",
  "destinations": {
    "addresses": ["0.0.0.0/0"]
  }
}
```

It looks like a bug. No real TCP or UDP traffic uses port 0, so a rule for literal port 0 would in practice block everything.

It is _not_ a bug. In the DigitalOcean API, `"0"` is the documented value for all ports. The API reference says this about the `ports` field of inbound and outbound rules:

> The ports on which traffic will be allowed specified as a string containing a single port, a range (e.g. "8000-9000"), or "0" when all ports are open for a protocol. For ICMP rules this parameter will always return "0".

So the value for all ports is:

- `"0"` in the API and in what it returns
- not `"all"`, which does not appear as a value in the API reference
- not a range like `"1-65535"`

`doctl` uses the friendlier spelling. Its help for `doctl compute firewall` says the `ports` attribute may contain "a single port, a range of ports (e.g. `8000-9000`), or `all` to allow traffic on all ports". You write `ports:all` and the firewall stores and returns `"0"`.

ICMP has no ports, so ICMP rules always show `"ports": "0"` too.

## Checking a firewall

To see the stored ports for each rule:

```bash
doctl compute firewall get <firewall-id> -o json \
  | jq '.[0] | {inbound: [.inbound_rules[] | {protocol, ports}], outbound: [.outbound_rules[] | {protocol, ports}]}'
```

A `"0"` here means all ports for that protocol.

## Resources and References

- [DigitalOcean API Reference: Firewalls](https://docs.digitalocean.com/reference/api/reference/firewalls/)
- [DigitalOcean Documentation: Cloud Firewalls API reference](https://docs.digitalocean.com/products/networking/firewalls/reference/api/)
- [DigitalOcean Documentation: doctl compute firewall](https://docs.digitalocean.com/reference/doctl/reference/compute/firewall/)
- [Multiple Firewall Rules with doctl](doctl_firewall_multiple_rules.md)
