# 🌍 Geocitizen Project Wiki

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
  - [Frontend Dependencies](#frontend-dependencies)
  - [Backend Dependencies](#backend-dependencies)
  - [Development Environment](#development-environment)
- [Deployment Guide](#deployment-guide)
  - [Deployment Steps](#deployment-steps)
- [Known Issues and Solutions](#known-issues-and-solutions)
- [Contributing Guidelines](#contributing-guidelines)

## 🔍 Project Overview

The Geocitizen platform is an innovative social geolocation-based solution designed to facilitate communication between citizens and local authorities. It empowers communities to report and discuss local issues directly on an interactive map interface.

### Key Features:
- **Issue Reporting**: Citizens can mark locations on a map and report various issues (infrastructure problems, environmental concerns, etc.)
- **Social Interaction**: Users can comment, vote, and discuss reported issues
- **Status Tracking**: Real-time updates on the status of reported issues
- **Authentication Options**: Support for traditional email-based registration and social network authentication
- **Administrative Dashboard**: Authorities can manage and respond to citizen reports
- **Real-time Notifications**: Updates on issue status changes and discussion contributions

The platform bridges the gap between citizens and local governments, creating a transparent and efficient communication channel that promotes civic engagement and community problem-solving.

## 🏗️ System Architecture

The Geocitizen project follows a client-server architecture with the following components:

- **Frontend**: Vue.js-based single-page application (SPA)
- **Backend**: Spring-based RESTful API
- **Database Layer**: PostgreSQL for relational data and MongoDB for document storage
- **Authentication**: JWT-based authentication with OAuth2 support for social logins

## 💻 Technology Stack

### Frontend Dependencies

The frontend is built with Vue.js and uses the following key dependencies:

| Category | Package | Version | Description |
|----------|---------|---------|-------------|
| **Core** | vue | ^2.5.2 | Progressive JavaScript framework |
| | vue-router | ^3.0.1 | Official router for Vue.js |
| **UI Components** | vue-material | ^1.0.0-beta-11 | Material Design for Vue.js |
| | node-waves | ^0.7.5 | Click effect library |
| | v-tooltip | ^2.0.0-rc.25 | Tooltip solution for Vue |
| **API Communication** | axios | ^0.17.1 | Promise-based HTTP client |
| | vue-axios | ^2.0.2 | Axios integration for Vue.js |
| | vue-resource | ^1.3.5 | HTTP client for Vue.js |
| **Form Handling** | vuelidate | ^0.6.1 | Form validation library |
| **Maps** | vue2-google-maps | ^0.8.4 | Google Maps integration |
| **Internationalization** | vue-i18n | ^7.4.0 | Vue.js internationalization plugin |
| **Real-time Communication** | stompjs | ^2.3.3 | STOMP client for WebSockets |
| | @stomp/stompjs | ^4.0.0 | STOMP over WebSocket |

### Backend Dependencies

The backend is built with Spring Framework and uses the following key dependencies:

| Category | Package | Version | Description |
|----------|---------|---------|-------------|
| **Core Spring** | spring-core | 4.3.13.RELEASE | Core Spring functionality |
| | spring-web | 4.3.13.RELEASE | Web application development |
| | spring-webmvc | 4.3.13.RELEASE | MVC framework for web applications |
| **Data Access** | spring-data-jpa | 1.11.9.RELEASE | JPA data access abstraction |
| | spring-orm | 4.3.13.RELEASE | Object-relational mapping |
| | hibernate-core | 5.2.12.Final | ORM framework |
| | postgresql | 42.1.4/42.2.5 | PostgreSQL JDBC driver |
| **Security** | spring-security-core | 4.2.3.RELEASE | Security framework |
| | spring-security-web | 4.2.3.RELEASE | Web security |
| | spring-security-oauth2 | 2.2.1.RELEASE | OAuth2 authorization |
| | spring-security-jwt | 1.0.8.RELEASE | JWT token support |
| | jjwt | 0.9.0 | JWT creation and parsing |
| **Social Login** | spring-social-facebook | 3.0.0.M3 | Facebook integration |
| | spring-social-google | 1.0.0.RELEASE | Google integration |
| **WebSockets** | spring-websocket | 4.3.13.RELEASE | WebSocket support |
| | spring-messaging | 4.3.13.RELEASE | Messaging abstraction |
| **NoSQL** | spring-data-mongodb | 1.10.7.RELEASE | MongoDB integration |
| **Documentation** | springfox-swagger2 | 2.7.0 | API documentation |
| | springfox-swagger-ui | 2.7.0 | Swagger UI |

### Development Environment

The development and deployment environment uses the following software versions:

| Software | Version | Notes |
|----------|---------|-------|
| **OS** | Ubuntu | 20.04.6 LTS |
| **Node.js** | v10.19.0 | Required for frontend |
| **NPM** | 6.14.4 | Node package manager |
| **Java** | OpenJDK 11.0.27 | Runtime for backend |
| **Maven** | 3.6.3 | Build automation tool |
| **PostgreSQL** | 12.22 | Relational database |
| **MongoDB** | 3.6.8 | NoSQL database |
| **Python** | 2.7.18 | Required for some npm dependencies |

## 🚀 Deployment Guide

### Deployment Steps

1. **Sign in as root**

2. **Clone the Repository**
   ```bash
   # Clone repository in your $HOME directory
   git clone https://github.com/your-username/geocitizen.git
   ```

3. **Copy Deployment Scripts**
   ```bash
   # Copy "deployScripts" folder to your user $HOME path 
   cp -r geocitizen/deployScripts ~/
   ```

4. **Navigate to Scripts Directory**
   ```bash
   cd ~/deployScripts
   ```

5. **Run the Deployment Script**
   ```bash
   # Set database parameters and run deployment
   PG_USER="postgres" PG_PASSWORD="postgres" PG_DB="ss_demo_1" CHAT_DB="ss_demo_chat" ./deploy.sh
   ```

6. **(Optional) Configure Network**
   ```bash
   # If you are in a local VM, run "netConfig" script to configure a static IP and domain name
   ./netConfig.sh
   ```

## ⚠️ Known Issues and Solutions

The following table documents the issues encountered during deployment and their solutions:

| Issue | Solution | Details |
|-------|----------|---------|
| **Node.js version incompatibility** | Use Node.js v10.19.0 which is installed by default in Ubuntu 20.04.6. | Despite the package.json indicating that Node.js 4.0.0+ is supported, only v10.19.0 works properly. Testing of newer versions (v18, v20) and older versions (v4) failed. |
| **Vue Material dependency bugs** | Use Vue Material v1.0.0-beta-11 instead of v1.0.0-beta-7. | The default v1.0.0-beta-7 caused bugs in functionality, particularly with the login form. Version beta-11 resolves these issues. |
| **Python version dependency** | Install Python v2 alongside Python v3. | Some frontend dependencies use Python v2 for post-installation scripts. Note that Python v2 is not available by default in Ubuntu 22 and 24, which is why Ubuntu 20.04.6 was chosen. |
| **Google login integration** | This feature is non-functional and would require code migration. | The "spring-social-google" dependency uses the defunct Google+ API. Fixing this is beyond the DevOps scope as it would require code changes. |
| **Facebook login integration** | Feature disabled due to API policy requirements. | Facebook authentication API requires legal documentation which is not available for this project. |
| **Servlet-api dependency** | Replace "servlet-api" with "javax.servlet-api" and add Maven Central as a repository. | The original dependency was retrieved from "nexus" repository which is no longer available. |
| **Spring-social-facebook version** | Use version "2.0.3.RELEASE" instead of "3.0.0.M3". | The original version cannot be accessed due to policy changes in the Spring Maven Milestone Repository. |
| **Maven dependencies timeout** | Remove unavailable repositories from pom.xml. | The build process was unnecessarily checking unavailable repositories for dependencies, causing delays. |

## 👥 Contributing Guidelines

We welcome contributions to the Geocitizen project! Here's how you can contribute:

1. **Fork the Repository**
   - Create your own fork of the repository

2. **Create a Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Commit Your Changes**
   ```bash
   git commit -m "Add some feature"
   ```

4. **Push to Your Branch**
   ```bash
   git push origin feature/your-feature-name
   ```

5. **Open a Pull Request**
   - Submit a pull request from your branch to the main repository

### Coding Standards

- Follow the existing code style and architecture
- Write descriptive commit messages
- Include appropriate tests for new features
- Update documentation to reflect your changes

---

This wiki is maintained by the Geocitizen DevOps team. Last updated: May 7, 2025.
