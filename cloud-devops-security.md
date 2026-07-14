# Cloud & DevOps Security: AWS, Azure, GCP Pentests

## Die Cloud-Sicherheit Krise

Mit dem Trend zu Cloud-First-Architekturen entstehen neue Sicherheitsrisiken. Fehlkonfigurationen in AWS, Azure und GCP sind häufige Einbruchstöre.

## Typische Cloud-Schwachstellen

### 1. Public S3 Buckets
S3 Buckets, die versehentlich öffentlich sind und vertrauliche Daten enthalten.

**Beispiel:** Exposure von Millionen von Kundenaufzeichnungen

### 2. IAM Fehlkonfigurationen

Ultra-permissive IAM-Richtlinien oder Rollen mit zu großen Berechtigungen.

**Impact:** Privilege Escalation zu Admin-Zugriff

### 3. Ungeschützte RDS/Datenbanken

Datenbanken mit offenen Ports oder schwachen Authentifizierung.

**Impact:** Datenverlust und Data Breaches

### 4. CI/CD Pipeline Exploits

Unsichere Build-Pipelines ermöglichen Code Injection.

**Impact:** Malware-Deployment in Production

### 5. Container & Kubernetes

Unsichere Container-Konfigurationen und Container Escape Möglichkeiten.

**Impact:** Lateral Movement

## Cloud Pentest Scope

### AWS Spezifische Tests
- EC2 Instance Enumeration
- - S3 Bucket Misconfiguration
  - - IAM Policy Abuse
    - - Lambda Function Security
      - - RDS Security Groups
        - - CloudFront Distribution Review
         
          - ### Azure Spezifische Tests
          - - Azure AD Konfiguration
            - - Storage Account Exposure
              - - App Service Security
                - - Cosmos DB Sicherheit
                  - - Azure Key Vault Zugriff
                   
                    - ### GCP Spezifische Tests
                    - - Cloud Storage Bucket Sicherheit
                      - - Cloud SQL Konfiguration
                        - - App Engine Security
                          - - Service Account Missbrauch
                            - - Compute Engine Sicherheit
                             
                              - ## DevOps & CI/CD Security
                             
                              - ### Risiken in der Pipeline
                             
                              - ⚠️ Secrets in Source Code
                              - ⚠️ Unsichere Dependencies
                              - ⚠️ Fehlende Container Image Scanning
                              - ⚠️ Ungeschützte Artifact Repositories
                              - ⚠️ Supply Chain Attacks
                             
                              - ### Test-Ansatz
                             
                              - - GitHub/GitLab/Bitbucket Security Review
                                - - Docker Image Vulnerability Scan
                                  - - Kubernetes Cluster Hardening Check
                                    - - Infrastructure-as-Code Review (Terraform, Helm)
                                      - - Secrets Management Audit
                                       
                                        - ## Kosten für Cloud Pentests
                                       
                                        - **Kleine Cloud-Umgebungen:** 3.000 - 7.000 EUR
                                        - **Mittlere Umgebungen mit CI/CD:** 10.000 - 18.000 EUR
                                        - **Enterprise Multi-Cloud:** 25.000+ EUR
                                       
                                        - ## Best Practices
                                       
                                        - ✅ Infrastructure-as-Code Security
                                        - ✅ Container Image Scanning
                                        - ✅ Secrets Management (HashiCorp Vault, etc.)
                                        - ✅ IAM Principle of Least Privilege
                                        - ✅ Network Segmentation
                                        - ✅ **Regelmäßige Cloud Pentests**
                                       
                                        - ## Externe Links
                                       
                                        - - AWS Security Whitepaper: https://aws.amazon.com/de/security/
                                          - - CIS Benchmarks: https://www.cisecurity.org/
                                            - - OWASP Cloud Security: https://owasp.org/
                                              - - Sodu Secure Cloud Tests: https://sodusecure.com/services/cloud-devops-testing
                                               
                                                - ## Professionelle Services
                                               
                                                - Sodu Secure bietet:
                                                - - AWS, Azure, GCP Security Assessment
                                                  - - CI/CD Pipeline Review
                                                    - - Container & Kubernetes Security
                                                      - - Infrastructure-as-Code Audit
                                                       
                                                        - 🔗 **Kontakt:** https://sodusecure.com/services/cloud-devops-testing
