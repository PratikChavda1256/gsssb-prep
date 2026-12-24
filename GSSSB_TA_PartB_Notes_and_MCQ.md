# GSSSB Technical Assistant (456/202627) - Part-B ઝડપી નોટ્સ + MCQ

Part-B = 120 પ્રશ્ન / 120 ગુણ, નેગેટિવ ¼. અહીં ફક્ત નવા/ઓછા પરિચિત ટોપિક છે (e-Gov, Gujarat/Central initiatives, Cyber, Cloud/DC, Networks, Analytics, Emerging Tech).
Programming, DBMS, SE જેવા રોજિંદા વિષયો માટે docx plan અનુસરો.

---

## 1. e-Governance

- **Types:** G2G (સરકાર-સરકાર), G2C (નાગરિક), G2B (business), G2E (કર્મચારી), B2C.
- **NeGP** 2006 માં શરૂ. **e-Kranti** = NeGP 2.0 (Digital India હેઠળ). **Digital India** 1 જુલાઈ 2015.
- **NeGD** = MeitY હેઠળ નેશનલ ઇ-ગવર્નન્સ ડિવિઝન (DigiLocker, UMANG, API Setu, OGD વગેરે ચલાવે).
- **MMP** = Mission Mode Projects (દા.ત. Passport, Income Tax, MCA21, e-Courts).
- **DigiLocker**: ડિજિટલ documents (Aadhaar-linked). **Entity Locker**: સંસ્થાઓ માટે.
- **eSign**: Aadhaar e-KYC/OTP આધારિત ઓનલાઇન સહી. **Digital Signature**: PKI + DSC (Class 2/3), IT Act હેઠળ કાયદેસર.
- **UPI** (NPCI), **AePS** = Aadhaar Enabled Payment System, **NETC** = National Electronic Toll Collection (FASTag).
- **DPI** (Digital Public Infrastructure) = Aadhaar (identity) + UPI (payment) + DigiLocker/Data Empowerment (data).
- **UMANG** = Unified Mobile Application for New-age Governance. **API Setu** = સરકારી APIs નું ઇન્ટિગ્રેશન પ્લેટફોર્મ.
- **OGD** = data.gov.in (Open Government Data). **Open API Policy** = સરકારી સિસ્ટમ વચ્ચે open APIs.
- **IndEA** = India Enterprise Architecture. **MDDS** = Metadata and Data Standards. **ServicePlus** = ઇ-સેવા ડિલિવરી ફ્રેમવર્ક (NIC).
- **EDI** = Electronic Data Interchange. **Interoperability** = જુદી સિસ્ટમ વચ્ચે ડેટા વિનિમય.
- **COBIT** = IT governance framework (ISACA). **ITIL** = IT service management.
- **Grievance redressal**: CPGRAMS (કેન્દ્ર), SWAGAT (ગુજરાત).
- **Accessibility**: GIGW (Guidelines for Indian Government Websites), WCAG.

## 2. Gujarat અને Central IT/ITeS initiatives

| નામ | શું છે |
|---|---|
| SWAGAT | State Wide Attention on Grievances by Application of Technology. મુખ્યમંત્રી ઓનલાઇન ફરિયાદ નિવારણ (2003) |
| GSWAN | Gujarat State Wide Area Network. રાજ્યનું સરકારી નેટવર્ક (તાલુકા સુધી) |
| GSDC | Gujarat State Data Centre, ગાંધીનગર |
| AnyROR | Any Record of Rights. 7/12, 8-અ ના જમીન રેકોર્ડ ઓનલાઇન |
| iKhedut | ખેડૂતો માટે યોજનાઓનું પોર્ટલ |
| e-Gram Vishwagram | ગ્રામ પંચાયતમાં ઇન્ટરનેટ/કિઓસ્ક, નાગરિક સેવા |
| eOlakh | જન્મ-મરણ નોંધણી ઓનલાઇન |
| eSarkar | ઇ-ઓફિસ / ફાઇલ મેનેજમેન્ટ |
| IFMS | Integrated Financial Management System |
| RoW Gujarat | Right of Way પોર્ટલ (કેબલ/ટાવર પરવાનગી) |
| Jan Seva Kendra | નાગરિક સેવાનું કેન્દ્ર |
| Digital Gujarat | રાજ્યની સેવાઓ/સ્કોલરશીપનું પોર્ટલ |
| BharatNet | ગ્રામ પંચાયતો સુધી ઓપ્ટિકલ ફાઇબર બ્રોડબેન્ડ |
| ONDC | Open Network for Digital Commerce |
| MeghRaj (GI Cloud) | સરકારી ક્લાઉડ, GCC = Government Community Cloud |

