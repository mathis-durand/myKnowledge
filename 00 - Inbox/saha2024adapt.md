---
tags:
  - machine-learning
  - malware
  - advanced-persistent-threats
  - attribution
  - clustering
  - threat-intelligence
cssclasses:
  - literature-note
full-title: "ADAPT it! Automating APT Campaign and Group Attribution by Leveraging and Linking Heterogeneous Files"
abstract:
processed: false
---
ADAPT ("Attributing Diverse APT Samples"): unsupervised ML attribution of APT samples at two levels
- **Campaign level** (Intra-Clustering): groups executables and documents separately, based on tactics/techniques
- **Group level** (Inter-Clustering): groups all file types together via *linking features* (infrastructure, operational traits)
- Claimed first approach doing both campaign + group attribution, and handling heterogeneous files (PE, ELF, MachO, DOC/X, RTF, PDF, XLS, ZIP, HWP...)

Motivation: Sidewinder case study
- Multi-stage chains with varied file types (LNK → RTF → JS, ZIP → LNK → HTA), cross-platform, CVE-2017-11882
- Code sharing between groups (Transparent Tribe / Sidewinder / Donot reused VBA code) → misattribution
- Vendor naming fragmentation

Datasets (released)
- Group-labeled: 6,134 samples, 92 groups, 17 years (2006–2023); hashes from AlienVault OTX + Unit42/Mandiant reports, samples from VirusTotal
  - 35% of samples had >1 group name; relabeled with Malpedia + MITRE (aliases, umbrella names, non-unique names); 321 "NotAPT" removed (stolen FireEye Red Team tools, Egregor/Maze ransomware)
  - Top groups: Lazarus, Gamaredon, TransparentTribe, WizardSpider, TA505
  - 58.73% executables, 26.26% documents
- Campaign-labeled (reference): 230 samples, 22 campaigns, 17 groups, from MITRE Campaigns + Mandiant

Features (static only, lightweight)
- EXF (executable-specific, via LIEF): exported functions + PE configuration version (imports/sections/libraries dropped as not discriminative)
- DCF (document-specific, via oletools): application language code + suspicious keywords (auto-exec macros, anti-sandbox, VBA keywords)
- CAP (generic): 108 Malcat YARA capability rules (injection, persistence, packers...)
- STR (generic): FLOSS strings (incl. stack/decoded strings) → CountVectorizer n-grams 1–3, max 10k features
- Linking features for groups:
  - PAT: 24 regex (IPs, URLs, API keys, embedded hashes, Bitcoin addresses, emails, file paths) → found in 73.45% of samples
  - INF: Censys enrichment (BGP prefix, ASN, country, cert fingerprint/issuer), time-bounded by VT first submission, top-500 domains excluded → only 38.22% of samples
  - Raw linking features embedded with sentence transformer (multi-qa-MiniLM-L6-cos-v1, similarity threshold 0.8); features present in >75% of samples removed

Clustering
- Autoencoder (32/16 hidden units) for dimensionality reduction → agglomerative hierarchical clustering
- k chosen via SSE elbow; HDBSCAN and K-means gave comparable results
- Evaluation via majority-label normalization of clusters → precision/recall

Results (reference dataset)
- Campaign, executables: P 0.93 / R 0.92 / F1 0.91 (18 clusters)
- Campaign, documents: P 0.95 / R 0.94 / F1 0.92 (9 clusters) → documents show more consistent patterns across campaigns
- Group: P 0.92 / R 0.89 / F1 0.89 (15 clusters), silhouette only 0.41
- Feature importance: EXF alone F1 0.70 → +STR 0.89; strings much more useful for executables than documents

Case studies
- Gamaredon 2017 vs 2022 campaigns separated (linker, AdjustTokenPrivileges, temp-file naming pattern, ru-ru icons)
- APT29 WellMess/WellMail (PE + ELF, Go) linked via Golang module paths
- Lazarus JMTTrade / CelasTradePro (MachO) linked via Bitcoin address, emails, cert issuer
- 9/44 unlabeled samples attributed, 4 corroborated by VT community comments

Limitations
- Packing/obfuscation (Andromeda packed vs unpacked split) — only 3.61% flagged as packed
- Common file paths (cmd.exe, powershell.exe) cause cross-group clustering when INF missing
- Shared public tooling (Cobalt Strike) and shared infrastructure
- Adversarial manipulation / false flags (partially tested on shared VBA code case), concept drift, dataset bias toward some groups

Links: [[saha2025expert]] (follow-up interview study cites ADAPT as answer to the "diverse artifacts" recommendation)
Code + data: https://github.com/SecPriv/adapt

---
@INPROCEEDINGS{saha2024adapt,
  author={Saha, Aakanksha and Blasco, Jorge and Cavallaro, Lorenzo and Lindorfer, Martina},
  booktitle={The 27th International Symposium on Research in Attacks, Intrusions and Defenses (RAID)},
  title={ADAPT it! Automating APT Campaign and Group Attribution by Leveraging and Linking Heterogeneous Files},
  year={2024},
  pages={114-129},
  publisher={ACM},
  address={Padua, Italy},
  keywords={malware;advanced persistent threats;attribution;clustering},
  doi={10.1145/3678890.3678909}}
