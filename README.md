# 🚀 Production Monitoring & Alerting Platform

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Alertmanager](https://img.shields.io/badge/Alertmanager-Alerting-orange?style=for-the-badge)
![Node%20Exporter](https://img.shields.io/badge/Node%20Exporter-Monitoring-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

An end-to-end monitoring and alerting solution built using **Jenkins, Prometheus, Grafana, Alertmanager, and Node Exporter** running on Docker.

This project demonstrates real-world infrastructure and application monitoring by collecting metrics, visualizing dashboards, configuring alert rules, and sending email notifications for critical events.

---

## 📌 Project Overview

This project simulates a production monitoring environment where:

- Jenkins exposes application metrics.
- Node Exporter collects Linux server metrics.
- Prometheus scrapes and stores metrics.
- Grafana visualizes infrastructure and application health.
- Alertmanager sends email notifications for critical alerts.

The project follows production monitoring best practices and demonstrates proactive monitoring, incident detection, and alerting.

## 🛠️ Technology Stack

| Category | Tools |
|----------|-------|
| CI/CD | Jenkins |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Alerting | Alertmanager |
| System Metrics | Node Exporter |
| Containerization | Docker |
| Operating System | Ubuntu (WSL) |


## ✨ Features

### Infrastructure Monitoring

- CPU Utilization Monitoring
- Memory Utilization Monitoring
- Disk Space Monitoring
- Linux Server Metrics

### Jenkins Monitoring

- Jenkins Health Monitoring
- JVM Metrics
- Application Metrics

### Alerting

- High CPU Usage Alert
- High Memory Usage Alert
- Low Disk Space Alert
- Jenkins Down Alert
- Email Notifications

### Dashboards

- Grafana Node Exporter Dashboard
- Grafana Jenkins Dashboard


## 🏗️ Architecture

```text
                        +----------------------+
                        |       Jenkins        |
                        |  Application Metrics |
                        +----------+-----------+
                                   |
                                   |
                     /prometheus Metrics Endpoint
                                   |
                                   ▼
+----------------+      +----------------------+      +----------------------+
| Node Exporter  |----->|      Prometheus      |----->|    Alertmanager      |
| Linux Metrics  |      |  Metrics Collection  |      |  Email Notifications |
+----------------+      +----------+-----------+      +----------+-----------+
                                   |
                                   |
                            PromQL Queries
                                   |
                                   ▼
                          +----------------------+
                          |       Grafana        |
                          | Dashboards & Alerts  |
                          +----------------------+
```

## 📂 Project Structure

```text
production-monitoring-platform/
│
├── docker/
│   └── docker-compose.yml
│
├── prometheus/
│   ├── prometheus.yml
│   └── alert_rules.yml
│
├── alertmanager/
│   └── alertmanager.yml
│
├── grafana/
│
├── jenkins/
│   └── Jenkinsfile
│
├── screenshots/
│
└── README.md
```

## 💡 Skills Demonstrated

- Prometheus Configuration
- Grafana Dashboard Creation
- Alert Rule Configuration
- Alertmanager Integration
- Email Notification Setup
- Jenkins Monitoring
- Linux Monitoring
- Docker Container Management
- PromQL Query Writing
- Incident Monitoring
- Infrastructure Monitoring
- Production Support Concepts


## ⚙️ Installation

### Prerequisites

- Docker
- Docker Compose
- Git
- Ubuntu / Linux (or WSL)

### Clone the Repository

```bash
git clone https://github.com/ajaywaghmare24/production-monitoring-platform.git
cd production-monitoring-platform
```

### Create Docker Network

```bash
docker network create monitoring
```

### Start the Services

```bash
docker compose up -d
```

### Verify Running Containers

```bash
docker ps
```

### Access the Applications

| Application | URL |
|-------------|-----|
| Jenkins | http://localhost:8080 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Alertmanager | http://localhost:9093 |


## 🚨 Alert Rules Configured

The following alert rules have been configured in Prometheus:

- High CPU Usage
- High Memory Usage
- Low Disk Space
- Jenkins Down

Notifications are delivered through Alertmanager via email.


## 📊 Grafana Dashboards

The project includes dashboards for:

- Node Exporter Dashboard
- Jenkins Dashboard

These dashboards provide real-time visibility into:

- CPU Utilization
- Memory Usage
- Disk Usage
- JVM Metrics
- Jenkins Health

## 📸 Screenshots

### Grafana - Node Exporter Dashboard

![Node Exporter Dashboard](screenshots/grafana-node-dashboard.png)

---

### Grafana - Jenkins Dashboard

![Jenkins Dashboard](screenshots/grafana-jenkins-dashboard.png)

---

### Prometheus Targets

![Prometheus Targets](screenshots/prometheus-targets.png)

---

### Alertmanager

![Alertmanager](screenshots/alertmanager-ui.png)

---

### Jenkins Pipeline

![Jenkins Pipeline](screenshots/jenkins-pipeline-success.png)

---

### Email Alert

![Email Alert](screenshots/email-alert.png)



## 🔧 Troubleshooting

### Jenkins Target Showing DOWN

- Verify Jenkins is running.
- Ensure the Prometheus Metrics Plugin is installed.
- Check that `/prometheus` is accessible.
- Verify Prometheus scrape configuration.

### Prometheus Cannot Scrape Metrics

- Confirm all containers are connected to the `monitoring` Docker network.
- Verify `prometheus.yml` configuration.
- Reload Prometheus after configuration changes.

### Grafana Email Alerts Not Working

- Verify SMTP configuration.
- Test the Email Contact Point.
- Ensure Notification Policies are configured correctly.

### Alertmanager Email Issues

- Verify Gmail App Password.
- Check `alertmanager.yml`.
- Review Alertmanager logs for SMTP errors.


## 🚀 Future Enhancements

- Integrate Slack and Microsoft Teams notifications.
- Monitor Kubernetes clusters.
- Add Blackbox Exporter for endpoint monitoring.
- Configure SSL/TLS monitoring.
- Add custom application metrics.
- Integrate Loki for centralized log management.


## 📌 Conclusion

This project demonstrates a production-style monitoring and alerting platform using Prometheus, Grafana, Alertmanager, Jenkins, and Node Exporter.

It showcases infrastructure monitoring, application monitoring, proactive alerting, and visualization, following common DevOps and SRE practices.