- **નીતિઓ:** Gujarat IT/ITeS Policy 2022-27, Gujarat Science-Technology-Innovation Policy, National AI Mission.
- **સંસ્થાઓ:** MeitY (કેન્દ્રીય મંત્રાલય), NIC (સરકારી IT infra), NeGD, CERT-In, C-DAC (R&D, supercomputer PARAM), STPI (Software Technology Parks of India), DST, GIL (Gujarat Informatics Ltd).

## 3. Computer Networks

- **OSI 7 layers:** Physical, Data Link, Network, Transport, Session, Presentation, Application. **TCP/IP:** 4 layers.
- **Devices:** Hub (L1), Switch/Bridge (L2), Router (L3), Gateway (બધા layers).
- **Topology:** Bus, Star, Ring, Mesh, Tree, Hybrid.
- **Ports:** HTTP 80, HTTPS 443, FTP 21, SSH 22, Telnet 23, SMTP 25, DNS 53, DHCP 67/68, POP3 110, IMAP 143.
- **IPv4** = 32 bit, **IPv6** = 128 bit. **NAT** = private IP થી public IP. **DHCP** = IP આપોઆપ આપે. **DNS** = નામ થી IP.
- **VLAN** = switch પર logical વિભાજન. **VPN** = જાહેર નેટવર્ક પર સુરક્ષિત ટનલ.
- **Media:** Twisted pair, Coaxial, Optical fibre (સૌથી ઝડપી, EMI-મુક્ત).
- **Cellular:** 2G = GSM/CDMA, 3G, 4G = LTE (IP આધારિત), 5G (ઓછી latency, મોટી bandwidth).
- **Wi-Fi:** IEEE 802.11. **Ethernet:** 802.3. **Bluetooth:** 802.15.
- **SDN** = control plane અને data plane અલગ.

## 4. Cyber Security

- **CIA Triad:** Confidentiality, Integrity, Availability.
- **Attacks:** Malware, Ransomware (ફાઇલ encrypt કરી ખંડણી), Phishing, Social engineering, Botnet, DDoS, Brute force/dictionary.
- **Encryption:** Symmetric (AES, DES, એક જ key), Asymmetric (RSA, public+private key). **Hash:** SHA-256, MD5 (one-way).
- **PKI:** CA, Digital certificate (X.509), public/private key.
- **Auth** = તમે કોણ છો. **Authorization** = શું કરી શકો. **MFA/2FA** = એક કરતા વધુ પરિબળ.
- **Firewall** = traffic filter. **IDS** = ચેતવણી આપે. **IPS** = રોકે પણ.
- **SOC** = Security Operations Centre. **SIEM** = log collection + correlation. **VAPT** = Vulnerability Assessment + Penetration Testing.
- **Zero Trust** = "never trust, always verify".
- **OWASP Top 10** = વેબ એપ્લિકેશનની ટોચની 10 સુરક્ષા ખામી (Injection, Broken Access Control, XSS વગેરે).
- **સંસ્થાઓ:** CERT-In (MeitY, 2004), NIC-CERT, NCCC (National Cyber Coordination Centre), NCIIPC (critical information infrastructure), CSK = Cyber Swachhta Kendra (botnet/malware સફાઈ), I4C = Indian Cyber Crime Coordination Centre (MHA).
- **કાયદા:** IT Act 2000 (સુધારો 2008), DPDP Act 2023 (Digital Personal Data Protection), National Cyber Security Policy 2013.
- **સાયબર ક્રાઇમ હેલ્પલાઇન:** 1930, cybercrime.gov.in.

## 5. Data Centre અને Cloud

