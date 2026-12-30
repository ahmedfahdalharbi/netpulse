# NetPulse 📡

> Network monitoring lab built with **Docker**, **Zabbix**, **PostgreSQL** and **Power BI**.

![Status](https://img.shields.io/badge/status-in%20progress-yellow) ![License](https://img.shields.io/badge/license-MIT-blue) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white) ![Zabbix](https://img.shields.io/badge/Zabbix-monitoring-D40000) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-DB-4169E1?logo=postgresql&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-dashboards-F2C811?logo=powerbi&logoColor=black)

## 🎯 Goal
A hands-on lab to monitor a small network end to end: collect device health and traffic with Zabbix (SNMP), store it in PostgreSQL, and turn it into clear Power BI dashboards for IT support and network teams.

## 🧱 Stack
| Layer | Tool |
|---|---|
| Containers | Docker / Docker Compose |
| Monitoring | Zabbix Server + Web UI |
| Data collection | SNMP, Zabbix Agent |
| Database | PostgreSQL |
| Reporting | Power BI |

## 🗺️ Architecture (planned)
```
[Router / Switch / Servers] --SNMP/Agent--> [Zabbix Server] --> [PostgreSQL] --> [Power BI Dashboard]
                                                 |
                                          [Zabbix Web UI]
```

## 📁 Planned structure
```
netpulse/
├── docker/        # docker-compose.yml and env templates
├── zabbix/        # templates, hosts, triggers
├── database/      # SQL views for reporting
├── powerbi/       # .pbix dashboard and screenshots
└── docs/          # setup guide and architecture
```

## ✅ Roadmap
- [ ] Docker Compose: Zabbix server + web + PostgreSQL
- [ ] Add network devices via SNMP
- [ ] Triggers and alerts (device down, high CPU, high bandwidth)
- [ ] PostgreSQL → Power BI monitoring dashboard
- [ ] Documentation: architecture diagram, setup guide, screenshots

Track progress on the [project board](https://github.com/users/ahmedfahdalharbi/projects/1) and in [Issues](https://github.com/ahmedfahdalharbi/netpulse/issues).

## 👥 Team
- **Ahmed Al-Harbi** – [@ahmedfahdalharbi](https://github.com/ahmedfahdalharbi)
- **Naif** – [@naif-hawthan](https://github.com/naif-hawthan)

## 🤝 Contributing
1. Pick an open issue from the board.
2. Create a branch: `feature/<short-name>`.
3. Open a pull request to `main` and ask the other member to review.

## 📄 License
MIT – see [LICENSE](LICENSE).
