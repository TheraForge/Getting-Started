# Getting Started with TheraForge

## Overview: Why Build with TheraForge?

* Want to **rapidly develop digital-health applications** without building the entire digital-health stack yourself, with an agentic AI productivity booster?
* Looking for a **Firebase mBaaS replacement** that is optimized for wellness applications or that is simply cheaper with a deterministic pricing?
* Searching for a solution that natively supports **Apple Watch apps** or connectivity to **medical IoT devices**?
* Need to quickly assemble a digital-health research **app prototype** or a student project starting from a **sandbox "UI lab" environment**?
* Looking for a **privacy-first app architecture** with native security and **full offline-first behavior**? Which can integrate **AI on-device** for maximum security or work **in the cloud**, for example, on aggregated anonymized data?
* Or simply looking to create a patient-reported outcomes (PROs) application with **native end-to-end encryption** to satisfy privacy regulations?

**Then TheraForge is the solution that can help you: we call it a meta-platform. [Learn more about it below.](#what-is-theraforge)**

<h3 align="center">Forged by humans. Handcrafted with care.</h3>

<h6 align="center">You can follow us on</h6>
<p align="center">
  <a aria-label="Follow TheraForge on X" href="https://x.com/intent/follow?screen_name=TheraForge" target="_blank">
    <img alt="TheraForge on X" src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" target="_blank" />
  </a>&nbsp;
  <a aria-label="Follow TheraForge on GitHub" href="https://github.com/TheraForge" target="_blank">
    <img alt="TheraForge on GitHub" src="https://img.shields.io/badge/GitHub-222222?style=for-the-badge&logo=github&logoColor=white" target="_blank" />
  </a>&nbsp;
  <a aria-label="Follow TheraForge on LinkedIn" href="https://www.linkedin.com/company/hippocrates-technologies" target="_blank">
    <img alt="TheraForge on LinkedIn" src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" target="_blank" />
  </a>
</p>

<p align="center">
&ensp;•&ensp;
  <a aria-label="blog" href="https://www.hippocratestech.com/blog/">Learn more on our blog</a>
&ensp;•&ensp;
  <a aria-label="request" href="mailto:info@hippocratestech.com">Request a feature</a>
</p>

# Table of Contents

1. [Overview: Why Build with TheraForge?](#overview-why-build-with-theraforge)
2. [What is TheraForge?](#what-is-theraforge)
3. [Who is TheraForge for?](#who-is-theraforge-for)
4. [Architecture](#architecture)
5. [Getting Started Guide](#getting-started-guide)
6. [List of Components](#list-of-components)
    - [CareKit](#carekit)
    - [ResearchKit](#researchkit)
    - [OTFToolBox](#otftoolbox)
    - [OTFDesignSystem](#otfdesignsystem)
    - [OTFTemplateBox](#otftemplatebox)
    - [OTFMagicBox](#otfmagicbox)
    - [OTFUtilities](#otfutilities)
7. [RAD Benefits](#rad-benefits)
    - [Time Savings](#time-savings)
    - [Cost Savings](#cost-savings) 
8. [Reasons to Use TheraForge](#reasons-to-use-theraforge)
    - [Technology Advantages](#technology-advantages)
    - [TheraForge Benefits](#theraforge-benefits)
    - [TheraForge Features](#theraforge-features)
9. [TheraForge Security](#theraforge-security)
10. [Installation](#installation)
11. [Conclusion](#conclusion)
12. [License](#license)

---

## What is TheraForge?

TheraForge is an open development *meta-platform* that combines in a single ecosystem:
* **A professional mobile frontend SDK**
* **A customizable app design system framework**
* **An offline-first mobile Backend-as-a-Service (mBaaS)**
* **A secure health-data infrastructure with A+ TLS security and quantum-safe E2EE, using multiple auditing tools for security assessment and penetration testing analysis**
* **Ready-to-use digital-health components**

If you are looking for a **Firebase alternative**, TheraForge gives you more than a backend: **ToolBox** provides the application layer, while **CloudBox** provides secure cloud storage, synchronization, APIs and a scalable health-data lake. Instead of assembling the frontend, backend, offline synchronization, health UI and device integrations yourself, you start with them already integrated.

**Build privacy-first applications.** TheraForge provides native support for end-to-end encryption and secure data handling, making privacy a platform capability rather than an afterthought. This is particularly suited to applications handling sensitive health, research and IoT data.

**Build Apple Watch-ready applications.** ToolBox and MagicBox provide a foundation for iPhone and Apple Watch experiences, including health data and synchronized workflows—without requiring you to build the wearable architecture from scratch.

**Prototype, experiment and learn with MagicBox UI Lab.** Students and researchers can explore configurable digital-health UI components, health-data cards, YAML-driven application configuration, educational content, ResearchKit/CareKit workflows and experimental features. Fork MagicBox and turn an experiment into a real application.

**Collect and use health data with CloudBox.** Connect medical IoT devices, wearables and mobile applications to a secure data backend designed for longitudinal health-data collection, synchronization and exchange with external systems.

**Extend applications with AI.** Use TheraForge as the application and data foundation for AI-enabled solutions, running inference privately on-device or processing appropriately protected and anonymized datasets in the cloud.

**Complete the workflow with WorkBox.** Use the ready-to-customize web/PWA dashboard as a starting point for patient-reported outcomes, monitoring, research and virtual-care workflows.

### One platform. Multiple starting points.

**Start with the component you need. Grow into the complete platform.**

## Who is TheraForge for?

### 🚀 Developers

**A Firebase alternative for digital health/wellness/fitness and other categories**

Build faster with an integrated frontend + mBaaS stack.

### 🔐 Privacy-focused developers

**Build privacy-first applications**

Native dual-layered A+ encryption and full offline-first architecture for sensitive data.

### ⌚ Researchers & health innovators

**Apple Watch + health data + research**

Prototype IoT-based and digital-health studies rapidly.

### 🎓 Students

**Experiment without building everything from scratch**

Use MagicBox UI Lab, with YAML-based customization and styling and educational content for projects and theses.

# Architecture

TheraForge is an *open **low-code SDK*** and an *offline-first **Backend-as-a-Service (BaaS)*** designed for the rapid application development (RAD) of digital health solutions on Apple iOS for *iPhone and Apple Watch*.

TheraForge streamlines the creation of healthcare applications by providing a comprehensive suite of tools and frameworks, enabling developers to focus on delivering value without being bogged down by complex coding tasks.

Support for *web apps* and *Android apps (PWA)* ensures versatility across platforms. IoT device integration enables seamless health data collection directly on mobile devices, and the BaaS includes a data lake for scalable data collection and storage.

TheraForge is the aggregrate result of several years of development and incorporates **250K+ lines of code** distributed into **various frameworks** (listed below), with an associated **no-code template app**.

The client SDK also integrates with a **web-based dashboard** for medical data collection and display, patient/doctor interaction and virtual care management.
<br />
<br />
The overall architecture is described in the following figure:
<br />
<br />
<p align="center"><img src="Docs/3-TheraForge-Architecture.png" width=90% height=90%></p>
<br />
<br />TheraForge CloudBox BaaS:
<p align="center"><img src="Docs/4-BaaS Diagram.main.jpeg" width=100% height=100%></p>

# Getting Started Guide

You can start using TheraForge for free and even contribute to its development on GitHub by opening issues and submitting pull requests.

TheraForge's main components are:

1. A powerful modular SDK for app development called [ToolBox](../../../OTFToolBox).
2. An optimized Design System framework and design objects.
3. A multi-cloud backend service called CloudBox (see the [TheraForge Cloud Setup](../../../OTFToolBox#theraforge-cloud-setup) section).
4. A web-based doctor/patient dashboard.
5. An analytics portal to review server- and client-related statistics.
6. A no-code template app called [MagicBox](../../../OTFMagicBox).

> [!IMPORTANT]
>Hippocrates Technologies provides free and paid tiers for the use of the BaaS service. Request a quote for personalized projects and for co-development opportunities.

> [!NOTE]
> **To create a cloud account to use with ToolBox or MagicBox (as described in the Cloud Setup section linked above), you can use this [registration form](../../../OTFMagicBox#register-a-new-api-key) to obtain a test API key.**
>
> You can also use the *TheraForge Client Registration form* for your queries: **[Submit a request](https://docs.google.com/forms/d/e/1FAIpQLSfYDEx-Cnja_YE6iUFs08pxxLThlV76TAJ2uB7ymuUXbky9iA/viewform)**

# List of Components

## CareKit

<p align="left"><img src="Docs/5-CareKit-logo.jpeg" width=15%</p>

OTFCareKit is a fork of **Apple's CareKit**, providing an open-source framework for creating apps that help users better understand and manage their health. It offers modules that can be used out of the box or customized for specific use cases. [Learn more](https://github.com/TheraForge/OTFCareKit).

CareKit can leverage **Apple's HealthKit** framework to collect health metrics reported by IoT sensors and by the Apple Watch.

<p align="left"><img src="Docs/6-HealthKit-logo.jpeg" width=13%</p>

## ResearchKit

<p align="left"><img src="Docs/7-ResearchKit-logo.jpeg" width=16%</p>

OTFResearchKit is a fork of **Apple's ResearchKit**, an open-source framework that simplifies creating apps for medical and other research projects. It provides tools for obtaining informed consent, conducting surveys, and performing active tasks. [Learn more](https://github.com/TheraForge/OTFResearchKit).

## OTFToolBox

<p align="left"><img src="Docs/12-TheraForge-ToolBox.jpg" width=14%</p>

OTFToolBox serves as **TheraForge's umbrella framework**, incorporating various sub-frameworks to facilitate rapid application development of digital health solutions on iOS. It streamlines the integration of multiple components necessary for building comprehensive health applications. [Learn more](https://github.com/TheraForge/OTFToolBox).

> [!NOTE]
> See also: [ToolBox Features](../../../OTFToolBox#toolbox-features)

## OTFDesignSystem

OTFDesignSystem is TheraForge's **design system** tailored for iOS apps, providing a cohesive set of design guidelines and components. It ensures consistency and ompatibility with accessibility technologies, enhancing the user experience across digital health applications. [Learn more](https://github.com/TheraForge/OTFDesignSystem).

## OTFTemplateBox

OTFTemplateBox is a fully customizable **zero-code template framework** that enables app customization. It allows developers to modify app designs and functionalities effortlessly, facilitating rapid prototyping and deployment. [Learn more](https://github.com/TheraForge/OTFTemplateBox).

## OTFUtilities

OTFUtilities is TheraForge's utility framework that provides various helper functions, including end-to-end encryption. It enhances security and simplifies common tasks within digital health applications. [Learn more](https://github.com/TheraForge/OTFUtilities).

## OTFMagicBox

<p align="left"><img src="Docs/13-TheraForge-MagicBox.jpg" width=14%</p>

OTFMagicBox is a **zero-code template app** demonstrating how to use TheraForge's APIs. It serves as a model for fast prototyping, allowing developers to quickly build and test digital health solutions. [Learn more](https://github.com/TheraForge/OTFMagicBox).

> [!NOTE]
> See also: [MagicBox Features](../../../OTFMagicBox#magicbox-features)


# RAD Benefits

Using a **low-code meta-platform** such as TheraForge for rapid application development of digital/mobile health solutions can achieve significant savings by streamlining processes and reducing manual coding efforts:

### Time Savings
<details open><summary>Include:</summary>
    
1. **Rapid Prototyping**: Low-code and templating frameworks allow developers to create functional prototypes in hours or days instead of weeks or months.
2. **Accelerated Development Cycles**: Pre-built frameworks and components can reduce development time by **up to 50–70%**, compared to building solutions from scratch.
3. **Cross-Platform Support**: With support for iOS, web apps (beta), and Android apps (future), development efforts are consolidated, limiting integration work for multiple platforms.
4. **Streamlined Testing and Debugging**: Pre-tested components and integrated tools reduce time spent on debugging and quality assurance.
</details>

### Cost Savings
<details open><summary>Include:</summary>
    
1. **Reduced Developer Hours**: Leveraging low-code tools minimizes the amount of manual coding required, leading to lower developer hours and costs for **higher-quality results**.
2. **Smaller Development Teams**: With RAD technologies, a smaller team can accomplish what would traditionally require a larger team of developers, designers, and testers.
3. **Reduced Maintenance Costs**:  Built-in features like off-the-self frameworks, analytics, conflict resolution, and automated synchronization reduce the impact on maintenance and troubleshooting.
4. **Lower Infrastructure Costs**: Scalable BaaS and data lake solutions eliminate the need for custom-built backend systems, significantly lowering operational and hosting costs.
</details>

# Reasons to Use TheraForge

### Technology Advantages
<details open><summary>Include:</summary>
    
- **Optimized Design System Supporting Accessibility Technologies**: Ensures consistent, user-friendly designs compatible with accessibility tools.
- **Accelerated Development**: Leverage pre-built frameworks to significantly reduce development time.
- **Enterprise-Grade Solutions**: Access robust, secure, and scalable components suitable for professional healthcare applications.
- **Offline-First Capability**: Ensure seamless user experiences with offline data storage and synchronization.
- **Customization and Flexibility**: Utilize templating frameworks for easy app customization and styling.
- **Integration with Apple Ecosystem**: Develop applications tailored for iPhone and Apple Watch, tapping into their advanced features.
- **Data Security**: Take advantage of quantum-safe end-to-end encryption to ensure user data is secure at all times.
- **Cross-Platform Potential**: Expand your application’s reach with support for web apps (beta) and Android apps (future).
- **IoT Device Support**: Collect health data from IoT devices directly on mobile platforms, enabling advanced monitoring and analytics.
</details>

### TheraForge Benefits
<details open><summary>Consist in:</summary>

- **Reduced Development Time**: Pre-built components and frameworks expedite the development process.
- **Enhanced Collaboration**: Low-code environment allows both developers and less experienced contributors to participate effectively.
- **Cost Efficiency**: Minimize resource expenditure by leveraging existing frameworks and reducing the need for extensive coding.
- **Improved Application Quality**: Utilize tested and proven components to enhance app reliability and performance.
- **Scalability**: Easily scale applications to meet growing user demands without significant redevelopment.
- **Offline Availability**: Enable continuous functionality regardless of internet connectivity, ensuring a seamless user experience.
- **Data Privacy**: With quantum-safe end-to-end encryption, maintain strict compliance with data protection regulations and safeguard user information.
- **Cross-Platform Adaptability**: Develop applications for iOS, with expanding support for web apps (beta) and Android apps (future).
- **Efficient Data Replication**: Benefit from seamless replication capabilities, ensuring that data remains synchronized across devices and locations.
- **Conflict Resolution**: Enjoy automated conflict resolution to maintain data integrity during synchronization.
- **IoT Integration**: Leverage the ability to collect and process data from IoT devices for comprehensive health insights.
- **Data Lake Capability**: Use the built-in BaaS data lake for scalable storage and analysis of extensive datasets, ensuring robust data management.
</details>

### TheraForge Features
<details open><summary>Comprise:</summary>
    
- **Offline-First BaaS**: TheraForge’s CloudBox provides serverless cloud connectivity, storage, and multi-device synchronization with offline-first capabilities (not just a cache!) and event management.
- **End-to-End Encryption**: Ensure sensitive user data remains secure during transmission and storage with quantum-safe **HIPAA and GDPR compliant** encryption at rest and in flight (TLS 1.3-only with Forward Secrecy).
- **Digital Health Frameworks**: Access enterprise-grade frameworks like CareKit and ResearchKit for health-related functionalities.
- **Persistent Storage and Synchronization**: Implement reliable data storage and synchronization with frameworks such as OTFCloudantStore and OTFCDTDatastore.
- **Templating Framework**: Customize app design and functionality effortlessly using OTFTemplateBox.
- **Sample Cloud-Enabled App**: Utilize a sample app as a development model for no-code prototyping and customization.
- **Platform Expansion**: Build for iOS and prepare for web apps (beta) and Android apps (future) to reach a wider audience.
- **Advanced Synchronization**: Take advantage of advanced synchronization features, including efficient replication and conflict resolution, for seamless data consistency.
- **Scalable Architecture**: Rely on a distributed, scalable architecture to handle high volumes of data and users efficiently.
- **IoT Device Integration**: Connect IoT devices for real-time or batch health data collection on mobile applications.
- **BaaS Data Lake**: Utilize a scalable data lake for storing, managing, and analyzing large health datasets, supporting extensive analytics and reporting needs.
- App support for dark mode, dynamic font sizes, high contrast, and other **accessibility features**
- **App onboarding**
- Informed **consent** management
- **Surveys**
- Medical **task scheduling**
- Virtual care/tele-medicine capabilities for **remote care plan management**
- **Adherence tracking**
- Premade UI cards and styles
- Monitoring of health data
- **App logger** for easier troubleshooting
- **FHIR support**
- Dependency manager support
- **Notification protocol** based on Server-Sent Events (SSE) technology
- **Sign in with Apple and with Google**
- **Passwordless sign-in** based on **TouchID or FaceID**
- Analytics dashboard
- Automatic and manual code security analysis (see report in the figure below)

**Much more still to come...**
</details>

# TheraForge Security

TheraForge prioritizes data security with **quantum-safe end-to-end encryption**. All user data is secured during transmission and storage, ensuring compliance with the highest data protection standards. The platform also supports secure authentication mechanisms, audit trails, and robust access controls to safeguard sensitive health information.

The code is analyzed and tested for **security vulnerabilities** and the use of **TLS 1.3 with forward secrecy** is verified:
<br />
<br />

**Test SSL/TLS**

<p align="center"><img src="Docs/2-TLS-1.3-Support.png" width=100% height=100%></p>

<p align="center"><img src="Docs/8-testssl.png" width=100% height=100%></p>

<br />

**SonarQube Report**

<p align="center"><img src="Docs/10-OTFCloudBox-SonarQube.png" width=100% height=100%></p>

<br />

**OWASP Dependency Checker**

<p align="center"><img src="Docs/11-OTFCloudBox-OWASP-Dependency-Checker.png" width=100% height=100%></p>

<br />

**ZAP Report**

<p align="center"><img src="Docs/14-ZAP-Report.png" width=100% height=100%></p>

<br />

**Mozilla HTTP Observatory Report**

<p align="center"><img src="Docs/15-Mozilla-HTTP-Observatory-Report.png" width=100% height=100%></p>

<br />

# Installation

To install MagicBox or ToolBox, you can refer to the dedicated installation sections:

[MagicBox Installation](../../../OTFMagicBox#installation)

[ToolBox Installation](../../../OTFToolBox#installation)

For a newbie, **MagicBox is the perfect starting point!**

> [!NOTE]
> For further assistance, visit the respective GitHub repositories linked to in the frameworks' descriptions above.

# Conclusion

By using RAD technologies like TheraForge, healthcare organizations can accelerate time-to-market, reduce upfront and ongoing costs, and focus their resources on delivering innovative, secure, and high-quality solutions tailored to their users' needs. This makes RAD an ideal approach for the rapidly evolving digital health landscape.

</br>

---

# License

This project is made available under the terms of a modified BSD license. See the [LICENSE](../../../OTFToolBox/blob/main/LICENSE.md) file.


---



