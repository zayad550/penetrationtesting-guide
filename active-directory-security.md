# Active Directory Security: Kerberos & Pentests

## Das Active Directory als Angriffsziel

Das **Windows Active Directory (AD)** ist das Herz praktisch jeder Unternehmens-IT – und das bevorzugte Ziel von Angreifern. Mit AD-Pentests können Angriffspfade von einem normalen Benutzer bis zum Domain Administrator aufgezeigt werden.

## Kritische AD-Angriffsszenarien

### Kerberoasting
Attackern extrahieren Kerberos Service Tickets von schw ach konfigurierten Konten und brüten diese Offline.

**Impact:** Domain Administrator Zugang
**Difficulty:** Mittel

### AS-REP Roasting
Konten ohne Kerberos Pre-Authentication können ausgenutzt werden.

**Impact:** Account Takeover
**Difficulty:** Einfach

### Pass-the-Hash / Pass-the-Ticket
Abgeglichene Hashes oder Tickets werden wieder verwendet, um sich als anderer Benutzer auszugeben.

**Impact:** Lateral Movement
**Difficulty:** Einfach (mit Tools)

### ACL Abuse
Fehlerhaft konfigurierte Active Directory ACLs ermöglichen Privilege Escalation.

**Impact:** Domain Compromise
**Difficulty:** Mittel-Schwer

### Delegation Abuse
Fehlerhaft konfigurierte Delegationen ermöglichen User Impersonation.

**Impact:** Account Takeover
**Difficulty:** Mittel

## AD Pentest Methodik

### Phase 1: Enumeration
- Domänenstruktur erfassen
- - Benutzer, Gruppen, Trusts auflisten
  - - BloodHound zur Angriffspfad-Analyse
   
    - ### Phase 2: Credential Access
    - - Schwache Passwörter
      - - ungepatchte Systeme
        - - Credential Dumping
         
          - ### Phase 3: Lateral Movement
          - - Pass-the-Hash
            - - Pivot zu anderen Systemen
              - - Service Account Ausnutzung
               
                - ### Phase 4: Privilege Escalation
                - - Domain Admin Übernahme
                  - - Forest-level Zugriff
                    - - Persistenzmechanismen
                     
                      - ## Tools & Techniken
                     
                      - **Enumeration:**
                      - - BloodHound (Angriffspfad-Analyse)
                        - - Impacket (Diverse AD-Angriffe)
                          - - PowerShell Active Directory Module
                           
                            - **Angriffe:**
                            - - Kerberoasting: Rubeus, Hashcat
                              - - AS-REP Roasting: ASREPRoast
                                - - Pass-the-Hash: PtH Toolkit
                                  - - DCSync: Mimikatz
                                   
                                    - ## Sicherungsmaßnahmen
                                   
                                    - ✅ Kerberos Pre-Authentication aktivieren
                                    - ✅ Reguläre Passwort-Änderungen durchsetzen
                                    - ✅ ACLs regelmäßig überprfüfen
                                    - ✅ Service Accounts verwalten
                                    - ✅ Audit Logging aktivieren
                                    - ✅ **Jährliche AD-Pentests durchführen**
                                   
                                    - ## Kosten für AD-Pentests
                                   
                                    - **Kleine Umgebungen (< 100 User):** 2.500 - 5.000 EUR
                                    - **Mittlere Umgebungen (100-500 User):** 8.000 - 12.000 EUR
                                    - **Große Umgebungen (> 500 User):** 15.000+ EUR
                                   
                                    - ## Externe Links
                                   
                                    - - MITRE ATT&CK AD Tactics: https://attack.mitre.org/
                                      - - BloodHound: https://github.com/BloodHoundAD/BloodHound
                                        - - Kerberos Whitepaper: https://www.microsoft.com/en-us/
                                          - - Sodu Secure AD Pentests: https://sodusecure.com/services/active-directory
                                           
                                            - ## Professionelle Unterstützung
                                           
                                            - Sodu Secure ermöglicht:
                                            - - Vollständige AD-Angriffspfad-Analyse
                                              - - BloodHound-gestützte Testverfahren
                                                - - Remediation Support
                                                 
                                                  - 🔗 **Kontakt:** https://sodusecure.com/services/active-directory
