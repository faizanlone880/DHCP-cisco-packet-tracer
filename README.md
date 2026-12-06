DHCP Network Simulation

A Cisco Packet Tracer project for exploring Dynamic Host Configuration Protocol (DHCP) in a network environment.

## Project file

- `dhcp1.pkt` — the Packet Tracer network simulation.

## About

DHCP lets clients obtain network configuration automatically from a DHCP server. Use this project to inspect the simulated network, review its DHCP configuration, and observe how clients receive their settings.

The exact topology, device models, address pool, and configuration details are defined in the `.pkt` file. Open it in Packet Tracer to review them.

## Requirements

- Cisco Packet Tracer

## Open the project

1. Download or clone this repository.
2. Open Cisco Packet Tracer.
3. Choose **File → Open**, then select `dhcp1.pkt`.
4. Inspect the topology and device configurations. Use **Simulation** mode to observe DHCP traffic, or **Realtime** mode to test client connectivity.

## Suggested checks

- Confirm that a DHCP service or server is configured and enabled.
- Set a client to obtain its IP configuration automatically.
- Renew the client lease and check that it receives an address and other network settings.
- Verify connectivity to the intended network destinations.

## Notes

This repository contains a Packet Tracer simulation, not a production DHCP configuration. Results depend on the topology and settings saved in the project.
