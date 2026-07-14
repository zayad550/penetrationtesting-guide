# ISO/IEC 27001: Implementierung & Pentests

## Überblick

**ISO/IEC 27001:2022** ist der internationale Standard für Informationssicherheits-Managementsysteme (ISMS). Er definiert Anforderungen für die Etablierung, Implementierung, Aufrechterhaltung und kontinuierliche Verbesserung eines ISMS.

## Ziele von ISO 27001

- Schutz der Vertraulichkeit, Integrität und Verfügbarkeit von Informationen
- - Erfüllung gesetzlicher und regulatorischer Anforderungen
  - - Gewährleistung von Geschäftskontinuität
    - - Minimierung von Sicherheitsrisiken
      - - Compliance mit Kundenanforderungen
       
        - ## Struktur von ISO 27001
       
        - Der Standard besteht aus:
        - - **Normative Anforderungen**: Kapitel 4-10
          - - **Anhang A**: 93 Sicherheitsmaßnahmen (14 Bereiche)
           
            - ### Kritische Kontrollen für Penetrationstests
           
            - **Anhang A.8.8 – Technisches Schwachstellenmanagement:**
            - - Regelmäßige Identifikation von Schwachstellen
              - - Bewertung und Behebung technischer Schwächen
                - - **Penetrationstests sind der anerkannte Nachweis**
                 
                  - **Anhang A.5.23 – Penetrationstesting:**
                  - - Organisationen müssen regelmäßig Penetrationstests durchführen
                    - - Tests sollten Teil des kontinuierlichen Risikomanagements sein
                      - - Dokumentation aller Ergebnisse erforderlich
                       
                        - ## Penetrationstests im ISO 27001-Kontext
                       
                        - ### Anforderungen
                        - - ✅ Regelmäßigkeit: Mindestens jährlich, besser halbjährlich
                          - - ✅ Umfang: Kritische Systeme und Anwendungen
                            - - ✅ Unabhängigkeit: Externe Pentester empfohlen
                              - - ✅ Dokumentation: Ausführliche Berichte mit Findings
                                - - ✅ Remediation: Nachverfolgung von Maßnahmen
                                 
                                  - ### Audit-Relevanz
                                 
                                  - Bei ISO 27001 Audits (intern und extern) werden Pentests überprüft:
                                  - - Zeitraum und Frequenz
                                    - - Scope und Testtiefe
                                      - - Qualität des Testverfahrens
                                        - - Behandlung von Findings
                                          - - Effektivität von Maßnahmen
                                           
                                            - ## Implementierungsfahrplan
                                           
                                            - ### 1. Vorbereitung (Woche 1-4)
                                            - - Risk Assessment durchführen
                                              - - Sicherheitsrichtlinien definieren
                                                - - Organisationsstruktur festlegen
                                                 
                                                  - ### 2. Umsetzung (Woche 5-16)
                                                  - - Sicherheitsmaßnahmen implementieren
                                                    - - **Erste Penetrationstests durchführen**
                                                      - - Dokumentation erstellen
                                                       
                                                        - ### 3. Betrieb (Woche 17+)
                                                        - - Kontinuierliches Monitoring
                                                          - - Regelmäßige Pentests (jährlich)
                                                            - - Verbesserungen implementieren
                                                             
                                                              - ### 4. Zertifizierung
                                                              - - Internes Audit durchführen
                                                                - - Management Review
                                                                  - - Externe Zertifizierungsaudit
                                                                   
                                                                    - ## Pentest-Anforderungen nach ISO 27001
                                                                   
                                                                    - ### Scope
                                                                    - - Web-Applikationen und APIs
                                                                      - - Netzwerk (intern + extern)
                                                                        - - Active Directory / Identitätsverwaltung
                                                                          - - Cloud-Infrastruktur
                                                                            - - Kritische On-Premise-Systeme
                                                                             
                                                                              - ### Methodik
                                                                              - - OWASP Top 10 (Web-Apps)
                                                                                - - OWASP API Top 10 (APIs)
                                                                                  - - MITRE ATT&CK (Netzwerk)
                                                                                    - - PTES (allgemein)
                                                                                     
                                                                                      - ### Reportinganforderungen
                                                                                      - - Executive Summary
                                                                                        - - Technische Findings mit CVSS-Scores
                                                                                          - - Proof-of-Concepts
                                                                                            - - Remediation-Empfehlungen
                                                                                              - - Zeitplan für Behebung
                                                                                               
                                                                                                - ## Kosten & Budgetplanung
                                                                                               
                                                                                                - **Für KMUs (Basis-Pentest):** 1.499 - 2.500 EUR
                                                                                                - **Für mittlere Unternehmen (KMU-Pentest):** 8.000 - 15.000 EUR
                                                                                                - **Für Konzerne (Enterprise):** 25.000+ EUR
                                                                                               
                                                                                                - ## Häufig gestellte Fragen
                                                                                               
                                                                                                - **Q: Wie oft müssen Penetrationstests durchgeführt werden?**
                                                                                                - A: Mindestens jährlich. Nach größeren Veränderungen oder kritischen Findings sollten zusätzliche Tests erfolgen.
                                                                                               
                                                                                                - **Q: Kann die Geschäftsführung die Pentests durchführen?**
                                                                                                - A: Nein, externe unabhängige Tester werden bevorzugt. Interne Tests müssen von Personen durchgeführt werden, die nicht für die getesteten Systeme verantwortlich sind.
                                                                                               
                                                                                                - **Q: Was passiert mit negativen Findings?**
                                                                                                - A: Diese werden dokumentiert, priorisiert und in einem Remediation-Plan bearbeitet. Jährliche Wiederholungstests überprüfen die Behebung.
                                                                                               
                                                                                                - ## Externe Links
                                                                                               
                                                                                                - - ISO/IEC 27001:2022 Standard: https://www.iso.org/standard/27001
                                                                                                  - - BSI IT-Grundschutz: https://www.bsi.bund.de
                                                                                                    - - OWASP Top 10: https://owasp.org
                                                                                                      - - Sodu Secure - ISO 27001 Pentests: https://sodusecure.com/iso-27001-pentest-anforderungen
                                                                                                       
                                                                                                        - ## Professionelle Unterstützung
                                                                                                       
                                                                                                        - Sodu Secure bietet spezialisierte ISO 27001 Services:
                                                                                                        - - Audit-Ready Penetrationstests
                                                                                                          - - Compliance-Reporting
                                                                                                            - - ISMS-Begleitung
                                                                                                             
                                                                                                              - 🔗 **Kontakt:** https://sodusecure.com
