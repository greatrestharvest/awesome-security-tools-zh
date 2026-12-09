# 🛡️ 精選資安工具清單（繁體中文）

> 一份經人工篩選嘅資安工具清單：以 [yogsec/Hacking-Tools](https://github.com/yogsec/Hacking-Tools) 同 [1N3/Hacking-Tools](https://github.com/1N3/Hacking-Tools) 為起點，**剔除廣告與 SEO 推銷項目、死掉嘅專案、同純 DDoS 攻擊工具**，保留業界真正常用嘅工具，並補充咗一批更現代嘅替代品（標記 🆕）。
>
> English: A hand-curated security tools list — ads, dead projects and pure DoS attack tools removed; genuinely useful tools kept, better modern alternatives added (marked 🆕).


## 📋 揀選原則

1. 剔除廣告／SEO 推銷項目（原清單入面嘅付費 API 推廣、banner 贊助商等）

2. 剔除死掉或多年無維護嘅專案

3. 剔除純攻擊性 DDoS 工具（法律風險）——負載測試改用下文合法工具

4. 保留業界標準工具，優先揀活躍維護、檔案完善嘅

5. 🆕 ＝ 原清單冇、但值得加入嘅更優／更新替代品

6. 分類重組：同類工具合併，唔重複列


## ⚖️ 使用須知（法律）

- 所有工具只應用於**你擁有或已獲書面授權**嘅系統、網絡同應用。未經授權測試他人系統於多數司法區屬刑事行為。

- 原清單內嘅 DDoS 攻擊工具（LOIC、HULK、GoldenEye 等）已剔除——對未授權目標發起 flood 係違法。想做負載測試，用最後一節嘅合法工具，並只測試自己嘅系統。

- 商業軟件標註（商業）；免費使用請留意佢哋嘅授權條款。


## 🔎 資產發現與情報蒐集（Recon）

- **Nmap**(https://nmap.org/) — 網絡掃描與服務發現的標準工具，NSE 腳本生態龐大
- **Masscan**(https://github.com/robertdavidgraham/masscan) — 互聯網規模的高速端口掃描器
- **🆕 Naabu**(https://github.com/projectdiscovery/naabu) — 快速端口掃描封裝（封裝 masscan/nmap），projectdiscovery 系列
- **🆕 httpx**(https://github.com/projectdiscovery/httpx) — 高速 HTTP 探測：存活主機、標題、指紋、CDN 識別
- **Amass**(https://github.com/OWASP/Amass) — 深度資產映射與外部攻擊面發現
- **🆕 Subfinder**(https://github.com/projectdiscovery/subfinder) — 被動子域枚舉，聚合幾十個數據源
- **Assetfinder**(https://github.com/tomnomnom/assetfinder) — 輕量子域發現工具
- **theHarvester**(https://github.com/laramies/theHarvester) — 收集 email、子域、主機名等 OSINT 情報
- **Recon-ng**(https://github.com/lanmaster53/recon-ng) — 模組化 recon 框架，類似 Metasploit 的操作方式
- **SpiderFoot**(https://spiderfoot.tools/) — OSINT 自動收集與關聯分析
- **Maltego**(https://www.maltego.com/) — 關聯圖 OSINT 平台（有免費社群版）
- **OSINT Framework**(https://osintframework.com/) — OSINT 工具樹狀目錄，按場景檢索
- **crt.sh**(https://crt.sh/) — 憑證透明度日誌查詢，快速搵子域
- **Dnsrecon**(https://github.com/darkoperator/dnsrecon) — DNS 枚舉腳本（AXFR、反向查詢等）
- **Fierce**(https://github.com/mschwager/fierce) — 域名與 DNS 基礎架構 Recon
- **🆕 Katana**(https://github.com/projectdiscovery/katana) — 下一代爬蟲：跟連結、表單、JS 端點
- **🆕 waybackurls**(https://github.com/tomnomnom/waybackurls) — 拉取 Wayback Machine 收錄的歷史 URL
- **🆕 gau**(https://github.com/lc/gau) — 一次過從 OTX、Wayback、Common Crawl、URLScan 攞已知 URL
- **Shodan**(https://www.shodan.io/) — 互聯網連接設備搜尋引擎（掃描器數據庫）
- **Censys**(https://censys.io/) — 互聯網資產與憑證搜尋引擎
- **Netlas**(https://netlas.io/) — 互聯網資產搜尋引擎（有免費額度）
- **ViewDNS.info**(https://viewdns.info/) — 在線 DNS/WHOIS/反向查詢工具箱（免費額度）
- **BuiltWith**(https://builtwith.com/) — 識別網站技術棧（免費查詢）
- **Netcraft**(https://www.netcraft.com/) — 網站託管、歷史與基礎設施情報
- **Check-Host**(https://check-host.net/) — 多節點在線檢測：DNS、端口、延遲（免費）
- **FOCA**(https://github.com/ElevenPaths/FOCA) — 文檔元數據收集與 OSINT（Windows）

## 🕵️ OSINT 開源情報

- **Ahmia**(https://ahmia.fi/) — Tor 隱祕服務（.onion）搜尋引擎
- **Sherlock**(https://github.com/sherlock-project/sherlock) — 用 username 跨社交平台搜尋帳號
- **Maigret**(https://github.com/soxoj/maigret) — Sherlock 增強版：支援更多站點同輸出格式
- **🆕 Holehe**(https://github.com/megadose/holehe) — 查一個 email 註冊過邊啲網站
- **🆕 PhoneInfoga**(https://github.com/sundowndev/phoneinfoga) — 電話號碼情報收集（穩定但維護放緩）
- **🆕 Have I Been Pwned**(https://haveibeenpwned.com) — 查詢 email／密碼有冇喺數據洩露入面

## 🌐 Web 應用安全

- **Burp Suite**(https://portswigger.net/burp) — Web 滲透測試事實標準平台（Community 免費／Pro 商業）
- **OWASP ZAP**(https://zaproxy.org/) — 開源 Web 掃描器與代理，CI 友好
- **🆕 Nuclei**(https://github.com/projectdiscovery/nuclei) — YAML 模板化漏洞掃描器，社群模板生態極活躍
- **🆕 ffuf**(https://github.com/ffuf/ffuf) — 高速 Web fuzzer：目錄、參數、子域、暴力
- **SQLmap**(https://github.com/sqlmapproject/sqlmap) — 自動 SQL 注入檢測與接管
- **Nikto**(https://cirt.net/Nikto2) — Web 伺服器掃描器（配置、危險檔案）
- **Wapiti**(https://github.com/wapiti-scanner/wapiti) — 黑盒 Web 漏洞掃描器
- **🆕 Dalfox**(https://github.com/hahwul/dalfox) — XSS 掃描與利用驗證
- **🆕 XSstrike**(https://github.com/s0md3v/XSstrike) — XSS 檢測工具
- **🆕 Commix**(https://github.com/commixproject/commix) — 自動命令注入檢測與利用
- **🆕 Arjun**(https://github.com/s0md3v/Arjun) — HTTP 隱藏參數發現
- **🆕 jwt_tool**(https://github.com/ticarpi/jwt_tool) — JWT 安全測試：演算法混淆、密鑰爆破
- **🆕 hakrawler**(https://github.com/hakluke/hakrawler) — 快速爬蟲：端點與參數發掘
- **🆕 getJS**(https://github.com/003random/getJS) — 從頁面提取 JavaScript 檔案
- **🆕 LinkFinder**(https://github.com/GerbenJavado/LinkFinder) — 從 JS 檔案尋找端點與密鑰
- **🆕 WPScan**(https://github.com/wpscanteam/wpscan) — WordPress 專用漏洞掃描器
- **S3Scanner**(https://github.com/sa7mon/S3Scanner) — S3 bucket 錯誤配置掃描
- **mitmproxy**(https://mitmproxy.org/) — 交互式 MITM 代理，支援腳本化修改封包

## 🔍 漏洞掃描與依賴審計

- **Nessus**(https://www.tenable.com/products/nessus) — 商業漏洞掃描平台（Nessus Essentials 免費供學習）
- **🆕 GVM (Greenbone)**(https://github.com/greenbone/gvm) — 開源漏洞管理基礎設施，OpenVAS 嘅後繼者
- **OpenVAS**(https://github.com/greenbone/openvas-scanner) — 開源漏洞掃描器（GVM 核心）
- **Nmap Vulners**(https://github.com/vulnersCom/nmap-vulners) — Nmap 腳本接入 Vulners 漏洞庫
- **Retire.js**(https://github.com/RetireJS/retire.js) — 前端 JS 庫已知漏洞檢測
- **Bandit**(https://github.com/PyCQA/bandit) — Python 代碼安全 lint
- **🆕 Semgrep**(https://github.com/semgrep/semgrep) — 語義化代碼掃描，規則易寫、CI 友好
- **🆕 CodeQL**(https://github.com/github/codeql) — 代碼即查詢嘅語義分析平台（GitHub 原生）
- **OWASP Dependency-Check**(https://github.com/jeremylong/DependencyCheck) — Java 為主嘅依賴漏洞掃描（OWASP）
- **🆕 pip-audit**(https://github.com/pypa/pip-audit) — Python 依賴漏洞審計（PyPA 官方）
- **🆕 npm audit**(https://docs.npmjs.com/cli/commands/npm-audit) — Node 依賴審計（npm 內建）
- **🆕 osv-scanner**(https://github.com/google/osv-scanner) — Google 開源漏洞掃描器，支援 OSV 數據庫
- **🆕 Trivy**(https://github.com/aquasecurity/trivy) — 容器、依賴、IaC、secret 一體掃描器
- **Grype**(https://github.com/anchore/grype) — 鏡像與依賴漏洞比對（Anchore）
- **Syft**(https://github.com/anchore/syft) — SBOM 生成器（多語言、多格式）
- **Safety**(https://github.com/pyupio/safety) — Python 依賴安全檢查
- **Gitleaks**(https://github.com/gitleaks/gitleaks) — Git 歷史 secret 洩露掃描
- **Vuls**(https://github.com/future-architect/vuls) — Linux/Unix 無 agent 漏洞掃描
- **Lychee**(https://github.com/lycheeverse/lychee) — 文檔連結檢查器
- **ScoutSuite**(https://github.com/nccgroup/ScoutSuite) — 多雲安全審計（見雲端章節）

## 🔗 供應鏈安全

- **Sigstore**(https://www.sigstore.dev/) — 開源簽章基礎設施（fulcio、rekor、cosign）
- **🆕 Cosign**(https://github.com/sigstore/cosign) — 容器與工件簽章、驗證（Sigstore 成員）
- **in-toto**(https://in-toto.io/) — 供應鏈完整性框架：每一步都有證明的
- **SLSA**(https://slsa.dev/) — Supply-chain Levels for Software Artifacts 框架
- **CycloneDX**(https://cyclonedx.org/) — SBOM 標準（機械可讀物料清單）
- **SPDX**(https://spdx.dev/) — SBOM 標準（Linux Foundation）
- **OpenSSF Scorecard**(https://scorecard.dev/) — 開源項目健康度自動評分
- **🆕 DependencyTrack**(https://github.com/DependencyTrack/dependency-track) — 持續依賴追蹤與 SBOM 知識庫平台
- **🆕 osv-scanner**(https://github.com/google/osv-scanner) — 見依賴審計章節
- **Chainloop**(https://chainloop.dev/) — 軟件供應鏈控制平面（工件血緣追蹤）
- **Syft**(https://github.com/anchore/syft) — 見依賴審計章節
- **Grype**(https://github.com/anchore/grype) — 見依賴審計章節

## ☁️ 雲端與容器安全

- **Prowler**(https://prowler.com/) — AWS/Azure/GCP 安全檢查（幾百項控制）
- **ScoutSuite**(https://github.com/nccgroup/ScoutSuite) — 多雲安全審計（多雲支援）
- **CloudSploit**(https://github.com/aquasecurity/cloudsploit) — 雲錯配置掃描
- **Pacu**(https://github.com/RhinoSecurityLabs/pacu) — AWS exploit 框架（紅隊向）
- **CloudGoat**(https://github.com/RhinoSecurityLabs/cloudgoat) — 故意留有漏洞嘅 AWS 練習環境
- **Steampipe**(https://steampipe.io/) — 用 SQL 查詢雲資源配置
- **Checkov**(https://www.checkov.io/) — IaC 掃描：Terraform、K8s、Dockerfile 等
- **Cloudsplaining**(https://cloudsplaining.readthedocs.io/) — IAM 權限最小化分析
- **Trivy**(https://github.com/aquasecurity/trivy) — 容器鏡像、K8s、IaC 掃描
- **Kubescape**(https://github.com/kubescape/kubescape) — K8s 安全（CIS/NSA 標準，CNCF）
- **Kube-bench**(https://github.com/aquasecurity/kube-bench) — K8s CIS Benchmark 檢查
- **Kube-hunter**(https://github.com/aquasecurity/kube-hunter) — K8s 集群弱點探測
- **Falco**(https://falco.org/) — K8s/主機運行時威脅檢測（eBPF）
- **Tetragon**(https://github.com/cilium/tetragon) — eBPF 可觀察性與強制執行（Isovalent）
- **Tracee**(https://github.com/aquasecurity/tracee) — eBPF 行為監控（Aqua）
- **OPA**(https://www.openpolicyagent.org/) — 通用策略引擎（Gatekeeper 基礎）
- **🆕 Kyverno**(https://github.com/kyverno/kyverno) — K8s 原生策略引擎，YAML 寫政策
- **CDK**(https://github.com/cdk-team/CDK) — 容器滲透測試工具箱
- **Kubeaudit**(https://github.com/Shopify/kubeaudit) — K8s 配置審計 CLI
- **Calico**(https://www.tigera.io/project-calico/) — K8s 網絡策略與微分段
- **Wiz**(https://www.wiz.io/) — 雲端安全平台（商業）
- **Orca Security**(https://orca.security/) — 雲端安全平台（商業，無 agent 掃描）

## 📶 無線、RF 與電信安全

- **Aircrack-ng**(https://www.aircrack-ng.org/) — WiFi WEP/WPA cracking 套件，行業標準
- **Kismet**(https://www.kismetwireless.net/) — 無線檢測器與嗅探器（被動）
- **Wifite2**(https://github.com/derv82/wifite2) — 自動化 WiFi 安全測試
- **Reaver**(https://github.com/t6x/reaver-wps-fork-t6x) — WPS PIN 攻擊
- **Pixiewps**(https://github.com/wiire-a/pixiewps) — WPS PIN 離線爆破
- **Fern WiFi Cracker**(https://github.com/matosdiego/fern-wifi-cracker) — WiFi 安全測試 GUI
- **Bettercap**(https://www.bettercap.org/) — 中間人攻擊框架（ARP/DNS/HTTP 等）
- **hcxdumptool**(https://github.com/ZerBea/hcxdumptool) — WiFi 握手封包捕捉工具（PMKID 支援）
- **hcxtools**(https://github.com/ZerBea/hcxtools) — hcxdumptool 輸出處理套件
- **EAPHammer**(https://github.com/s0lst1c3/eaphammer) — Rogue EAP 攻擊框架
- **Fluxion**(https://github.com/FluxionNetwork/fluxion) — WPA 握手釣魚攻擊
- **Airgeddon**(https://github.com/v1s1t0r1sh3r3/airgeddon) — WiFi 攻擊一鍵腳本
- **MDK4**(https://github.com/aircrack-ng/mdk4) — 802.11 管理幀注入攻擊
- **Wifiphisher**(https://github.com/wifiphisher/wifiphisher) — Rogue AP 釣魚攻擊
- **Universal Radio Hacker (URH)**(https://github.com/jopohl/urh) — 無線協議逆向分析（SDR）
- **GQRX**(https://gqrx.dk/) — SDR 接收機軟件
- **RTL-SDR**(https://www.rtl-sdr.com/) — 平價 SDR dongle（入門之選）
- **GNU Radio**(https://www.gnuradio.org/) — SDR 信號處理框架
- **Inspectrum**(https://github.com/miek/inspectrum) — 無線信號波形分析
- **Proxmark3**(https://proxmark.com/) — RFID/NFC 研究標準硬件
- **Ubertooth One**(https://ubertooth.readthedocs.io/) — BLE/802.15.2 嗅探硬件
- **HackRF One**(https://greatscottgadgets.com/hackrf/) — 通用 SDR 硬件（商業硬件）
- **srsRAN**(https://github.com/srsran/srsRAN) — 開源蜂窩協議棧（4G/5G）
- **Open5GS**(https://open5gs.org/) — 開源 5G 核心網
- **UERANSIM**(https://github.com/aligungr/UERANSIM) — 5G UE/RAN 模擬器
- **SigPloit**(https://github.com/SigPloiter/SigPloit) — SS7 信令安全研究工具

## 🕸️ 網絡安全與嗅探／欺騙

- **Wireshark**(https://www.wireshark.org/) — 協議分析器標準（命令行版 tshark）
- **Tcpdump**(https://www.tcpdump.org/) — 命令行封包捕獲標準
- **Zeek**(https://zeek.org/) — 網絡流量分析框架（行為為本，非特徵）
- **Suricata**(https://suricata.io/) — IDS/IPS + 網絡安全監測（多執行緒）
- **Snort**(https://www.snort.org/) — 經典 IDS/IPS
- **Scapy**(https://scapy.net/) — 封包構造與操縱 Python 庫
- **Responder**(https://github.com/SpiderLabs/Responder) — LLMNR/NBT-NS/mDNS 毒化與憑證捕捉
- **Ettercap**(https://www.ettercap-project.org/) — 經典 MITM 套件
- **MITMf**(https://github.com/byt3bl33d3r/MITMf) — 中間人框架（sslstrip 等整合）
- **Dsniff**(https://github.com/dugsong/dsniff) — 經典嗅探套件（password sniffer 等）
- **FakeNet-NG**(https://github.com/mandiant/flare-fakenet-ng) — 惡意軟件分析用網絡模擬
- **IVRE**(https://github.com/ivre/ivre) — 網絡 Recon 數據庫（nmap 結果管理）
- **Security Onion**(https://securityonion.net/) — 開源 NSM 發行版（Zeek+Suricata+OpenSearch 整合）
- **Malcolm**(https://github.com/cisagov/Malcolm) — 流量分析棧（Zeek+Suricata+OpenSearch 整合）
- **NetAlertX**(https://github.com/jokob-sk/NetAlertX) — 家庭/小型網絡設備監控
- **ntopng**(https://www.ntop.org/) — 流量探測與可視化
- **NetworkMiner**(https://www.netresec.com/?page=NetworkMiner) — 被動捕獲分析（檔案、憑證提取）
- **Fail2Ban**(https://github.com/fail2ban/fail2ban) — 暴力破解自動封鎖
- **CrowdSec**(https://crowdsec.net/) — 協作式入侵預防（社群 ban 列表）
- **Maltrail**(https://github.com/stamparm/maltrail) — 惡意流量監控

## 🔑 密碼攻擊與憑證測試（僅限授權環境）

- **Hashcat**(https://github.com/hashcat/hashcat) — GPU 密碼爆破事實標準
- **John the Ripper**(https://www.openwall.com/john/) — 老牌密碼爆破器（CPU 最佳化）
- **Hydra**(https://github.com/vanhauser-thc/thc-hydra) — 多協議在線暴力破解
- **Medusa**(https://github.com/jmk-foofus/medusa) — 並行暴力破解器
- **Patator**(https://github.com/lanjelot/patator) — 多協議 brute-forcing 框架
- **🆕 NetExec**(https://github.com/Pennyw0rth/NetExec) — SMB/WMI/WinRM/SSH 等憑證爆破與枚舉，CrackMapExec 嘅活躍後繼
- **CrackMapExec**(https://github.com/byt3bl33d3r/CrackMapExec) — AD 環境橫向移動測試（legacy，建議用 NetExec）
- **Ophcrack**(http://ophcrack.sourceforge.net/) — Windows LAN Manager hash 彩虹表破解
- **CrackStation**(https://crackstation.net/) — 在線 hash 反查（大數據庫）
- **Hash-Buster**(https://github.com/s0md3v/Hash-Buster) — 自動識別 hash 類型（支援幾百種 hash）

## 💥 滲透測試與紅隊（僅限授權環境）

- **Metasploit Framework**(https://www.metasploit.com/) — exploit 開發與滲透測試標準平台
- **Impacket**(https://github.com/fortra/impacket) — 網絡協議 Python 操作庫（SMB/Kerberos 等）
- **Sliver**(https://github.com/BishopFox/sliver) — 開源 C2 框架（跨平台，WireGuard 基礎）
- **Havoc**(https://github.com/HavocFramework/Havoc) — 開源 C2 與滲透框架
- **Mythic**(https://github.com/its-a-feature/Mythic) — 開源 C2 框架（多平台 agent）
- **Covenant**(https://github.com/cobbr/Covenant) — .NET 基礎 C2 框架
- **Empire**(https://github.com/EmpireProject/Empire) — PowerShell C2（legacy，功能已整合入其他框架）
- **Cobalt Strike**(https://www.cobaltstrike.com/) — 業界標準紅隊 C2（商業）
- **Brute Ratel C4**(https://bruteratel.com/) — 紅隊 C2（商業，EDR 導向）
- **Mimikatz**(https://github.com/gentilkiwi/mimikatz) — Windows 憑證提取經典工具
- **Rubeus**(https://github.com/GhostPack/Rubeus) — Kerberos 攻擊工具箱
- **BloodHound**(https://github.com/SpecterOps/BloodHound) — AD 攻擊路徑可視化分析（配合 SharpHound 收集）
- **🆕 BeEF**(https://github.com/beefproject/beef) — 瀏覽器 exploit 框架（XSS 持久化）
- **🆕 PayloadsAllTheThings**(https://github.com/swisskyrepo/PayloadsAllTheThings) — 各種注入/XSS/繞過 payload 參考手冊

## 🔬 逆向工程與 Binary Exploitation

- **Ghidra**(https://github.com/NationalSecurityAgency/ghidra) — NSA 開源逆向工程套件（多架構反編譯）
- **🆕 radare2**(https://radare.org/) — 終端機為本嘅逆向框架
- **🆕 Rizin**(https://github.com/rizinorg/rizin) — radare2 fork，社群驅動
- **🆕 Cutter**(https://cutter.re/) — radare2 圖形前端
- **x64dbg**(https://github.com/x64dbg/x64dbg) — Windows 用戶態除錯器
- **GDB + pwndbg**(https://github.com/pwndbg/pwndbg) — exploit 開發除錯環境（pwndbg 增強 GEF）
- **pwntools**(https://github.com/Gallopsled/pwntools) — CTF 與 exploit 開發 Python 框架
- **ROPgadget**(https://github.com/JonathanSalwan/ROPgadget) — ROP gadget 搜尋
- **ropper**(https://github.com/sashs/Ropper) — ROP gadget 搜尋（ROPGadget 替代）
- **one_gadget**(https://github.com/david942j/one_gadget) — libc one-shot shell gadget 查找
- **checksec**(https://github.com/slimm609/checksec.sh) — 二進制保護機制檢查（NX、PIE、RELRO 等）
- **angr**(https://github.com/angr/angr) — 二進制分析框架（符號執行）
- **how2heap**(https://github.com/shellphish/how2heap) — 堆 exploit 技術參考庫
- **libc-database**(https://github.com/niklasb/libc-database) — libc 版本數據庫（洩露地址後搵 libc）
- **🆕 AFL++**(https://github.com/AFLplusplus/AFLplusplus) — 模糊測試事實標準（coverage-guided）
- **🆕 honggfuzz**(https://github.com/google/honggfuzz) — Google 模糊測試器
- **🆕 syzkaller**(https://github.com/google/syzkaller) — 內核模糊測試器
- **🆕 LibFuzzer**(https://llvm.org/docs/LibFuzzer.html) — LLVM 內建 coverage-guided fuzzer
- **Boofuzz**(https://github.com/jtpereyda/boofuzz) — 協議模糊測試（Sulley 嘅後繼）
- **Binary Ninja**(https://binary.ninja/) — 商業逆向平台（有免費版）
- **IDA Pro**(https://hex-rays.com/ida-pro/) — 商業逆向標準（業界最常用）
- **dnSpyEx**(https://github.com/dnSpyEx/dnSpy) — .NET 程序集除錯與修改（dnSpy 社群延續）
- **Frida**(https://frida.re/) — 動態 instrumentation 框架（多平台）

## 🦠 惡意軟件分析

- **CAPA**(https://github.com/mandiant/capa) — 二進制能力識別（唔使執行就知道做咩）
- **YARA**(https://virustotal.github.io/yara/) — 惡意軟件家族規則匹配標準
- **Volatility 3**(https://github.com/volatilityfoundation/volatility3) — 記憶體取證框架標準
- **REMnux**(https://remnux.org/) — 惡意軟件分析 Linux 發行版
- **FLARE VM**(https://github.com/mandiant/flare-vm) — Mandiant 開源嘅 Windows 分析環境
- **Detect It Easy (DIE)**(https://github.com/horsicq/Detect-It-Easy) — 加殼/編譯器/保護識別
- **Process Hacker / System Informer**(https://systeminformer.com/) — 程序、執行緒、記憶體深度查看
- **Process Monitor (Procmon)**(https://learn.microsoft.com/en-us/sysinternals/downloads/procmon) — Sysinternals 檔案／registry／程序即時監控
- **FLOSS**(https://github.com/mandiant/flare-floss) — 從二進制提取混淆字串（Mandiant）
- **oletools**(https://github.com/decalage2/oletools) — Office 文檔宏與 OLE 分析
- **PEStudio**(https://www.winitor.com/) — PE 檔案結構分析
- **Cuckoo Sandbox**(https://github.com/cuckoosandbox/cuckoo) — 自動化惡意軟件沙箱（legacy，但經典）
- **any.run**(https://any.run/) — 交互式惡意軟件沙箱（有免費計劃）
- **Hybrid Analysis**(https://www.hybrid-analysis.com/) — 沙箱多引擎分析（免費）
- **🆕 VX Underground**(https://vx-underground.org) — 惡意軟件樣本庫與研究社群

## 🛡️ 藍隊防禦與威脅狩獵

- **Wazuh**(https://wazuh.com/) — 開源 XDR/SIEM（日誌、FIM、漏洞、主動響應）
- **Security Onion**(https://securityonion.net/) — 開源 NSM 發行版（見網絡章節）
- **🆕 osquery**(https://github.com/osquery/osquery) — 用 SQL 查詢端點狀態（Linux/Mac/Windows）
- **🆕 Sysmon**(https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Windows 程序／網絡／檔案詳細日誌（審計核心）
- **Sigma**(https://github.com/SigmaHQ/sigma) — 通用 SIEM 規則格式（寫一次，各平台轉換）
- **Chainsaw**(https://github.com/WithSecureLabs/chainsaw) — Sigma 規則快速狩獵（Windows 事件日誌）
- **Hayabusa**(https://github.com/Yamato-Security/hayabusa) — EVTX 快速分析與 Sigma 狩獵
- **DeepBlueCLI**(https://github.com/sans-blue-team/DeepBlueCLI) — PowerShell 事件日誌狩獵模組
- **Velociraptor**(https://github.com/Velocidex/velociraptor) — 端點可視化與事件響應（VQL 查詢）
- **GRR Rapid Response**(https://github.com/google/grr) — 遠端事件響應框架
- **Atomic Red Team**(https://github.com/redcanaryco/atomic-red-team) — ATT&CK 為基礎嘅攻擊模擬測試庫
- **MITRE Caldera**(https://github.com/mitre/caldera) — 自動化對手模擬平台
- **Stratus Red Team**(https://stratus-red-team.cloud/) — 雲端攻擊模擬（ATT&CK cloud 矩陣）
- **MITRE ATT&CK Navigator**(https://mitre-attack.github.io/attack-navigator/) — ATT&CK 技術層級可視化
- **BloodHound**(https://github.com/SpecterOps/BloodHound) — AD 攻擊路徑可視化（防禦視角：修補要緊路徑）
- **OSSEC**(https://www.ossec.net/) — HIDS/SIEM（legacy，仍然廣泛使用）
- **Lynis**(https://cisofy.com/lynis/) — Unix/Linux 系統安全審計
- **OpenSCAP**(https://www.open-scap.org/) — 安全配置與合規掃描（CIS 等基準）
- **AIDE**(https://sourceforge.net/projects/aide/) — 檔案完整性監控
- **Credential Guard / LAPS**(https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview) — Windows 內建防禦：憑證隔離同本地管理員密碼自動輪換
- **auditd**(https://github.com/linux-audit/audit-userspace) — Linux 內核審計框架（配置得宜就係狩獵金礦）

## 🚨 事件響應與數碼取證

- **Velociraptor**(https://github.com/Velocidex/velociraptor) — 端點 IR 可視化（見藍隊章節）
- **Volatility 3**(https://github.com/volatilityfoundation/volatility3) — 記憶體取證（見惡意軟件章節）
- **KAPE**(https://www.kroll.com/en/services/cyber-risk/incident-response-litigation-support/kroll-artifact-parser-extractor-kape) — Kroll Artifact Parser and Extractor：快速收集與解析
- **AVML**(https://github.com/microsoft/avml) — Linux 記憶體採集（自願性）
- **Plaso / log2timeline**(https://github.com/log2timeline/plaso) — 超級 timeline 生成引擎
- **Timesketch**(https://github.com/google/timesketch) — timeline 協同分析平台
- **TheHive**(https://github.com/TheHive-Project/TheHive) — IR 事件管理平台
- **Cortex**(https://github.com/TheHive-Project/Cortex) — TheHive 配套：可觀測性分析響應器
- **MISP**(https://www.misp-project.org/) — 威脅情報共享平台（見威脅情報章節）
- **Autopsy**(https://github.com/sleuthkit/autopsy) — 圖形磁碟取證前端（SleuthKit 內核）
- **🆕 Sleuth Kit**(https://www.sleuthkit.org/) — 取證工具基礎（fls、icat、mmls 等）
- **🆕 TestDisk / PhotoRec**(https://www.cgsecurity.org/) — 分區修復與檔案 carving 恢復
- **🆕 bulk_extractor**(https://github.com/simsong/bulk_extractor) — 從磁碟鏡像批量提取 email/URL/卡號等
- **Cyber Triage**(https://www.cybertriage.com/) — 端點 triage 工具（有免費版）
- **Magnet AXIOM Cyber**(https://www.magnetforensics.com/) — 商業取證平台
- **EnCase**(https://www.opentext.com/products/forensic) — 商業取證標準（OpenText；EnCase 現更名 OpenText Forensic）

## 📊 威脅情報

- **MISP**(https://www.misp-project.org/) — 開源威脅情報共享平台標準
- **OpenCTI**(https://github.com/OpenCTI-Platform/opencti) — 開源 CTI 平台（知識圖形）
- **IntelOwl**(https://github.com/intelowlproject/IntelOwl) — 可觀測性分析（IP/hash/域名多源查詢）
- **Yeti**(https://github.com/yeti-platform/yeti) — 威脅情報數據庫（TAXII/STIX）
- **IntelMQ**(https://github.com/certtools/intelmq) — 威脅情報管道自動化
- **ThreatBus**(https://github.com/tenzir/threatbus) — STIX/TAXII 數據交換標準實作
- **AlienVault OTX**(https://otx.alienvault.com/) — 社群威脅情報（免費）
- **ThreatFox**(https://threatfox.abuse.ch/) — IOC 共享（abuse.ch，免費）
- **🆕 abuse.ch 家族**(https://abuse.ch) — URLhaus、MalwareBazaar、SSLBLacklist 等封鎖庫
- **VirusTotal**(https://www.virustotal.com/) — 多引擎檔案/URL 掃描（免費額度）
- **Intelligence X**(https://intelx.io/) — 洩露數據與深層搜尋
- **IBM X-Force Exchange**(https://exchange.xforce.ibmcloud.com/) — 情報平台（有免費計劃）
- **Google Threat Intelligence**(https://cloud.google.com/security/products/threat-intelligence) — 商業情報平台（VT 企業版）
- **Recorded Future**(https://www.recordedfuture.com/) — 商業情報平台
- **The DFIR Report**(https://thedfirreport.com/) — 真實入侵事件覆盤（見資源章節）

## 🤖 AI 與 LLM 安全

- **PyRIT**(https://github.com/Azure/PyRIT) — Microsoft 生成式 AI 紅隊框架
- **promptfoo**(https://github.com/promptfoo/promptfoo) — LLM 評估與紅隊 CLI（矩陣測試）
- **Garak**(https://github.com/NVIDIA/garak) — NVIDIA LLM 漏洞掃描器（probing 庫）
- **Giskard**(https://github.com/Giskard-AI/giskard) — ML/LLM 測試框架（漏洞掃描）
- **Guardrails AI**(https://github.com/guardrails-ai/guardrails) — LLM 輸出護欄框架
- **NeMo Guardrails**(https://github.com/NVIDIA/NeMo-Guardrails) — NVIDIA 對話護欄框架
- **Meta Llama Prompt Guard 2**(https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M) — 輸入注入/越獄檢測模型
- **PurpleLlama**(https://github.com/meta-llama/PurpleLlama) — Meta Llama 安全評估工具
- **HarmBench**(https://github.com/centerforaisafety/HarmBench) — 越獄攻擊標準化基準
- **Counterfit**(https://github.com/Azure/counterfit) — Azure AI 紅隊工具
- **LLM Guard**(https://github.com/protectai/llm-guard) — LLM 輸入/輸出保護庫
- **EasyJailbreak**(https://github.com/EasyJailbreak/EasyJailbreak) — 越獄攻擊研究框架
- **ModelScan**(https://github.com/protectai/modelscan) — 掃描 pickle 模型檔案嘅惡意代碼
- **Fickling**(https://github.com/trailofbits/fickling) — 不安全 pickle 反編譯分析
- **Rebuff**(https://github.com/protectai/rebuff) — prompt 注入防禦（多層檢測）
- **LLAMATOR**(https://github.com/LLAMATOR-Core/llamator) — prompt fuzzing 框架
- **LangKit**(https://github.com/whylabs/langkit) — LLM 對話數據提取（PII 等）
- **🆕 Adversarial Robustness Toolbox**(https://github.com/Trusted-AI/adversarial-robustness-toolbox) — IBM 對抗魯棒性工具箱（ML 模型攻防）
- **🆕 OWASP Top 10 for LLM**(https://genai.owasp.org) — LLM 十大風險清單與指引

## 📱 流動設備安全

- **MobSF**(https://github.com/MobSF/Mobile-Security-Framework-MobSF) — 移動應用安全測試框架（Android/iOS 自動化）
- **Frida**(https://frida.re/) — 動態 instrumentation 框架（見逆向章節）
- **Objection**(https://github.com/sensepost/objection) — 基於 Frida 嘅運行時探索 toolkit
- **Jadx**(https://github.com/skylot/jadx) — DEX 反編譯為 Java（圖形+CLI）
- **Apktool**(https://github.com/iBotPeaches/Apktool) — APK 反編譯與重打包
- **Drozer**(https://github.com/ReversecLabs/drozer) — Android 攻擊面測試框架
- **Androguard**(https://github.com/androguard/androguard) — Android APK 分析庫（Python）
- **FlowDroid**(https://github.com/secure-software-engineering/FlowDroid) — Android 污點分析（taint analysis）
- **APKLeaks**(https://github.com/dwisiswant0/apkleaks) — Android 敏感數據洩露檢測
- **Pithus**(https://github.com/Pithus/bazaar) — MobSF 嘅開源平台版（多用戶）
- **blutter**(https://github.com/worawit/blutter) — 自動化移動逆向（Frida 驅動）
- **hermes-dec**(https://github.com/P1sec/hermes-dec) — Hermes 字節碼反編譯器（React Native）
- **Corellium**(https://www.corellium.com/) — iOS/Android 虛擬設備（商業）

## 🏠 IoT、硬件、汽車與工控安全

- **Flipper Zero**(https://flipperzero.one/) — 多功能硬件工具（RFID/NFC/Sub-GHz/紅外）
- **ChipWhisperer**(https://chipwhisperer.readthedocs.io/en/5.7.0/getting-started.html) — 側信道攻擊平台（功耗/電磁）
- **JTAGulator**(https://github.com/grandideastudio/jtagulator) — JTAG/SWD 引腳自動發現
- **Bus Pirate**(https://github.com/BusPirate/Bus_Pirate) — 硬件除錯接口萬用表
- **Flashrom**(https://github.com/flashrom/flashrom) — Flash 晶片讀寫工具
- **OpenOCD**(https://openocd.org/) — JTAG 除錯伺服器
- **Binwalk**(https://github.com/ReFirmLabs/binwalk) — 固件分析標準（提取檔案系統）
- **FirmAE**(https://github.com/pr0v3rbs/FirmAE) — 固件自動化漏洞挖掘
- **QEMU**(https://www.qemu.org/) — 機器模擬（固件模擬運行）
- **KillerBee**(https://github.com/riverloopsec/killerbee) — 802.15.4/ZigBee 安全測試
- **nRF Connect**(https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-mobile) — BLE 開發除錯 app（Nordic）
- **CAN 工具箱**(https://github.com/linux-can/can-utils) — 汽車 CAN bus 工具組：can-utils、CANToolz、Caring Caribou、CANable/CANtact
- **GRASSMARLIN**(https://github.com/nsacyber/GRASSMARLIN) — ICS/SCADA 網絡可視化（NSA）
- **ModbusPal / PyModbus**(https://github.com/bashwork/pymodbus) — Modbus 協議模擬與操作
- **OpenPLC**(https://github.com/thiagoralves/OpenPLC_v3) — 開源 PLC 平台（安全研究用）
- **Protofire**(https://github.com/ridpath/protofire) — 工控協議 fuzzer
- **Saleae Logic**(https://www.saleae.com/) — 邏輯分析儀（硬件，商業）

## 🔐 加密、私隱與匿名

- **GnuPG (GPG)**(https://gnupg.org/) — 加密/簽章標準工具
- **OpenSSL**(https://www.openssl.org/) — 加密庫與命令行工具
- **age**(https://github.com/FiloSottile/age) — 現代檔案加密工具（簡單、安全）
- **Step CLI**(https://smallstep.com/cli/) — smallstep 證書/PKI 工具（自動證書管理）
- **VeraCrypt**(https://www.veracrypt.fr/) — 磁碟/容器加密（TrueCrypt 嘅後繼者）
- **Cryptomator**(https://cryptomator.org/) — 雲端檔案加密（透明加密）
- **CyberChef**(https://gchq.github.io/CyberChef/) — 數據編碼/加密/解碼瑞士刀（GCHQ）
- **Dcode**(https://www.dcode.fr/) — 古典密碼識別與解碼
- **Cryptii**(https://cryptii.com/) — 在線加密工具箱
- **KeePassXC**(https://keepassxc.org/) — 本地密碼管理器（開源標準）
- **Bitwarden**(https://bitwarden.com/) — 密碼管理器（開源+雲端同步）
- **Signal**(https://signal.org/) — 加密訊息標準 app
- **Proton Mail / Proton VPN**(https://proton.me/) — 私隱導向服務（免費計劃可用）
- **Mullvad VPN**(https://mullvad.net/) — 私隱導向 VPN（匿名註冊）
- **Tuta**(https://tuta.com/) — 加密 email（開源）
- **Tor Browser**(https://www.torproject.org/) — 匿名瀏覽標準
- **Mullvad Browser**(https://mullvad.net/en/browser) — 抗指紋瀏覽（配合 Tor）
- **LibreWolf**(https://librewolf.net/) — 私隱加固 Firefox
- **Tails**(https://tails.net/) — Amnesic 匿名操作系統（Tor 全套）
- **Whonix**(https://www.whonix.org/) — 匿名操作系統（雙 VM 架構）
- **Qubes OS**(https://www.qubes-os.org/) — 安全為本操作系統（虛擬化隔離）
- **GrapheneOS**(https://grapheneos.org/) — 加固 Android（Pixel 專用）
- **OnionShare**(https://onionshare.org/) — 匿名檔案分享（過 Tor）
- **SearXNG**(https://searxng.org/) — 開源元搜尋引擎（自託管）
- **DuckDuckGo**(https://duckduckgo.com/) — 私隱搜尋
- **uBlock Origin**(https://ublockorigin.com/) — 最強 ad blocker（擋 malvertising）
- **SimpleLogin**(https://simplelogin.io/) — email alias 服務（防 tracking）

## 🧪 學習平台與練習環境

- **Hack The Box**(https://www.hackthebox.com/) — 滲透練習平台（Starting Point 適合新手）
- **TryHackMe**(https://tryhackme.com/) — 引導式安全學習路徑（新手友好）
- **PortSwigger Web Security Academy**(https://portswigger.net/web-security) — Web 安全免費標準課程（Burp 廠商出品）
- **OverTheWire**(https://overthewire.org/) — Linux／保安關卡遊戲（wargames）
- **picoCTF**(https://picoctf.org/) — CMU 初中級 CTF 平台（免費）
- **Root-Me**(https://www.root-me.org/) — 法語起源、全球通用嘅挑戰平台
- **pwn.college**(https://pwn.college/) — Arizona State 二進制/pwn 課程平台
- **Hacker101 CTF**(https://ctf.hacker101.com/) — HackerOne Web 安全 CTF（免費）
- **VulnHub**(https://www.vulnhub.com/) — 可下載 vulnerable VM 庫
- **CyberDefenders**(https://cyberdefenders.org/) — 藍隊/DFIR 練習平台
- **Blue Team Labs Online**(https://blueteamlabs.online/) — 藍隊練習平台（免費層）
- **LetsDefend**(https://letsdefend.io/) — SOC 分析練習平台
- **RangeForce Community**(https://www.rangeforce.com/) — 防禦性安全練習（免費社群版）
- **CTFtime**(https://ctftime.org/) — 全球 CTF 賽事日曆
- **CTFd**(https://ctfd.io/) — 自建 CTF 平台標準
- **🆕 DVWA**(https://github.com/ethicalhack3r/DVWA) — Damn Vulnerable Web Application（本地練習）
- **🆕 OWASP Juice Shop**(https://github.com/juice-shop/juice-shop) — 最流行嘅 vulnerable Web app（現代架構）
- **🆕 WebGoat**(https://github.com/WebGoat/WebGoat) — OWASP 教學用 vulnerable app
- **🆕 bWAPP**(https://sourceforge.net/projects/bwapp/) — 另一套 vulnerable web app（大量漏洞類型）

## 📰 新聞、博客與研究資源

- **Krebs on Security**(https://krebsonsecurity.com/) — 網絡安全調查新聞標準
- **Schneier on Security**(https://www.schneier.com/) — Bruce Schneier 安全觀點博客
- **The Hacker News**(https://thehackernews.com/) — 安全新聞快報
- **Bleeping Computer**(https://www.bleepingcomputer.com/) — 安全新聞與勒索軟件追蹤
- **Dark Reading**(https://www.darkreading.com/) — 企業安全新聞
- **SecurityWeek**(https://www.securityweek.com/) — 安全行業新聞
- **CyberScoop**(https://cyberscoop.com/) — 政策同威脅新聞
- **Google Project Zero**(https://googleprojectzero.blogspot.com/) — 漏洞研究標準（90 天披露政策）
- **Mandiant Blog**(https://www.mandiant.com/resources/blog) — 入侵研究同 threat 報告
- **Check Point Research**(https://research.checkpoint.com/) — 威脅研究（每月數據報告）
- **Cisco Talos Intelligence**(https://blog.talosintelligence.com/) — 威脅研究團隊博客
- **Securelist (Kaspersky)**(https://securelist.com/) — 威脅研究（APAC 覆蓋良好）
- **Malwarebytes Labs**(https://www.malwarebytes.com/blog) — 消費級威脅研究
- **SentinelLabs**(https://www.sentinelone.com/labs/) — 威脅研究（ShadowBrokers 等追蹤）
- **CISA Advisories**(https://www.cisa.gov/news-events/cybersecurity-advisories) — 美國網絡安全局警報（AA25-xxx 格式）
- **UK NCSC**(https://www.ncsc.gov.uk/) — 英國國家網絡安全中心
- **ASD ACSC Alerts**(https://www.cyber.gov.au/) — 澳洲信號局警報
- **CERT-FR (ANSSI)**(https://www.cert.ssi.gouv.fr/) — 法國網安局（VDA 高質量）
- **SANS Internet Storm Center**(https://isc.sans.edu/) — 每日威脅摘要與 handler 日記
- **The DFIR Report**(https://thedfirreport.com/) — 真實入侵事件完整覆盤（高質量）
- **The Record**(https://therecord.media/) — Recorded Future 新聞
- **Risky Business**(https://risky.biz/) — 安全從業員 podcast 標準
- **Hak5**(https://hak5.org/) — 硬件黑客 podcast/節目
- **Seytonic**(https://www.youtube.com/c/Seytonic) — 紅隊 YouTube（MalDev 高質量）
- **John Hammond**(https://www.youtube.com/c/JohnHammond010) — malware 分析 YouTube（教學友好）
- **David Bombal**(https://www.youtube.com/c/DavidBombal) — 網絡安全 YouTube（初學友好）
- **MITRE ATT&CK**(https://attack.mitre.org/) — 對手戰術知識庫（防禦映射標準）
- **Exploit-DB**(https://www.exploit-db.com/) — exploit 存檔庫（含 Google Hacking DB）
- **Zero Day Initiative**(https://www.zerodayinitiative.com/) — 漏洞賞金計劃同披露研究
- **NIST Cybersecurity Framework**(https://www.nist.gov/cyberframework) — 安全框架標準（企業對接常用）
- **🆕 OWASP**(https://owasp.org) — Web 安全標準：Top 10、ASVS、Cheatsheets、Testing Guide

## 🐧 滲透測試發行版

- **Kali Linux**(https://www.kali.org/) — 滲透測試發行版標準（OffSec 維護）
- **Parrot Security OS**(https://www.parrotsec.org/) — 輕量滲透/安全發行版（滲透向）
- **BlackArch Linux**(https://blackarch.org/) — Arch 基礎，數千個安全工具
- **Pentoo**(https://www.pentoo.ch/) — Gentoo 基礎嘅滲透發行版
- **CAINE**(https://www.caine-live.net/) — 數碼取證發行版（見取證章節）
- **BackBox**(https://www.backbox.org/) — Ubuntu 基礎滲透發行版
- **ArchStrike**(https://archstrike.org/) — Arch 安全工具倉庫
- **SELKS**(https://www.stamus-networks.com/open-source) — Stamus 開源 NSM 發行版（以 Suricata 為核心）
- **SamuraiWTF**(https://github.com/SamuraiWTF/samuraiwtf) — Web 滲透測試套裝
- **PentestBox**(https://pentestbox.org/) — Windows 便攜滲透環境
- **Fedora Security Lab**(https://labs.fedoraproject.org/security/) — Fedora 安全工具 spin

## ⚖️ 負載測試（合法用途）

- **🆕 stress-ng**(https://github.com/ColinIanKing/stress-ng) — 系統資源壓力測試（CPU/記憶體/IO）
- **🆕 Artillery**(https://github.com/artilleryio/artillery) — 現代負載測試（JS 編寫，CLI 操作）
- **🆕 hey**(https://github.com/rakyll/hey) — HTTP 負載測試（簡單易用）
- **🆕 wrk**(https://github.com/wg/wrk) — HTTP benchmark 工具（高速）
- **🆕 k6**(https://k6.io/) — 開發者為本嘅負載測試（Grafana 生態）
- **🆕 ApacheBench (ab)**(https://httpd.apache.org/docs/2.4/programs/ab.html) — HTTP 負載測試（Apache 內建，最簡單）

## 🙏 致謝與授權

- 起點與感謝：[yogsec/Hacking-Tools](https://github.com/yogsec/Hacking-Tools)、[1N3/Hacking-Tools](https://github.com/1N3/Hacking-Tools)

- 篩選、重組與補充：Stanley ＋ Hermes Agent（2026-12）

- 本清單以 MIT License 發佈

