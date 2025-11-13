# IG | Cloud Architecture Series — Series_01

**Inside Azure Virtual Network: Architecture, Security & Best Practices**  
Author: **Indramani Gupta**  
LinkedIn: https://www.linkedin.com/in/indramanigupta

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/badge/release-v1.0.0-brightgreen.svg)]()
[![Java](https://img.shields.io/badge/Java-21-blue.svg)]()
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-brightgreen.svg)]()

---

## Overview

This repository contains the materials for **Inside Azure Virtual Network**, a publication focused on Azure VNet architecture, secure network design, automation using Azure REST APIs, and enterprise-ready Java sample code (Spring Boot + Jersey).

The repo includes:
- `docs/` — Final publication PDF (`Azure_VNet_Publication_Final.pdf`) and ZIP pack.
- `assets/` — High-resolution diagrams and banners.
- `src/` — Sample Java templates demonstrating OAuth2 client credentials and ARM automation.
- `LICENSE`, `CHANGELOG.md`, `README.md`.

> ⚠️ **Security note:** The sample code contains placeholder credentials. Never commit secrets to Git. Use secret stores (Azure Key Vault, GitHub Secrets, environment variables).

---

## Quick Start

### Prerequisites
- Java 21 JDK installed
- Maven 3.8+ or Gradle 8+
- Git
- An Azure subscription and an App Registration with `Azure Service Management` permissions

### Running sample code (basic)
1. Clone the repo locally:
```bash
git clone https://github.com/<your-org>/Microsoft-Azure-Technical-Series.git
cd IG_Cloud_Architecture_Series