- **Storage:** DAS (સીધું જોડાયેલ), NAS (file-level, network), SAN (block-level, ઝડપી fibre channel).
- **RPO** = કેટલા સમયનો ડેટા ગુમાવવો સ્વીકાર્ય. **RTO** = સેવા કેટલા સમયમાં પાછી ચાલુ.
- **HA** = Availability વધારે. **DR** = આફત પછી પુનઃપ્રાપ્તિ. **BCP** = Business Continuity Plan.
- **Virtualization:** Hypervisor Type-1 (bare metal: ESXi, Hyper-V, KVM), Type-2 (hosted: VirtualBox).
- **Containers** (Docker) OS kernel વહેંચે, VM કરતા હળવા. **Kubernetes** = container orchestration.
- **Cloud models:** IaaS, PaaS, SaaS. **Deployment:** Public, Private, Hybrid, Multi-cloud.
- **Data Sovereignty** = ડેટા જે દેશમાં છે તે દેશના કાયદાને આધીન.
- **Prometheus/Grafana** = monitoring/visualization.
- **Edge computing** = ડેટા સ્ત્રોતની નજીક પ્રોસેસ. **SDDC** = software-defined data centre.

## 6. Data Analytics

- **Data types:** Structured, Semi-structured (JSON/XML), Unstructured.
- **Analytics:** Descriptive (શું થયું), Diagnostic (કેમ), Predictive (શું થશે), Prescriptive (શું કરવું).
- **OLTP** = રોજિંદા transactions, normalized. **OLAP** = analysis, data warehouse, denormalized.
- **Schema:** Star (એક fact + dimension), Snowflake (normalized dimensions), Fact Constellation (ઘણા facts).
- **ETL** = Extract-Transform-Load (પહેલા transform). **ELT** = load પછી transform (data lake/cloud).
- **Big Data 5Vs:** Volume, Velocity, Variety, Veracity, Value.
- **Data Lake** = raw data. **Data Warehouse** = structured, curated.
- **BI** = ડેટા થી insights. **DSS** = નિર્ણય સહાય. **MIS** = Management Information System.

## 7. Emerging Tech

- **AI** (Narrow/General), **ML** (Supervised, Unsupervised, Reinforcement), **GenAI/LLM** (text generate), **Prompt engineering**, **Hallucination** = ખોટો પણ વિશ્વાસપૂર્વક જવાબ.
- **XAI** = Explainable AI. **Responsible AI** = fairness, transparency, accountability.
- **Agentic AI** = લક્ષ્ય માટે જાતે પગલાં લેતા AI agents.
- **Blockchain:** distributed ledger, hash થી જોડાયેલા blocks, consensus (PoW, PoS), Smart contract.
- **IoT:** sensors, gateway, protocols MQTT/CoAP. **HPC:** PARAM સુપરકમ્પ્યુટર, National Supercomputing Mission (C-DAC).
- **Quantum:** qubit (superposition, entanglement), National Quantum Mission.
- **Federated learning** = ડેટા ફરતો નથી, ફક્ત model updates. **PETs** = privacy enhancing tech (differential privacy, homomorphic encryption).
- **Spatial computing:** GIS, Digital Twin, AR (વાસ્તવિક+ડિજિટલ), VR (પૂર્ણ virtual), MR.

---

## MCQ practice (જવાબો નીચે)

