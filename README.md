# Securing Websites with HTTPS Certificates

An academic research and practical implementation of transport-layer web security (SSL/TLS), Public Key Infrastructure (PKI), and cloud-native network security using **Amazon Web Services (AWS)**.

---

## 👥 Project Team Members

* **Priyanshu Pandey** (Roll: 2415001211) - B.Tech CSE
* **Harshit Pandey** (Roll: 2415000663) - B.Tech CSE
* **Sachin** (Roll: 2415001348) - B.Tech CSE
* **Saurabh Chahar** (Roll: 2415001446) - B.Tech CSE

**Mentor:** Mr. Raushan Kumar Singh  
**Department:** Computer Science & Engineering, GLA University  
**Academic Year:** 2026–2027  

---

## 🏗️ Architecture Overview

The repository demonstrates a cloud-native **SSL/TLS Offloading** model where decryption is centralized at an Application Load Balancer (ALB) to protect traffic in transit while keeping backend compute resources highly performant.

```
[Client Web Browser] 
       | (HTTPS :443 - Encrypted)
       v
[Application Load Balancer: secure-alb-project] <---> [AWS Certificate Manager (ACM)]
       |                                              (Imported self-signed SSL/TLS Certificate)
       | (HTTP :80 - Decrypted/Inside VPC)
       v
[Amazon EC2 Instance: project-WebServer (Apache httpd)]
```

### Key Technical Aspects
1. **SSL/TLS Termination:** The Application Load Balancer (ALB) decrypts client requests using a 2048-bit RSA self-signed SSL certificate and forwards them over HTTP (port 80) to backend Apache servers inside the VPC.
2. **Modern Protocol Reinforcement:** Configured with security policy `ELBSecurityPolicy-TLS13-1-2-2021-06`, restricting connections to **TLS 1.2 and 1.3** and explicitly blocking legacy/deprecated protocols (SSL 3.0, TLS 1.0, and TLS 1.1).
3. **Automated Provisioning:** Uses an EC2 User Data script to automatically bootstrap Nginx/Apache and host the web assets.

---

## 📂 Repository Structure

```text
├── src/
│   └── index.html           # Main landing page of the secure website
├── scripts/
│   └── user-data.sh         # EC2 bootstrap script for Apache installation
├── docs/
│   └── Project_Synopsis.pdf # Your final B.Tech Project Synopsis PDF
├── .gitignore               # Ensures secure keys (*.pem, *.key) are never committed
└── README.md                # Project documentation and deployment guide
```

---

## 🛠️ AWS Resource Inventory

The following resources were built and validated in the **Asia Pacific (Mumbai) region (`ap-south-1`)**:

| Resource | Identifier / Name | Key Specifications / ARN |
| :--- | :--- | :--- |
| **ACM Certificate** | `my-alb-project.com` | `arn:aws:acm:ap-south-1:938147493912:certificate/682b68b0-2222-457e-bf9d-36c36b85a302` (Self-signed X.509 RSA-2048, 365-day validity) |
| **Security Group** | `alb-web-sg` | `sg-070ce421b9e40006d` (Inbound TCP 80 & 443 from `0.0.0.0/0`) |
| **EC2 Instance** | `project-WebServer` | `i-0f05b56c5067e560f` (t3.micro, Amazon Linux 2023, AZ `ap-south-1b`, running Apache httpd) |
| **Target Group** | `web-target-group` | `arn:aws:elasticloadbalancing:ap-south-1:938147493912:targetgroup/web-target-group/ebfb72dbf62f480a` (Instance target, HTTP:80) |
| **Load Balancer** | `secure-alb-project` | `secure-alb-project-1214611142.ap-south-1.elb.amazonaws.com` (Internet-facing ALB, listeners HTTP:80 & HTTPS:443) |

---

## 🚀 How to Reproduce

### Phase 1: Cryptographic Key Generation (OpenSSL)
Generate a 2048-bit RSA private key and self-signed certificate using AWS CloudShell:
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048     -keyout mykey.pem -out mycert.pem -subj "/CN=my-alb-project.com"
```

### Phase 2: Import Certificate to ACM
```bash
aws acm import-certificate --certificate fileb://mycert.pem --private-key fileb://mykey.pem
```

### Phase 3: Launch Instance with Bootstrap Script
Launch an Amazon Linux 2023 instance using the script located in `scripts/user-data.sh` to initialize the web server.

### Phase 4: Create Target Group & Application Load Balancer
1. Target group: Register your EC2 instance on Port 80.
2. ALB: Add an **HTTP listener (80)** and an **HTTPS listener (443)**. Associate your ACM Certificate with the HTTPS listener.

---

## 🔒 Evaluation: Why the browser shows "Not Secure"

When visiting the ALB endpoint, modern browsers will display a **"Not Secure"** warning next to the URL. This represents an important learning outcome of our PKI study:
1. **Trust Store Chain:** The certificate is *self-signed*. Browsers only trust certificates issued by an authority (CA) that exists in their built-in Root Trust Store (e.g., Let's Encrypt, DigiCert).
2. **Hostname Mismatch:** The certificate common name (`my-alb-project.com`) does not match the actual AWS ALB DNS name used to visit the site.

The connection **is encrypted**, but the identity of the host is **not authenticated**.
