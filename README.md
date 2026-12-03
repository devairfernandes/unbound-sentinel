# 🛡️ Sentinel DNS — Carrier-Grade Recursive DNS & DNS Firewall Appliance

<div align="center">

<a href="https://sentineldns.net">
  <img src="./assets/hero-noc.svg" alt="Sentinel DNS — Carrier-Grade Recursive DNS" width="100%" />
</a>

<br/>

[![Website](https://img.shields.io/badge/Site%20Oficial-sentineldns.net-38bdf8?style=for-the-badge&logo=globe&logoColor=white)](https://sentineldns.net)
[![Live Network](https://img.shields.io/badge/Rede%20Global-18%20PoPs%20Anycast-10b981?style=for-the-badge&logo=cloudflare&logoColor=white)](https://sentineldns.net/rede)
[![Rocky Linux](https://img.shields.io/badge/Rocky%20Linux-9.7%20%7C%2010.2-10b981?style=for-the-badge&logo=rockylinux&logoColor=white)](https://sentineldns.net/download)
[![Performance](https://img.shields.io/badge/Throughput-50.200%2B%20QPS-38bdf8?style=for-the-badge)](https://sentineldns.net/benchmarks)
[![DNSSEC](https://img.shields.io/badge/DNSSEC%20%7C%20DoH%20%7C%20DoT-Ativo-818cf8?style=for-the-badge)](https://sentineldns.net/seguranca)

**DNS Recursivo de Alta Performance, DNS Firewall (RPZ) e Threat Intelligence para Provedores de Internet (ISPs), Operadoras e Datacenters.**

*Carrier-Grade Recursive DNS Appliance with Threat Intelligence, Anycast BGP, RPZ, DoH/DoT, and automated ANATEL compliance.*

[📥 Baixar ISO Oficial](https://sentineldns.net/download) • [📖 Documentação](https://sentineldns.net/docs) • [🌐 Mapa da Rede](https://sentineldns.net/rede) • [📊 Benchmarks](https://sentineldns.net/benchmarks) • [💰 Planos](https://sentineldns.net/precos)

</div>

---

## 🎯 Sobre o Sentinel DNS

O **Sentinel DNS** é um appliance completo de **DNS Recursivo e DNS Firewall** baseado em **Rocky Linux (9.7 LTS e 10.2)**, distribuído como uma **ISO autoinstalável** pronta para produção em menos de 5 minutos — disponível nas edições **Brasil (PT-BR)** e **Global Edition (EN / PT / ES)**.

Projetado especificamente para **Provedores de Internet (ISPs)**, ASNs e datacenters que exigem:

- ⚡ **Alta Performance Comprovada:** `50.200+ QPS` sustentados com latência sub-milissegundo (`< 2.4ms` média Anycast) e motor **Unbound + Valkey/Redis**.
- 🛡️ **DNS Firewall & Cyber Threat Intelligence (CTI):** Bloqueio em tempo real de malware, phishing, C2 e domínios DGA via feeds RPZ sincronizados automaticamente.
- ⚖️ **Conformidade Judicial (AnaBlock / ANATEL):** Automação nativa de bloqueios judiciais e regulatórios sem edição manual de zonas ou downtime.
- 🌍 **Anycast BGP & Resiliência:** Arquitetura preparada para IX.br, failover BGP automático, **RFC 7706 (Hyperlocal Root)** e **RFC 8767 (Serve-Expired)**.
- 🎛️ **Painel NOC Profissional:** Telemetria em tempo real, Globo 3D de ameaças, **Controle Visual de Rate Limiting (RRL)**, **Backup & Restauração 1-clique**, **Ping Master**, **Geoblocking** e **Atualizações OTA** pelo painel.

---

## 🧠 Arquitetura Carrier-Grade

```mermaid
flowchart LR
    ISP["🌐 Assinantes ISP / ASN"] --> RRL["🛡️ Firewall & RRL Guard"]
    RRL --> ENGINE["⚡ Unbound + Valkey L1/L2"]
    ENGINE --> RPZ["🔒 RPZ Threat Intel & AnaBlock ANATEL"]
    RPZ --> ROOT["🌍 Hyperlocal Root RFC 7706 / Anycast BGP"]
    ENGINE -. Telemetria Live .-> NOC["🎛️ Painel NOC 3D & OTA"]
```

---

## 📊 Benchmarks de Desempenho (`dnsperf`)

<div align="center">
  <img src="./assets/benchmark-qps.svg" alt="Sentinel DNS 50.200 QPS Benchmark" width="100%" />
</div>


| Solução DNS | Throughput Sustentado | Ganho do Sentinel DNS |
|---|---:|---:|
| **Sentinel DNS (Unbound + Valkey)** | **50.200 QPS** | Referência |
| Unbound Puro | 38.000 QPS | **+32%** |
| BIND9 (ISC) | 15.000 QPS | **+234%** |

> Consulte a metodologia completa em [sentineldns.net/benchmarks](https://sentineldns.net/benchmarks).

---

## 📸 Interface NOC

<table align="center">
  <tr>
    <th align="center">Dashboard NOC &amp; Telemetria</th>
    <th align="center">Visão Global &amp; Ameaças em Tempo Real</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/devairfernandes/dns.sentineldns/main/screen1-real.png" alt="Dashboard NOC Sentinel DNS" width="100%" />
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/devairfernandes/dns.sentineldns/main/screen2-real.png" alt="Visão Global de Ameaças Sentinel DNS" width="100%" />
    </td>
  </tr>
</table>

---

## 🧩 Principais Recursos do Appliance

### 🚀 Deploy & Operação
- **ISO Autoinstalável (Kickstart Unattended):** Instalação 100% offline e automatizada em Bare Metal, Proxmox, VMware ou KVM em menos de 5 minutos.
- **Auto-Tuning Dinâmico de Hardware:** Ajusta automaticamente buffers UDP do kernel (`rmem_max`/`wmem_max`), slabs de cache em potência de 2 e limites de memória conforme CPU/RAM da máquina.
- **Atualizações OTA pelo Painel:** Atualize seu appliance com 1 clique preservando automaticamente configurações, regras locais, usuários e licença.
- **Backup & Restauração 1-Clique:** Exporte e restaure a configuração completa do appliance em JSON direto pela interface web.

### 🔒 Segurança & Governança
- **DNSSEC** validado de fábrica + **DoH / DoT**.
- **Controle Visual de Rate Limiting (RRL):** Proteção contra amplificação e abuso DNS configurável visualmente.
- **AnaBlock (ANATEL):** Sincronização automática de ordens judiciais e listas regulatórias.
- **Geoblocking por País (`ipset` + `iptables`)** e **Firewall/ACL** integrado.
- **Auditoria & Compliance (LGPD)** e autenticação **2FA (TOTP)**.

---

## 📋 Requisitos de Hardware Recomendados

| Porte do Provedor | Assinantes / Clientes | CPU | RAM | Armazenamento |
|---|---:|---|---|---|
| Pequeno | até 5.000 | 2–4 vCPUs | 4 GB | 30 GB SSD |
| Médio | 5.000 – 20.000 | 4–8 Cores | 8–16 GB | 60 GB NVMe |
| Grande / Carrier | 20.000+ | 16+ Cores | 32+ GB | 120 GB NVMe |

---

## ⚡ Início Rápido

```bash
# 1. Baixe a ISO oficial no portal
# https://sentineldns.net/download

# 2. Grave em pendrive bootável ou monte diretamente no Proxmox / VMware / KVM
dd if=SentinelDNS.iso of=/dev/sdX bs=4M status=progress

# 3. Faça boot → instalação automática concluída em < 5 minutos

# 4. Acesse o painel web NOC
http://SEU_IP:3300
```

---

## 📦 Sobre este Repositório

Este repositório é o **hub oficial público** do **Sentinel DNS** para documentação, acompanhamento de versões ([CHANGELOG.md](./CHANGELOG.md)), otimizações de kernel de referência ([sentinel-optimizations.conf](./sentinel-optimizations.conf)), política de segurança ([SECURITY.md](./SECURITY.md)) e feedback da comunidade de ISPs (Issues).

> O núcleo binário do appliance e os módulos comerciais são distribuídos exclusivamente através das **ISOs oficiais** disponíveis em [sentineldns.net/download](https://sentineldns.net/download).

---

## 🔗 Links Oficiais

- 🌐 **Site Oficial:** [https://sentineldns.net](https://sentineldns.net)
- 📥 **Download da ISO:** [https://sentineldns.net/download](https://sentineldns.net/download)
- 📖 **Documentação Técnica:** [https://sentineldns.net/docs](https://sentineldns.net/docs)
- 🛰️ **Rede Global (Live):** [https://sentineldns.net/rede](https://sentineldns.net/rede)
- 💬 **Comunidade Telegram:** [https://telegram.me/sentineldns](https://telegram.me/sentineldns)
- 📧 **Contato & Suporte:** `dnssentinel@sentineldns.net`

---

<div align="center">
<sub>© 2024–2026 Sentinel DNS. Todos os direitos reservados.</sub>
</div>
