# Josh Gilby

I'm a network automation engineer with 30 years in enterprise and service provider networks. I build automation teams and source-of-truth-driven automation. Most recently I reconfigured about 2,000 devices for a service provider divestiture, from Nautobot, with zero downtime.

## What I'm building now

**[Fylgja](https://github.com/happypathnetworking/fylgja)** is an open-source network digital twin, where a change is rehearsed before it reaches production. It reads a proposed change from Infrahub, NetBox or Nautobot and builds that network on real Nokia SR Linux and Arista EOS images. It pushes each device the configuration the source of truth rendered, then verifies the result over gNMI. It runs on one host with containerlab or on Kubernetes with clabernetes.

- Install: `pip install "fylgja-core[server]"` (1.1.0 on PyPI, Apache 2.0)
- Demos: [fylgja-examples](https://github.com/happypathnetworking/fylgja-examples)
- Why it works the way it does: the [decision log](https://github.com/happypathnetworking/fylgja/blob/main/design/decisions.md)

## What I work with

Python, Nornir, Netmiko, NAPALM, Jinja2, Ansible, gNMI · Nautobot, NetBox, Infrahub · containerlab, Kubernetes · Azure and AWS · Cisco, Arista, Juniper, Nokia, Aruba, F5

## Get in touch

[LinkedIn](https://www.linkedin.com/in/josh-gilby-automator) · [Happy Path Networking](https://github.com/happypathnetworking)
