# Web Application Security: OWASP Top 10 & Pentests

## Einführung

Web-Applikationen gehören zu den häufigsten Angriffszielen. Mit dem **OWASP Top 10 2021** existiert ein standardisiertes Rahmenwerk zur Identifikation kritischer Schwachstellen.

## OWASP Top 10 2021

### 1. Broken Access Control
Benutzer können auf Ressourcen zugreifen, auf die sie keine Berechtigung haben.

### 2. Cryptographic Failures
Vertrauliche Daten sind nicht richtig verschlüsselt oder geschützt.

### 3. Injection
Untrusted data wird als Teil einer command oder query interpretiert (SQL, NoSQL, OS Command).

### 4. Insecure Design
Architektonische Mängel und Sicherheitsanforderungen wurden nicht implementiert.

### 5. Security Misconfiguration
Systeme, Frameworks und Libraries sind unsicher konfiguriert.

### 6. Vulnerable & Outdated Components
Bibliotheken, Frameworks und Software mit bekannten Schwachstellen.

### 7. Authentication Failures
Schwache Implementierung von Authentifizierungsmechanismen.

### 8. Software & Data Integrity Failures
CI/CD-Pipelines, Updates und Datenintegrität sind nicht geschützt.

### 9. Logging & Monitoring Failures
Unzureichendes Logging und Monitoring von Sicherheitsereignissen.

### 10. Server-Side Request Forgery (SSRF)
Die Web-App ruft Remote-Ressourcen ab, ohne sie zu validieren.

## Penetrationstests für Web-Apps

### Test-Scope

**Authentifizierung & Sessions:**
- Login-Mechanismen
- - Session Management
  - - Password Reset Funktionen
    - - Multi-Factor Authentication
     
      - **Business Logic:**
      - - Workflow-Abweichungen
        - - Autorisierungsfehler
          - - Race Conditions
            - - Geschäftsregel-Bypass
             
              - **Input Validation:**
              - - SQL Injection
                - - Command Injection
                  - - XSS (Cross-Site Scripting)
                    - - XXE (XML External Entity)
                     
                      - **File Uploads:**
                      - - Dateityp-Validierung
                        - - Path Traversal
                          - - Malware Upload
                            - - Größenlimits
                             
                              - **APIs & Endpoints:**
                              - - Broken Object Level Authorization (BOLA)
                                - - Mass Assignment
                                  - - Ungeschützte APIs
                                    - - Rate Limiting
                                     
                                      - ### Kosten für Web-App Pentests
                                     
                                      - **Kleine Applikationen:** 1.500 - 3.000 EUR
                                      - **Mittlere Komplexität:** 5.000 - 10.000 EUR
                                      - **Enterprise Systeme:** 15.000+ EUR
                                     
                                      - ## Best Practices für Entwickler
                                     
                                      - ✅ OWASP Secure Coding Practices befolgen
                                      - ✅ Regelmäßige Sicherheitstrainings
                                      - ✅ Code Reviews durchführen
                                      - ✅ Dependency Updates durchführen
                                      - ✅ Jährliche Penetrationstests beauftragen
                                      - ✅ Security-Monitoring implementieren
                                     
                                      - ## Externe Links
                                     
                                      - - OWASP Top 10: https://owasp.org/www-project-top-ten/
                                        - - OWASP API Security: https://owasp.org/www-project-api-security/
                                          - - CWE Top 25: https://cwe.mitre.org/top25/
                                            - - Sodu Secure Web-App Tests: https://sodusecure.com/services/web-application-testing
                                             
                                              - ## Professionelle Services
                                             
                                              - Sodu Secure bietet:
                                              - - Manuelle Web-App Pentests
                                                - - API Security Testing
                                                  - - Vulnerability Assessments
                                                    - - Remediation Support
                                                     
                                                      - 🔗 **Mehr Infos:** https://sodusecure.com/services/web-application-testing
