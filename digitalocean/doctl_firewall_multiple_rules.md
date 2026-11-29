# Multiple Firewall Rules with doctl

When you create a DigitalOcean Cloud Firewall with `doctl`, you can pass `--inbound-rules` and `--outbound-rules`. It is tempting to repeat the flag once per rule, but that does _not_ add up the rules.

Each repetition silently overwrites the previous one, so only the last rule survives. There is no error and no warning.

This applies to both `doctl compute firewall create` and `doctl compute firewall add-rules`.

## Wrong: repeating the flag

```bash
# Only the icmp rule survives, the three tcp rules are silently dropped
doctl compute firewall create --name my-fw \
  --inbound-rules "protocol:tcp,ports:22,address:0.0.0.0/0" \
  --inbound-rules "protocol:tcp,ports:80,address:0.0.0.0/0" \
  --inbound-rules "protocol:tcp,ports:443,address:0.0.0.0/0" \
  --inbound-rules "protocol:icmp,address:0.0.0.0/0"
```

## Right: one quoted string, rules separated by spaces

Within a rule, the key-value pairs are separated by commas. Between rules, use a space, and keep all the rules in _one_ quoted string:

```bash
# All four rules survive
doctl compute firewall create --name my-fw \
  --inbound-rules "protocol:tcp,ports:22,address:0.0.0.0/0 protocol:tcp,ports:80,address:0.0.0.0/0 protocol:tcp,ports:443,address:0.0.0.0/0 protocol:icmp,address:0.0.0.0/0"
```

The same goes for `--outbound-rules`.

## A safe way to build a firewall: create, review, then attach

I only caught this because I built the firewall in stages. I recommend it for any firewall change made from the command line:

1. **Create the firewall without attaching it to anything.** Leave out `--droplet-ids` and `--tag-names`, so a mistake cannot lock you out of a live droplet:

   ```bash
   doctl compute firewall create --name my-fw \
     --inbound-rules "protocol:tcp,ports:22,address:0.0.0.0/0 protocol:icmp,address:0.0.0.0/0" \
     --outbound-rules "protocol:tcp,ports:all,address:0.0.0.0/0 protocol:udp,ports:all,address:0.0.0.0/0"
   ```

2. **Review the rules as JSON.** The default `text` output is a table, which can truncate or wrap in a way that hides a missing rule. `-o json` is unambiguous:

   ```bash
   doctl compute firewall get <firewall-id> -o json | jq '.[0] | {inbound_rules, outbound_rules}'
   ```

   Count the rules and check each one against what you meant to create.

3. **Attach it** only when the rules are right:

   ```bash
   doctl compute firewall add-droplets <firewall-id> --droplet-ids <droplet-id>
   ```

   Or by tag, with `doctl compute firewall add-tags <firewall-id> --tag-names <tag>`.

In the JSON output, a rule for all ports shows `"ports": "0"`, not `all`. That is expected, see [Ports "0" means all ports](cloud_firewall_ports_zero.md).

## Resources and References

- [DigitalOcean Documentation: doctl compute firewall create](https://docs.digitalocean.com/reference/doctl/reference/compute/firewall/create/)
- [DigitalOcean Documentation: doctl compute firewall add-rules](https://docs.digitalocean.com/reference/doctl/reference/compute/firewall/add-rules/)
- [DigitalOcean Documentation: Cloud Firewalls](https://docs.digitalocean.com/products/networking/firewalls/)
- [Use doctl](use_doctl.md)
- [Ports "0" means all ports in a DigitalOcean Cloud Firewall](cloud_firewall_ports_zero.md)
