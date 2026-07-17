# TLanX

> **A modern peer-to-peer mesh VPN for secure private networking.**
>
> Connect devices directly. No VPN gateway. No port forwarding. No complicated networking.

<p align="center">
  <img src="tlanx.jpg" width="20%">
</p>

<p align="center">
  <a href="https://tlanx.com">Website</a> •
  <a href="https://tlanx.com/docs">Documentation</a> •
  <a href="https://app.aegistrace.com/">Dashboard</a>
</p>

---

## Why TLanX?

Traditional VPNs force all traffic through a central gateway.

That creates:

- ❌ Bottlenecks
- ❌ Single points of failure
- ❌ Complex firewall rules
- ❌ Poor scalability

TLanX takes a different approach.

It builds a **true peer-to-peer encrypted mesh network**, allowing devices to communicate directly whenever possible.

```
             Traditional VPN

 Laptop ───► VPN Gateway ◄─── Server
               ▲
               │
            Every packet


             TLanX Mesh

      Laptop ───────── Server
         │               │
         │               │
      NAS ───────── Desktop

      Direct encrypted connections
```

The result is:

- Lower latency
- Better throughput
- No gateway bottlenecks
- Automatic route optimization
- End-to-end encryption

---

<p align="center">
  <img src="dash.PNG" width="100%">
</p>

# Features

## 🚀 True Mesh VPN

A decentralized VPN where every node can communicate directly.

- Direct peer-to-peer connectivity
- Zero configuration
- No exposed ports
- Automatic NAT traversal
- TUN (Layer 3)
- TAP (Layer 2)

---

## ⚡ Intelligent Connectivity

TLanX always chooses the fastest available route.

Priority:

```
Direct P2P
      ↓
Peer Relay
      ↓
Public Relay
```

Automatic failover happens without interrupting active connections.

---

## 🔒 End-to-End Encryption

Every packet is encrypted before leaving the device.

Relay servers never have access to plaintext traffic.

Your infrastructure stays private—even when using fallback relays.

---

## 🌍 NAT Traversal

Works behind:

- Home routers
- Enterprise firewalls
- CGNAT
- Double NAT
- Cloud VMs

No port forwarding required.

---

## 🖥 Multi-Network Support

Join multiple isolated networks simultaneously.

Perfect for:

- Development
- Production
- Testing
- Customers
- Home lab

Each network includes:

- Independent IP space
- ACL
- DNS
- Routing

---

## 🛡 Access Control Lists

Fine-grained policy engine.

Allow or deny traffic based on:

- Device
- Alias
- Network
- Protocol
- Port
- Schedule

Real-time ACL updates are pushed instantly to agents.

---

## 🌐 Built-in Private DNS

Stop remembering IP addresses.

Instead:

```
db.internal
nas.office
camera-01
git.company
```

Features:

- A / AAAA records
- Automatic cache
- Reachability filtering
- No conflict with system DNS

---

## 🚦 Smart Routing

TLanX continuously evaluates connection quality.

It automatically switches paths when:

- latency increases
- packet loss appears
- peers become unreachable

No manual intervention required.

---

## 🔄 High Availability

Deploy your own relay nodes for enterprise-grade availability.

Benefits:

- Bypass CGNAT
- Server-speed throughput
- Automatic failover
- Self-healing routing

---

## 📊 Live Connection Metrics

Observe your network in real time.

Monitor:

- Throughput
- RTT
- Packet loss
- Connection path
- Relay usage
- Historical traffic

---

## 🏢 Site-to-Site Networking

Advertise an entire subnet behind one agent.

Perfect for:

- Branch offices
- Warehouses
- Data centers
- Factories
- Home networks

---

## 🧩 VLAN / Layer 2

Need more than IP routing?

TLanX also supports Layer 2 networking.

Features include:

- 802.1Q VLAN
- Access / Trunk ports
- Broadcast domains
- ARP
- MAC learning
- STP
- Storm control

---

## ⚙ Fleet Management

Manage every device from one dashboard.

- Remote restart
- Force update
- Version tracking
- OS detection
- Health monitoring

---

## 👥 Team Collaboration

Invite teammates securely.

Features:

- RBAC
- Custom roles
- Audit logs
- Sub-users
- Activity history

---

# Use Cases

### 🌍 Remote Access

Securely access office resources from anywhere.

---

### 🏢 Enterprise Networking

Build one private network across:

- Multiple offices
- Multiple clouds
- Remote workers

---

### 🎮 Gaming LAN

Create virtual LAN parties with ultra-low latency.

---

### 🏠 Home Lab

Access:

- NAS
- Home Assistant
- Jellyfin
- Proxmox
- Kubernetes
- Docker

Without exposing a single port.

---

### ☁ Multi-Cloud

Connect workloads across:

- AWS
- Azure
- Google Cloud
- Hetzner
- DigitalOcean

---

### 🧪 Development

Create disposable isolated networks for testing.

---

### 🤖 IoT

Securely connect edge devices anywhere.

---

### 🔐 Secure Server Access

Reach internal services over:

- SSH
- RDP
- HTTP
- HTTPS
- TCP
- UDP

Without opening public firewall ports.

---

# Dashboard

Everything is managed from a modern web dashboard.

Features include:

- Device management
- Network management
- ACL editor
- Private DNS
- Metrics
- Audit logs
- Fleet control
- Traffic visualization
- Routing topology

---

# Cross Platform

Native agents for:

- Windows
- Linux
- macOS

Lightweight.

Fast.

Runs as a background service.

---

# Performance

TLanX is designed for high-performance networking.

Highlights:

- Direct P2P whenever possible
- Automatic relay fallback
- Parallel route discovery
- Peer-relay optimization
- Up to **500 Mbps** through private relay nodes
- Low CPU and memory footprint

---

# Pricing

| Plan | Best For |
|-------|----------|
| Free | Individuals & Home Lab |
| Pro | Teams & SMB |
| Business | Enterprise |

Free includes:

- 5 devices
- 2 networks
- Private DNS
- ACL
- Mesh VPN

Upgrade only when you need advanced networking.

---

# Security

Security is built into the architecture.

- End-to-end encryption
- Zero Trust networking
- No exposed inbound ports
- Relay cannot inspect traffic
- Fine-grained ACL
- Audit logs
- RBAC

---

# Philosophy

TLanX is built around a simple idea:

> **Networks should be direct, private, and effortless.**

No VPN gateways.

No networking headaches.

No unnecessary complexity.

Just encrypted peer-to-peer connectivity that works.

---

# Roadmap

- [x] Mesh VPN
- [x] NAT Traversal
- [x] Peer Relay
- [x] Private DNS
- [x] ACL
- [x] Multi-Network
- [x] Site-to-Site
- [x] Port Forwarding
- [x] Live Metrics
- [x] Fleet Control
- [x] VLAN / Layer 2
- [x] Audit Logs
- [x] RBAC
- [ ] Peer-Exit
- [ ] Exploit Shield
- [ ] Android
- [ ] iOS
- [ ] Embedded Router OS
- [ ] Kubernetes Operator
- [ ] Terraform Provider

---

# Documentation

Comprehensive documentation is available at:

[https://docs.tlanx.com](https://tlanx.com/docs)

---

# License

Copyright © TLanX.

All rights reserved.