1. NeGP ની શરૂઆત કયા વર્ષે થઈ? (a) 2000 (b) 2006 (c) 2010 (d) 2015
2. e-Kranti કયો કાર્યક્રમ છે? (a) NeGP 2.0 (b) UMANG (c) BharatNet (d) GSWAN
3. G2E નો અર્થ? (a) સરકાર-નાગરિક (b) સરકાર-કર્મચારી (c) સરકાર-business (d) સરકાર-સરકાર
4. DigiLocker શેના માટે છે? (a) ડિજિટલ documents સંગ્રહ (b) ટોલ (c) નેટવર્ક (d) ચુકવણી
5. UPI કોણ ચલાવે છે? (a) RBI (b) NPCI (c) NIC (d) SEBI
6. NETC શું છે? (a) National Electronic Toll Collection (b) Network Control (c) National E-Tender Cell (d) કોઈ નહીં
7. SWAGAT શેના માટે? (a) ખેડૂતો (b) ફરિયાદ નિવારણ (c) જમીન રેકોર્ડ (d) ટેક્સ
8. AnyROR શું દર્શાવે? (a) જમીનના રેકોર્ડ (b) ખેડૂત યોજના (c) જન્મ-મરણ (d) ફાઇલ
9. GSWAN શું છે? (a) રાજ્ય WAN નેટવર્ક (b) ડેટા સેન્ટર (c) પોર્ટલ (d) ક્લાઉડ
10. iKhedut કોના માટે? (a) વિદ્યાર્થી (b) ખેડૂત (c) કર્મચારી (d) વેપારી
11. MeghRaj શું છે? (a) સરકારી ક્લાઉડ (b) UPI (c) સેન્સર (d) એન્ટીવાયરસ
12. BharatNet શેના માટે? (a) ગ્રામ બ્રોડબેન્ડ (b) ચુકવણી (c) ટોલ (d) મેપ
13. ONDC નું પૂરું નામ? (a) Open Network for Digital Commerce (b) Online Digital Cloud (c) Open Node DC (d) કોઈ નહીં
14. MDDS શું છે? (a) Metadata and Data Standards (b) Mobile Data Service (c) Main Digital Data Store (d) કોઈ નહીં
15. OSI model માં કેટલા layers? (a) 4 (b) 5 (c) 7 (d) 9
16. Router કયા layer પર? (a) 1 (b) 2 (c) 3 (d) 7
17. IPv6 કેટલા bit? (a) 32 (b) 64 (c) 128 (d) 256
18. HTTPS નો default port? (a) 80 (b) 443 (c) 21 (d) 25
19. DNS નું કામ? (a) નામ થી IP (b) IP ફાળવણી (c) email (d) ફાઇલ ટ્રાન્સફર
20. DHCP નું કામ? (a) IP આપોઆપ ફાળવવું (b) નામ ઉકેલવું (c) encryption (d) routing
21. સૌથી ઝડપી અને EMI-મુક્ત માધ્યમ? (a) Coaxial (b) Twisted pair (c) Optical fibre (d) Wi-Fi
22. Wi-Fi નું IEEE ધોરણ? (a) 802.3 (b) 802.11 (c) 802.15 (d) 802.5
23. CIA Triad માં C = ? (a) Control (b) Confidentiality (c) Cloud (d) Cryptography
24. ખંડણી માટે ફાઇલ encrypt કરે તે? (a) Phishing (b) Ransomware (c) Spyware (d) Worm
25. Symmetric encryption નું ઉદાહરણ? (a) RSA (b) AES (c) SHA-256 (d) ECC
26. One-way function? (a) Hash (b) AES (c) RSA (d) કોઈ નહીં
27. IPS અને IDS વચ્ચે ફરક? (a) IPS હુમલો રોકે છે (b) IDS રોકે છે (c) સરખા (d) કોઈ નહીં
28. SIEM શું કરે? (a) log collection અને correlation (b) backup (c) cooling (d) routing
29. Zero Trust નો સિદ્ધાંત? (a) Never trust, always verify (b) Trust internal (c) Trust VPN (d) કોઈ નહીં
30. CERT-In કયા મંત્રાલય હેઠળ? (a) MHA (b) MeitY (c) Finance (d) Defence
31. Cyber Swachhta Kendra શેના માટે? (a) botnet/malware સફાઈ (b) UPI (c) ટેક્સ (d) મેપ
32. DPDP Act કયા વર્ષનો? (a) 2000 (b) 2013 (c) 2023 (d) 2008
33. I4C કયા વિભાગ હેઠળ? (a) MHA (b) MeitY (c) RBI (d) DST
34. SAN કેવો storage? (a) block-level (b) file-level (c) tape (d) cloud
35. RPO શું દર્શાવે? (a) સ્વીકાર્ય ડેટા ગુમાવવાનો સમય (b) પુનઃપ્રાપ્તિ સમય (c) bandwidth (d) cost
36. RTO શું દર્શાવે? (a) સેવા ફરી ચાલુ થવાનો મહત્તમ સમય (b) ડેટા ગુમાવવાનો સમય (c) નેટવર્ક (d) કોઈ નહીં
37. Type-1 hypervisor? (a) ESXi/KVM (b) VirtualBox (c) Docker (d) Excel
38. Kubernetes શું છે? (a) container orchestration (b) database (c) OS (d) firewall
39. Netflix જેવી ready software સેવા? (a) IaaS (b) PaaS (c) SaaS (d) DaaS
40. Virtual machine ભાડે (OS સહિત infra)? (a) SaaS (b) IaaS (c) PaaS (d) કોઈ નહીં
41. OLTP અને OLAP માં analysis માટે? (a) OLTP (b) OLAP (c) બંને (d) કોઈ નહીં
42. એક fact table + dimension tables? (a) Star schema (b) Snowflake (c) Constellation (d) EER
43. ELT માં transform ક્યારે? (a) Load પછી (b) Load પહેલા (c) ક્યારેય નહીં (d) Extract પહેલા
44. Big Data નો 5મો V? (a) Value (b) Virus (c) Vector (d) Visual
45. "શું થશે?" કયું analytics? (a) Descriptive (b) Diagnostic (c) Predictive (d) Prescriptive
46. Blockchain નું મુખ્ય લક્ષણ? (a) Distributed ledger (b) એક સર્વર (c) mutable (d) કોઈ નહીં
47. Federated learning માં શું ફરે છે? (a) model updates (b) કાચો ડેટા (c) બંને (d) કોઈ નહીં
48. Qubit ની ખાસ સ્થિતિ? (a) Superposition (b) ફક્ત 0 (c) ફક્ત 1 (d) કોઈ નહીં
49. LLM ની મર્યાદા? (a) Hallucination (b) ઝડપ (c) વીજળી (d) કોઈ નહીં
50. PARAM સુપરકમ્પ્યુટર કોણ વિકસાવે? (a) C-DAC (b) NIC (c) STPI (d) ISRO
51. GPL કયા પ્રકારનું license? (a) Copyleft (b) Permissive (c) Proprietary (d) Freeware
52. MIT license કેવું? (a) Permissive (b) Copyleft (c) Proprietary (d) કોઈ નહીં
53. BIOS નું આધુનિક સ્વરૂપ? (a) UEFI (b) CMOS (c) POST (d) GRUB
54. CAP માં P = ? (a) Partition tolerance (b) Performance (c) Privacy (d) Persistence
55. ACID માં I = ? (a) Isolation (b) Integrity (c) Index (d) Identity

