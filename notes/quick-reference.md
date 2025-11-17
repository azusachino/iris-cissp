# CISSP Quick Reference Guide

## (ISC)² Code of Ethics - MEMORIZE THIS!

### The Four Canons
1. **Protect society, the common good, necessary public trust and confidence, and the infrastructure**
   - Society comes first
   - Public safety is paramount

2. **Act honorably, honestly, justly, responsibly, and legally**
   - Personal integrity
   - Professional conduct

3. **Provide diligent and competent service to principals**
   - Serve your organization/clients well
   - Maintain competence

4. **Advance and protect the profession**
   - Help others in the profession
   - Avoid actions that harm the profession

**Priority Order:** Society → Ethics → Principals → Profession

---

## "FIRST" Priority Questions

When a question asks what to do FIRST, use this order:

1. **Life safety** - Protect human life (ALWAYS #1)
2. **Assess the situation** - Understand before acting
3. **Contain the damage** - Limit the impact
4. **Preserve evidence** - For investigation/forensics
5. **Resume operations** - Business continuity

---

## CIA Triad

- **Confidentiality**: Preventing unauthorized disclosure
- **Integrity**: Preventing unauthorized modification
- **Availability**: Ensuring authorized access when needed

**Security Models:**
- Bell-LaPadula: Confidentiality (No read up, no write down)
- Biba: Integrity (No write up, no read down)
- Clark-Wilson: Integrity (Well-formed transactions)

---

## Access Control Models

### DAC (Discretionary Access Control)
- Owner decides access
- Example: File permissions in Windows/Linux
- Flexible but less secure

### MAC (Mandatory Access Control)
- System enforces based on labels
- Example: Military classification systems
- Very secure but inflexible

### RBAC (Role-Based Access Control)
- Access based on role/job function
- Example: Corporate systems
- Balance of security and usability

### ABAC (Attribute-Based Access Control)
- Access based on attributes (user, resource, environment)
- Most flexible and fine-grained

---

## Risk Management Formulas

### Key Formulas
- **SLE** (Single Loss Expectancy) = Asset Value × Exposure Factor
- **ALE** (Annual Loss Expectancy) = SLE × ARO
- **ARO** (Annualized Rate of Occurrence) = # of times per year

### Example:
- Asset Value: $1,000,000
- Exposure Factor: 30%
- ARO: 0.1 (once every 10 years)
- SLE = $1,000,000 × 0.30 = $300,000
- ALE = $300,000 × 0.1 = $30,000

**Safeguard Evaluation:**
- Benefit = (ALE before safeguard) - (ALE after safeguard) - (Annual cost of safeguard)

---

## BC/DR Terminology

- **RTO** (Recovery Time Objective): Maximum acceptable downtime
- **RPO** (Recovery Point Objective): Maximum acceptable data loss
- **MTBF** (Mean Time Between Failures): Average time between failures
- **MTTR** (Mean Time To Repair): Average time to repair

### Recovery Sites
- **Hot Site**: Fully equipped, ready immediately (most expensive)
- **Warm Site**: Partially equipped, ready in hours/days
- **Cold Site**: Space only, ready in weeks (least expensive)
- **Mobile Site**: Portable, self-contained
- **Cloud Site**: Virtual, scalable

---

## Cryptography Quick Reference

### Symmetric Encryption
- **Same key** for encryption and decryption
- Fast, efficient for large data
- **Examples**: AES, DES, 3DES, Blowfish
- **Key Distribution Problem**: How to share the key securely

### Asymmetric Encryption
- **Two keys**: Public and private
- Slower, used for key exchange and signatures
- **Examples**: RSA, ECC, Diffie-Hellman
- **Uses**: Digital signatures, key exchange

### Hashing
- **One-way** function
- Fixed output length
- **Examples**: SHA-256, SHA-3, MD5 (deprecated)
- **Uses**: Integrity verification, passwords

### Digital Signatures
- Hash + Private key encryption
- Provides: Authentication, non-repudiation, integrity

---

## OSI Model (7 Layers)

| Layer | Name | Protocols/Devices | Function |
|-------|------|-------------------|----------|
| 7 | Application | HTTP, FTP, SMTP | User interface |
| 6 | Presentation | SSL/TLS, JPEG | Data formatting |
| 5 | Session | NetBIOS, RPC | Connection management |
| 4 | Transport | TCP, UDP | End-to-end communication |
| 3 | Network | IP, ICMP, Routers | Routing |
| 2 | Data Link | Ethernet, Switches | Frame delivery |
| 1 | Physical | Cables, Hubs | Physical transmission |

**Mnemonic**: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

---

## Authentication Factors

### Three Main Factors
1. **Something you know** - Password, PIN
2. **Something you have** - Token, smart card
3. **Something you are** - Biometrics (fingerprint, iris)

### Additional Factors
4. **Somewhere you are** - Location-based
5. **Something you do** - Typing patterns, gait

**MFA** (Multi-Factor Authentication): Using 2+ different factor types

---

## Biometric Errors

- **FAR** (False Acceptance Rate): Unauthorized user accepted (Type II error)
- **FRR** (False Rejection Rate): Authorized user rejected (Type I error)
- **CER** (Crossover Error Rate): Where FAR = FRR (accuracy measure)

**Lower CER = Better system**

---

## Security Testing Types

### Vulnerability Assessment
- Identifies vulnerabilities
- No exploitation
- Automated scanning
- Lower risk

### Penetration Testing
- Attempts to exploit vulnerabilities
- Simulates real attack
- Manual + automated
- Higher risk, higher value

**Types:**
- **Black Box**: No knowledge
- **White Box**: Full knowledge
- **Gray Box**: Partial knowledge

---

## Incident Response Phases

1. **Preparation** - Plans, tools, training
2. **Detection & Analysis** - Identify and assess
3. **Containment** - Short-term and long-term
4. **Eradication** - Remove threat
5. **Recovery** - Restore systems
6. **Lessons Learned** - Post-incident review

**Alternative Model (NIST):**
Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident Activity

---

## SDLC Models

### Waterfall
- Linear, sequential
- Phases: Requirements → Design → Implementation → Testing → Maintenance
- Rigid, hard to change

### Agile
- Iterative, incremental
- Flexible, adaptive
- Sprints/iterations
- DevOps friendly

### Spiral
- Risk-driven
- Iterative with risk analysis
- Combines waterfall and prototyping

---

## OWASP Top 10 (2021)

1. **Broken Access Control**
2. **Cryptographic Failures**
3. **Injection** (SQL, XSS, etc.)
4. **Insecure Design**
5. **Security Misconfiguration**
6. **Vulnerable and Outdated Components**
7. **Identification and Authentication Failures**
8. **Software and Data Integrity Failures**
9. **Security Logging and Monitoring Failures**
10. **Server-Side Request Forgery (SSRF)**

---

## Network Attacks

- **DoS/DDoS**: Denial of Service
- **MITM**: Man-in-the-Middle
- **Replay**: Retransmitting valid data
- **Spoofing**: Impersonating (IP, DNS, ARP, etc.)
- **Session Hijacking**: Taking over active session
- **Phishing**: Social engineering via email
- **Pharming**: DNS poisoning/redirection

---

## Firewall Types

- **Packet Filtering**: Layer 3/4, stateless
- **Stateful Inspection**: Tracks connection state
- **Application/Proxy**: Layer 7, deep inspection
- **Next-Gen (NGFW)**: IPS, application awareness, threat intelligence

---

## Common Ports

| Port | Protocol | Service |
|------|----------|---------|
| 20/21 | FTP | File Transfer (20: data, 21: control) |
| 22 | SSH | Secure Shell |
| 23 | Telnet | Unsecure remote access |
| 25 | SMTP | Email sending |
| 53 | DNS | Domain Name System |
| 80 | HTTP | Web traffic |
| 110 | POP3 | Email retrieval |
| 143 | IMAP | Email retrieval |
| 443 | HTTPS | Secure web traffic |
| 3389 | RDP | Remote Desktop Protocol |

---

## Security Principles

### Defense in Depth
- Multiple layers of security
- No single point of failure
- "Swiss cheese model"

### Least Privilege
- Minimum necessary access
- Need-to-know basis
- Reduces risk of compromise

### Separation of Duties
- No single person has complete control
- Prevents fraud and errors
- Multiple people required for critical tasks

### Fail-Safe/Fail-Secure
- **Fail-safe**: Defaults to open (availability priority)
- **Fail-secure**: Defaults to closed (security priority)

---

## Legal and Regulatory

### Key Laws and Regulations
- **GDPR**: EU data protection
- **HIPAA**: US healthcare data
- **SOX**: US financial reporting
- **FERPA**: US education records
- **PCI DSS**: Payment card industry

### Data Classification (Government)
- **Top Secret**: Grave damage
- **Secret**: Serious damage
- **Confidential**: Damage
- **Unclassified**: No damage

### Data Classification (Corporate)
- **Confidential/Proprietary**
- **Private/Internal**
- **Public**

---

## Change Management

1. **Request** - Submit change request
2. **Review** - Evaluate impact and risk
3. **Approve** - Get authorization
4. **Test** - Test in non-production
5. **Implement** - Execute the change
6. **Document** - Record the change
7. **Review** - Post-implementation review

---

## Exam Strategy Reminders

### The Managerial Mindset
- Think like a CISO, not a technician
- Choose the "BEST" answer (all may be correct)
- Consider business impact
- Focus on risk management
- Balance security with usability

### Common Traps
- Don't overthink
- Avoid the most technical answer
- Choose proactive over reactive
- Prefer policy/process over technology alone

### Time Management
- ~1.5-2 minutes per question
- Don't spend > 3 minutes on any question
- You can't go back (CAT format)
- Take breaks if needed

---

## Last-Minute Reminders

**Day Before Exam:**
- Review Code of Ethics
- Review "FIRST" priorities
- Review CIA Triad basics
- NO new material
- Get good sleep!

**Exam Day:**
- Arrive early
- Stay calm
- Read questions carefully
- Eliminate wrong answers
- Trust your preparation

---

**You've got this! Trust your preparation and think like a manager! 🔐**
