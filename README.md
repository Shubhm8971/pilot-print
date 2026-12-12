# 🖨️ PrintPilot

An end-to-end **smart print queue and print-shop management system** connecting a native **Kotlin Android application** (`app-main`) with a live **TypeScript web dashboard** (`print-pilot`) for print shop operators.

> Built with **Kotlin (69.2%)** & **TypeScript (30.1%)** · Automated CI/CD via **GitHub Actions** · Deployed with **Docker, Nginx & Render**

---

## 🚀 Key Features

- 📱 **Native Android Client (`app-main/`)** – Built in Kotlin for users to submit documents and track print jobs seamlessly.
- 🖥️ **Live Shop Operator Dashboard (`print-pilot/`)** – Independently deployable TypeScript web interface connected to a real-time print queue for shop-side job management.
- ⚙️ **Automated CI/CD Pipeline (`.github/workflows/`)** – Configured GitHub Actions workflow with automated debug keystore generation and build checks.
- 🐳 **Containerized & Cloud-Ready** – Production-ready `Dockerfile`, `nginx.conf`, and `render.yaml` for streamlined static and container deployments on Render.

---

## 🧩 Tech Stack

| Component | Technologies |
| :--- | :--- |
| **Mobile Client** | `Kotlin` · `Android SDK` (`app-main/`) |
| **Shop Web Dashboard** | `TypeScript` · `HTML5` · `CSS3` (`print-pilot/`) |
| **CI/CD & DevOps** | `GitHub Actions` · `Docker` · `Nginx` · `Render` |

---

## 📂 Repository Structure

```text
pilot-print/
├── app-main/                  # Native Kotlin Android application
├── print-pilot/               # Independently deployable TypeScript shop dashboard
├── .github/workflows/         # GitHub Actions CI/CD & debug keystore automation
├── Dockerfile                 # Multi-stage container configuration
├── nginx.conf                 # Nginx web server & routing rules
└── render.yaml                # Render deployment blueprint