### જવાબો
1-b, 2-a, 3-b, 4-a, 5-b, 6-a, 7-b, 8-a, 9-a, 10-b, 11-a, 12-a, 13-a, 14-a, 15-c, 16-c, 17-c, 18-b, 19-a, 20-a, 21-c, 22-b, 23-b, 24-b, 25-b, 26-a, 27-a, 28-a, 29-a, 30-b, 31-a, 32-c, 33-a, 34-a, 35-a, 36-a, 37-a, 38-a, 39-c, 40-b, 41-b, 42-a, 43-a, 44-a, 45-c, 46-a, 47-a, 48-a, 49-a, 50-a, 51-a, 52-a, 53-a, 54-a, 55-a

---

## રોજની દિનચર્યા (મારી સૂચના)
1. 60 મિનિટ Part-A (ગણિત/તર્કના 20-25 પ્રશ્ન, સમય માપીને).
2. 60-90 મિનિટ Part-B નો એક નવો ટોપિક (ઉપરની નોટ્સ + docx plan મુજબ).
3. 30 મિનિટ MCQ + ભૂલોની નોંધ.
4. રાત્રે 15 મિનિટ આજની ભૂલોનું રિવિઝન.
5. દર 7મા દિવસે mini test, અઠવાડિયા 3 માં 2 પૂર્ણ મોક (210 પ્રશ્ન, 180 મિનિટ).

નોંધ: સિલેબસ સાથે ચકાસો. કોઈ તથ્ય (નામ, વર્ષ, વિભાગ) શંકા હોય તો સત્તાવાર સાઇટ (meity.gov.in, digitalindia.gov.in, gsssb.gujarat.gov.in) પર તપાસો.
