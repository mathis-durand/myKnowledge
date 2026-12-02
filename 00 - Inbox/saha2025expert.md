---
tags:
  - advanced-persistent-threats
  - attribution
  - threat-intelligence
  - user-study
  - interviews
  - incident-response
cssclasses:
  - literature-note
full-title: "Expert Insights into Advanced Persistent Threats: Analysis, Attribution, and Challenges"
abstract:
processed: false
---
Qualitative study: 15 semi-structured interviews with security practitioners on how APT investigation and attribution are done in practice
- RQ1: why attribution matters / RQ2: processes & tools / RQ3: challenges
- Participants: malware analysts, IR, TI researchers, SOC/CTI leads; 5–22 years experience; mostly industry, US/EU
- Method: screening survey + 60 min interview, inductive thematic coding, Krippendorff's α > 0.8, then axial coding; saturation-based stop

Key finding: attribution is a **three-layer decision tree**, not a single task
- (A) **APT classification**: targeted vs generic ("spray and pray") → decides whether to escalate
  - APT indicators: low-profile / living-off-the-land, lateral movement (often first visible sign, after months of recon), multi-stage components
  - Targeting check: e.g. see whether other customers of the email gateway got the same email
- (B) **TTP attribution**: in-depth forensics + cross-team collaboration (malware team dissects, CTI "connects the dots")
  - Historical knowledge / internal IoC & TTP databases (sometimes spreadsheets)
  - Malware: OSINT lookups (VirusTotal, Triage, Joe Sandbox) → fuzzy hashing (ImpHash, peHash, ssdeep) → deep RE (IDA, Binary Ninja)
  - Context beyond malware (phishing lures: who are they aimed at?)
  - Trusted sharing circles for non-public intel
- (C) **Country attribution**: high confidence required, rarely the goal
  - IP/domain/C&C, ASN, registrar data, working hours / time zones, language & wording (passwords, comments, registry "call signs"), reused custom tools
  - Threat actor profiles via Diamond Model, for long-term strategy

Goals
- Practitioners prioritize **what** the actor will do over **who** they are; clients want the attacker out, not a name
- Country attribution matters when geopolitical / legal / strategic consequences (e.g. Russia → wiper risk, prioritize; China → long persistence)

Challenges
- Tooling:
  - Manual ingestion of threat reports, no validation (e.g. google.com extracted as malicious domain)
  - Lack of tooling for diverse file formats & cross-platform languages (Nim, Rust, Go, .NET, Delphi)
  - Living-off-the-land and legitimate accounts defeat binary-based correlation
  - ML barely used: time, training resources, datasets, false positives / ticket fatigue, explainability; LLMs ad hoc only
  - IP/domain no longer reliable (cloud, ephemeral infra)
  - Shared infrastructure, shared malware developers (one company supplying ~10 Chinese groups), A-team/B-team, attacks resold on dark web
- Processes:
  - Naming inconsistency across vendors and agencies (13/15 participants!); no secure gov-to-gov sharing despite STIX/MISP
  - OSINT = quantity without quality; paid TI = slow, IoCs stale on arrival → use of Twitter/X, Reddit, GitHub, blogs
  - Siloed teams / need-to-know slows investigations

Recommendations
1. Tools should prioritize identifying **what** (TTPs) over **who**; TTP coverage as evaluation metric; interpretable output; don't assume full kill chain visibility (critique of HOLMES, APTHunter, synthetic datasets)
2. Malware attribution must go beyond binary clustering → heterogeneous artifacts (lures, scripts, LOLBins) — cites [[saha2024adapt]]
3. Naming standardization registry: automated relabeling (AVclass2-like) + clustering-based mapping suggestions + analyst validation; more public/private transparency
4. Evaluate TI on TTP coverage and accuracy, not just IoCs (coverage/timeliness studies of Bouwman et al., Li et al. limited to IoCs)

Relevance: GRC/CTI angle — attribution value depends on decision context; TI quality metrics; sharing & standardization governance

Artifacts (survey, interview guide, codebook): https://osf.io/hjdk2/

---
@INPROCEEDINGS{saha2025expert,
  author={Saha, Aakanksha and Mattei, James and Blasco, Jorge and Cavallaro, Lorenzo and Votipka, Daniel and Lindorfer, Martina},
  booktitle={34th USENIX Security Symposium (USENIX Security 25)},
  title={Expert Insights into Advanced Persistent Threats: Analysis, Attribution, and Challenges},
  year={2025},
  pages={2185-2204},
  publisher={USENIX Association},
  address={Seattle, WA, USA},
  isbn={978-1-939133-52-6},
  url={https://www.usenix.org/conference/usenixsecurity25/presentation/saha},
  keywords={advanced persistent threats;attribution;threat intelligence;user study}}
