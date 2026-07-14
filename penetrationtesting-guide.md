# Penetrationstesting & IT-Sicherheit: Der vollständige Leitfaden

## Executive Summary

**Die Realität ist beängstigend:**
- **72%** aller Datenpannen entstehen durch menschliche Fehler oder Kompromittierung
- - **4,29 Millionen Euro** – Durchschnittliche Kosten einer Datenpanne in Deutschland
  - - **287 Tage** – Durchschnittliche Zeit zur Erkennung und Eindämmung von Angriffen
    - - **43%** aller Cyberangriffe richten sich gegen kleine und mittlere Unternehmen (KMU)
     
      - Penetrationstests haben sich von optionalen Sicherheitsmaßnahmen zu **gesetzlich erforderlichen Compliance-Instrumenten** entwickelt.
     
      - ---

      ## Was ist Penetrationstesting?

      Ein **Penetrationstest (Pentest)** ist ein autorisierter, simulierter Angriff auf Ihre IT-Systeme durch zertifizierte Sicherheitsexperten. Anders als Schwachstellen-Scanner setzen Pentests auf **manuelle Exploitation**, **Angriffsketten-Analyse** und **praxisnahe Nachweise**.

      ### Der Unterschied: Pentest vs. Vulnerability Scan

      | **Aspekt** | **Penetrationstest** | **Vulnerability Scan** |
      |-----------|---------------------|----------------------|
      | **Exploitation** | Manuelle, praktische Ausnutzung | Identifikation ohne Exploitation |
      | **Angriffsketten** | End-to-End-Angriffspfade dokumentiert | Einzelne Schwachstellen isoliert |
      | **Geschäftsrisiko** | Priorisiert nach Geschäftsauswirkung | Rein technische CVSS-Bewertung |
      | **Falschmeldungen** | Null durch manuelle Validierung | Viele False Positives |

      ---

      ## Warum Penetrationstests nicht optional sind

      ### 1. Regulatorischer Druck wächst

      Die Europäische Union, das BSI und Cyberversicherer verlangen zunehmend regelmäßige Penetrationstests als Nachweis eines angemessenen Sicherheitsniveaus.

      ### 2. Finanzielle und Reputationsrisiken

      - Datenpannen kosten durchschnittlich **4,29 Mio. EUR**
      - - **287 Tage** bis zur Erkennung von Angriffen
        - - Vertrauensverlust bei Kunden und Partnern
          - - Höhere Versicherungsprämien
           
            - ### 3. Haftung der Geschäftsleitung
           
            - NIS2, DORA und ISO 27001 machen die Geschäftsleitung persönlich für Sicherheitsmaßnahmen verantwortlich.
           
            - ---

            ## Arten von Penetrationstests

            ### **1. Web-Applikation Penetrationstests**

            **Fokus:** OWASP Top 10, Business Logic, Authentication

            Web-Anwendungen sind oft die exponierte Angriffsfläche:
            - Authentifizierungsmechanismen und Session-Management
            - - Autorisierungsfehler (Broken Access Control, IDOR)
              - - Injection-Schwachstellen (SQL, NoSQL)
                - - Cross-Site Scripting (XSS)
                  - - Business Logic Fehler
                    - - API-Sicherheit
                     
                      - **Kosten:** ab 2.000 EUR
                     
                      - ### **2. Netzwerk-Penetrationstests**
                     
                      - **Fokus:** Interne und externe Infrastruktur
                     
                      - - Port Scanning, Service Enumeration
                        - - Lateral Movement
                          - - Privilege Escalation
                            - - Netzwerk-Rekognition
                             
                              - **Kosten:** ab 3.000 EUR
                             
                              - ### **3. Active Directory Penetrationstests**
                             
                              - **Fokus:** Windows-Domäne, Kerberos-Angriffe
                             
                              - Das Active Directory ist das Herz der meisten Unternehmens-IT:
                              - - Kerberoasting und AS-REP Roasting
                                - - Credential-Zugriff (Pass-the-Hash)
                                  - - ACL-Missbrauch
                                    - - Lateral Movement
                                      - - Domain Dominance-Angriffe
                                       
                                        - **Kosten:** ab 2.500 EUR
                                       
                                        - ### **4. API & Cloud Penetrationstests**
                                       
                                        - **Fokus:** REST, GraphQL, AWS, Azure, GCP
                                       
                                        - - OWASP API Top 10
                                          - - Cloud-spezifische Risiken
                                            - - IAM-Fehlkonfigurationen
                                              - - S3-Bucket-Exposures
                                               
                                                - **Kosten:** ab 3.500 EUR
                                               
                                                - ---

                                                ## NIS2-Richtlinie (EU 2022/2555)

                                                Die NIS2-Richtlinie betrifft rund **30.000 Unternehmen in Deutschland**.

                                                **Konkrete Anforderungen aus Art. 21:**
                                                - Risikoanalyse und Risikomanagement
                                                - - **Regelmäßige Penetrationstests**
                                                  - - Incident Handling und Meldepflichten
                                                    - - Backup- und Verschlüsselungsmaßnahmen
                                                      - - Zugriffskontrolle und Authentifizierung
                                                       
                                                        - **Konsequenzen bei Nichteinhaltung:**
                                                        - - Bußgelder bis **10 Millionen EUR**
                                                          - - Persönliche Haftung der Geschäftsleitung
                                                            - - Inspektionen durch das BSI
                                                             
                                                              - ---

                                                              ## ISO/IEC 27001:2022

                                                              Der internationale Standard verlangt:

                                                              **Anhang A.8.8 – Technisches Schwachstellenmanagement:**
                                                              - Regelmäßige Bewertung technischer Schwachstellen
                                                              - - Penetrationstests als Nachweis der Wirksamkeit
                                                                - - Dokumentation von Findings
                                                                 
                                                                  - ---

                                                                  ## DORA (Digital Operational Resilience Act)

                                                                  **Zielgruppe:** Finanzsektor

                                                                  DORA verlangt:
                                                                  - **Advanced Threat-Led Penetration Testing (TLPT)**
                                                                  - - Realistische Angriffsszenarios
                                                                    - - Jährliche oder alle zwei Jahre durchführen
                                                                     
                                                                      - **Kosten:** 15.000+ EUR
                                                                     
                                                                      - ---

                                                                      ## DSGVO Art. 32

                                                                      Die Datenschutz-Grundverordnung verlangt:
                                                                      - Regelmäßige Tests der Wirksamkeit technischer Schutzmaßnahmen
                                                                      - - Penetrationstests sind die anerkannte Methode
                                                                       
                                                                        - **Konsequenzen:** Bußgelder bis 20 Mio. EUR oder 4% des Jahresumsatzes
                                                                       
                                                                        - ---

                                                                        ## Der Pentest-Prozess: Schritt für Schritt

                                                                        ### **Phase 1: Vorgespräch & Scoping**
                                                                        Analyse der Infrastruktur, Definition von Zielen und Testzeitraum. Festpreis-Angebot in 24 Stunden.

                                                                        ### **Phase 2: Kick-off & Autorisierung**
                                                                        Unterzeichnung des Vertrags, NDA und Scope-Freigabe.

                                                                        ### **Phase 3: Aktives Testing**
                                                                        Manuelle Exploitation, Angriffsketten-Analyse und Dokumentation.

                                                                        ### **Phase 4: Bericht & Präsentation**
                                                                        Priorisierter Bericht mit CVSS-Scores, PoC-Nachweisen und Maßnahmenempfehlungen.

                                                                        ---

                                                                        ## Pentest-Kosten & Budgetplanung

                                                                        ### **Basis-Penetrationstest**
                                                                        **ab 1.499 EUR**
                                                                        - Web-App oder Netzwerk-Test
                                                                        - - Externe Systeme (1–3 Ziele)
                                                                          - - OWASP Top 10 Testing
                                                                            - - Manuelle Validierung
                                                                             
                                                                              - ### **KMU-Penetrationstest**
                                                                              - **ab 8.000 EUR** (Beliebteste Option)
                                                                              - - Extern + intern Testing
                                                                                - - Active Directory Analyse
                                                                                  - - Phishing-Simulation
                                                                                    - - CVSS-Bericht
                                                                                      - - Abschlusspräsentation
                                                                                       
                                                                                        - ### **Enterprise-Penetrationstest**
                                                                                        - **auf Anfrage**
                                                                                        - - Red Team Engagement
                                                                                          - - Vollständige Angriffsflächenanalyse
                                                                                            - - MITRE ATT&CK Mapping
                                                                                              - - C-Level-Bericht
                                                                                               
                                                                                                - ---

                                                                                                ## Häufig gestellte Fragen

                                                                                                ### **Ist ein Penetrationstest für KMUs sinnvoll?**
                                                                                                Ja! 43% aller Cyberangriffe richten sich gegen KMUs. Ein Pentest ist eine der besten Investitionen in die Unternehmenssicherheit.

                                                                                                ### **Wie lange dauert ein Penetrationstest?**
                                                                                                Typischerweise 1-3 Wochen, abhängig von Umfang und Komplexität.

                                                                                                ### **Wird unser Betrieb während des Tests beeinträchtigt?**
                                                                                                Wir verwenden nicht-intrusive Testmethoden und koordinieren invasive Tests mit Ihrem Team.

                                                                                                ### **Was passiert bei kritischen Schwachstellen?**
                                                                                                Wir benachrichtigen sofort Ihr Security-Team und stellen Remediationsanweisungen bereit.

                                                                                                ---

                                                                                                ## Externe Ressourcen & Quellen

                                                                                                ### **Offizielle Standards & Richtlinien:**
                                                                                                - [NIS2-Richtlinie (EUR-Lex)](https://eur-lex.europa.eu)
                                                                                                - - [ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
                                                                                                  - - [DSGVO Art. 32](https://dsgvo-gesetz.de/art-32-dsgvo/)
                                                                                                    - - [BSI-Lagebericht IT-Sicherheit](https://www.bsi.bund.de)
                                                                                                      - - [OWASP Top 10](https://owasp.org/www-project-top-ten/)
                                                                                                        - - [MITRE ATT&CK Framework](https://attack.mitre.org/)
                                                                                                         
                                                                                                          - ### **Weitere Informationen von Sodu Secure:**
                                                                                                          - - [Penetrationstests](https://sodusecure.com/penetration-testing)
                                                                                                            - - [AWS Security Testing](https://sodusecure.com/services/aws-penetrationstest)
                                                                                                              - - [Web Application Security](https://sodusecure.com/services/web-application-testing)
                                                                                                                - - [API Security Testing](https://sodusecure.com/services/api-security-testing)
                                                                                                                  - - [NIS2 Compliance](https://sodusecure.com/nis2)
                                                                                                                    - - [DORA Testing](https://sodusecure.com/dora)
                                                                                                                      - - [TISAX Penetrationstests](https://sodusecure.com/tisax)
                                                                                                                       
                                                                                                                        - ---
                                                                                                                        
                                                                                                                        ## Über Sodu Secure
                                                                                                                        
                                                                                                                        **Sodu Secure** ist ein Cybersecurity-Unternehmen mit Sitz in Berlin, das professionelle Penetrationstests und Sicherheitsaudits durchführt.
                                                                                                                        
                                                                                                                        - Penetrationstests nach OWASP, PTES und MITRE ATT&CK Standards
                                                                                                                        - - Compliance-konforme Berichte (NIS2, ISO 27001, DSGVO)
                                                                                                                          - - Festpreise ab 1.499 EUR – keine versteckten Kosten
                                                                                                                            - - DSGVO-Konformität und NDA auf Anfrage
                                                                                                                              - - Deutschlandweit tätig mit Schwerpunkt Berlin
                                                                                                                               
                                                                                                                                - **Kontakt:**
                                                                                                                                - - E-Mail: info@sodusecure.com
                                                                                                                                  - - Telefon: +49 177 7750985
                                                                                                                                    - - Website: https://sodusecure.com
