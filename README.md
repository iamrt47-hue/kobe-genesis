# Project: Kobe-Genesis (神戸ジェネシス) 🧬🔒

**Network Pivoting, Lateral Movement & AI/HPC Artifact Auditing Lab**
*ネットワークピボッティング、横展開、およびAI/HPCアーティファクト監査ラボ*

## Overview | 概要
**Kobe-Genesis** is a hands-on penetration testing lab and automated bilingual (`EN`/`JA`) `tmux` demonstration suite simulating an intrusion into a bio-compute High-Performance Computing (HPC) environment. It maps directly to **CompTIA PenTest+ (PT0-003)** methodologies and modern AI infrastructure security auditing.

**Kobe-Genesis** は、バイオコンピューティングHPC環境への侵入をシミュレートした実践的なペネトレーションテストラボ、および日英バイリンガル対応の `tmux` 自動デモスイートです。**CompTIA PenTest+ (PT0-003)** の手法および最新のAIインフラセキュリティ監査に対応しています。

---

## Attack Chain & Lab Phases | 攻撃チェーンとラボのフェーズ

* **Phase 1: Initial Access & Command Injection (初期侵入とコマンドインジェクション)**
  * Exploiting a vulnerable bio-compute web portal to establish an initial foothold.
* **Phase 2: Internal Enumeration (内部偵察)**
  * Discovering dual-homed internal interfaces and isolated HPC segments.
* **Phase 3: Network Pivoting via Ligolo-ng (Ligolo-ngによるネットワークピボッティング)**
  * Establishing a user-space TUN tunnel (`ligolo-ng`) to route internal traffic directly without SOCKS proxy overhead.
  * Executing targeted Nmap service scans and SMB share enumeration across the internal subnet.
* **Phase 4: AI/HPC Model Artifact Auditing (AI/HPCモデルアーティファクトの静的監査)**
  * Inspecting exposed ML model artifacts (`.pkl` / PyTorch pickle files) using static analysis (`picklescan` / opcode inspection) to detect arbitrary code execution payloads safely without deserializing untrusted models.

---

## Repository Structure | ディレクトリ構成

```text
kobe-genesis/
├── kobe_demo.sh                 # Bilingual EN/JA tmux automated demo runner
├── kobe-genesis-playbook.md     # Full technical engagement playbook & methodology
└── README.md                    # Project documentation
```

---

## Quick Start | クイックスタート

```bash
# Make the demo script executable
chmod +x kobe_demo.sh

# Launch the bilingual tmux HUD session
./kobe_demo.sh
```

---

## Key Tools & Technologies | 使用ツール・技術
* **Tunneling & Pivoting:** Ligolo-ng, IP Route / TUN interfaces
* **Enumeration:** Nmap, SMBClient / Enum4linux-ng
* **AI Artifact Security:** Python `pickletools` / Static Pickle Inspection
* **Automation & HUD:** Bash, `tmux` (Bilingual EN/JA split-pane orchestration)

---

## Disclaimer | 免責事項
*This project is strictly for educational purposes, authorized security research, and certification preparation (CompTIA PenTest+ PT0-003). All targets and artifacts are simulated within an isolated lab environment.*
