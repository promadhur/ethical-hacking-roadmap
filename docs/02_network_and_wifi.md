# Phase 2: Networking and WiFi Security

Most security work becomes clearer once you can picture traffic moving between machines.

## Concepts to master

* **IP address:** The network address of a device, such as `192.168.56.10` in a lab.
* **Port:** A numbered door for a service. Web traffic commonly uses port 80 for HTTP and 443 for HTTPS.
* **DNS:** The system that turns names into IP addresses.
* **TCP and UDP:** Two transport styles. TCP checks delivery. UDP is faster and lighter.
* **HTTP and HTTPS:** HTTP sends readable web traffic. HTTPS encrypts it with TLS.
* **MAC address:** A hardware identifier used on the local network.
* **Gateway:** The device that forwards traffic beyond the local network, often your router.

## Safe lab commands

Use your own lab addresses. Replace the example address with your target VM address.

```bash
ip a
ip route
ping -c 4 127.0.0.1
ping -c 4 192.168.56.10
ss -tulpn
curl -I http://127.0.0.1
dig example.com
nslookup example.com
```

Map only your lab target:

```bash
nmap 192.168.56.10
nmap -sV 192.168.56.10
```

Read the result like a defender. Each open port is a service that must be needed, updated, and protected. Closed or filtered ports reduce exposure.

## Packet capture basics

Wireshark lets you see traffic in your lab. Capture on the lab interface, then try these display filters:

```text
dns
http
tls
tcp.port == 443
ip.addr == 192.168.56.10
```

Questions to answer from a capture:

* Which device started the conversation?
* Was DNS visible?
* Was web content readable, or protected by TLS?
* Which ports and protocols appeared?
* Did anything unexpected leave the lab network?

Capture only traffic you own or have permission to inspect.

## WiFi security checklist for your own router

* [ ] Change the default admin password.
* [ ] Use WPA3 where possible, or WPA2 with AES as a minimum.
* [ ] Use a long unique WiFi passphrase.
* [ ] Disable WPS.
* [ ] Update router firmware.
* [ ] Turn off remote management from the internet.
* [ ] Use a guest network for visitors and smart devices.
* [ ] Review connected devices and remove unknown ones.
* [ ] Back up the router configuration after hardening.

Old standards such as WEP are broken and should be treated as history, not protection. If a device forces weak settings, isolate it or replace it.

## Exercise

Draw your lab network on paper. Label the host, learning VM, target VM, IP addresses, and gateway. Then run a scan of the target VM and write one defense for each open service you find.

## Defense notes

* Encryption protects content, but metadata can still reveal patterns.
* A strong passphrase matters more than hiding the network name.
* Segmentation limits blast radius. Guests and gadgets do not need your main network.
* Firmware updates are security updates. Treat the router like a computer.
