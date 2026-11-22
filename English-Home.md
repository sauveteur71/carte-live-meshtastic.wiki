# Live map Meshtastic / MeshCore

Real-time map, monitoring and **remote administration** of a [Meshtastic](https://meshtastic.org) and [MeshCore](https://meshcore.co.uk) network, regional or local. Born for a network in Haute-Loire (France), it can be installed for any area.

![The live map: Meshtastic and MeshCore nodes, measured links](https://raw.githubusercontent.com/sauveteur71/carte-live-meshtastic/main/docs/captures/en-carte.jpg)

## Where to start
1. [[Installation|English-Installation]]: Docker, `.env`, setup wizard.
2. [[Connect the network|English-Brancher le réseau]]: MQTT broker, channels.
3. [[Connect a node|English-Connecter un module]]: Bluetooth, USB or IP address, and the [[agent|English-Agent Gaulix]].
4. Discover [[the map|English-La carte]].

📸 **[[Screenshots|English-Aperçu-en-images]]**: the main screens in 18 pictures.

## Using the map
- [[The map|English-La carte]]: nodes, links, layers, message route, replay.
- [[Messages|English-Messages]]: sending, acks, unread, sounds, alerts.
- [[Coverage and sites|English-Couverture et sites]]: IGN terrain, high points, coverage plan, “what if…” simulation.
- [[Topology and simulation|English-Topologie et simulation]]: link graph, breaking points, packet propagation.
- [[Traffic control|English-Contrôle du trafic]]: overly chatty nodes, MQTT re-injection.

## Administration
- [[Remote programming|English-Programmation à distance]]: Meshtastic settings over LoRa, targeted read, templates, favorites, firmware 2.8.
- [[Reports|English-Signalements]]: flooded road, fallen tree… placed on the map and sent over LoRa (Meshtastic waypoint compatible with Bipper / GerMaCrise, MeshCore message).
- [[Growing the network|English-Faire-grandir-le-réseau]]: spot nodes set to another preset and invite them, public “Join the network” page with channel QR, rules and relays.
- [[Teams|English-Équipes]]: encrypted channel per team, added or removed remotely on responders' nodes, new key, command-line equivalent.
- [[MeshCore|English-MeshCore]]: companion, repeaters, traces, regions, MQTT republishing.
- [[Accounts and security|English-Comptes et sécurité]]: roles, area managers, two-factor authentication, log.
- [[PostgreSQL archive|English-Archive PostgreSQL]]: full history, retention, maximum size.
- [[Home automation and monitoring|English-Domotique-et-supervision]]: Home Assistant, Node-RED (including sending a LoRa message), Prometheus / Grafana to watch the relays, Wi-Fi nodes found by mDNS.
- [[Amateur radio, APRS, ATAK|English-Radioamateurs-APRS-ATAK]]: LoRa APRS stations, licensed-mode nodes, KML export for ATAK, cable loss calculator, relay register (search, departments, bulk permissions), nodes of a department.
- [[Rivers and flood alerts|English-Rivières-et-alerte-crue]]: water levels from public gauging stations (Hub'Eau, like Vigicrues), fast-rise and threshold alerts.
- [[LoRaWAN sensors|English-Capteurs-LoRaWAN]]: sensors of a The Things Network or ChirpStack application (level, weather, rain…), curves and threshold alerts.
- [[Versions and compatibility|English-Versions et compatibilité]]: supported firmware, Meshtastic 2.8.

## Help

![Help opens inside the map](https://raw.githubusercontent.com/sauveteur71/carte-live-meshtastic/main/docs/captures/en-aide.jpg)

- [[Troubleshooting|English-Dépannage]]: the most common problems and their solution.
- [Latest version](https://github.com/sauveteur71/carte-live-meshtastic/releases/latest) · [Report a problem](https://github.com/sauveteur71/carte-live-meshtastic/issues)

---
*Live map created by F4GLD · [♥ Support the project](https://www.helloasso.com/associations/radioclub-du-velay/formulaires/2) (Radio-club du Velay)*
