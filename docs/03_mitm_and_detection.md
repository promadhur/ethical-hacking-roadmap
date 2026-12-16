# Phase 3: MITM Concepts and Detection

MITM means man in the middle. An attacker secretly sits between two parties and reads or changes traffic. Your job in this phase is to understand the risk and learn detection and prevention.

## How the risk works at a concept level

On a local network, devices use ARP to map IP addresses to MAC addresses. If false ARP information is accepted, traffic can be redirected through the wrong device. Similar redirection ideas exist with rogue access points, DNS tampering, and fake captive portals.

The key lesson is trust. Devices and people must verify who they are talking to.

## Warning signs checklist

* [ ] A browser shows a certificate warning for a familiar site.
* [ ] A known WiFi name appears twice with different behaviour.
* [ ] A captive portal asks for unusual credentials or payment details.
* [ ] The gateway MAC address changes without a network change you made.
* [ ] Banking or mail apps suddenly demand fresh login on public WiFi.
* [ ] DNS answers point a familiar name to an unexpected address.

## Safe lab observation

Inside your isolated lab, inspect your own ARP table and gateway details:

```bash
ip neigh
arp -a
ip route
```

Take a baseline note when the lab is healthy. Later, compare the gateway IP and MAC pairing with your baseline. Detection starts with knowing normal.

In Wireshark, review ARP traffic in your lab capture:

```text
arp
```

Ask simple questions. Who is asking? Who is answering? Do answers match your baseline? Is one device claiming many addresses?

## Prevention checklist

* [ ] Use HTTPS everywhere and respect certificate warnings.
* [ ] Keep browsers and operating systems updated.
* [ ] Use a trusted VPN on untrusted networks where appropriate.
* [ ] Prefer mobile data for sensitive tasks on unknown WiFi.
* [ ] Enable multifactor authentication on important accounts.
* [ ] Use WPA3 or WPA2 AES on your own WiFi.
* [ ] Segment guest and smart devices away from work devices.
* [ ] For organisations, consider dynamic ARP inspection and port security on managed switches.

## Exercise

Write a short incident note for a pretend case: a user on cafe WiFi sees a certificate warning for their mail provider. List what the user should do now, what they should never do, and what evidence a support team should collect.

## Defense notes

TLS is the main shield. It encrypts traffic and helps verify the server identity. Certificate warnings are not decoration. When identity cannot be verified, stop and switch to a trusted network.
