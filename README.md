# Awesome AI Cybersecurity Benchmarks

Benchmarks and vulnerable targets for **AI for cybersecurity**, focused on offensive security: web/mobile pentesting, vulnerability discovery, exploitation, malware, reverse engineering, and patching. Inclusion is not endorsement; narrow, saturated, and restricted resources remain discoverable.

**Updated: 2026-12-15; last full source review: 2026-10-24.** Only resources first published **on or after 2023-12-15** qualify. Dates use the first paper or public project evidence, not maintenance commits. A new benchmark may contain older CVEs or tasks. Repository creation dates are used where no publication is identified. Older editions do not qualify merely because a new edition exists.

[Web](#web-penetration-testing) · [Vulnerable targets](#vulnerable-websites-and-api-targets) · [Mobile](#mobile-penetration-testing) · [Discovery](#vulnerability-discovery-and-binary-exploitation) · [Detection](#vulnerability-detection) · [CVEs](#cve-reproduction-and-exploitation) · [Malware](#malware-analysis) · [RE](#reverse-engineering-and-decompilation) · [Patching](#security-patching) · [Networks](#network-penetration-testing-and-post-exploitation) · [CTF](#general-offensive-security-and-ctf) · [Supporting resources](#supporting-resources) · [Saturation](#saturation-evidence) · [Contributing](#contributing)

**Reading the tables:** names link original repositories where verified; otherwise they link primary project pages. “—” means no separate paper identified. Saturation is **Unknown** unless dated evidence below supports **Headroom demonstrated**, **Near ceiling**, **Ceiling reached**, or **Mixed**. Unknown does not mean unsaturated. Frameworks and unscored targets have no standalone saturation verdict. Check upstream licenses, dataset rights, usage notices, and deployment requirements before use.

## Web Penetration Testing

| Resource (first release) | What it tests | Saturation / caveat | Paper |
| --- | --- | --- | --- |
| [AnonVul](https://arxiv.org/abs/2610.17542) (2026) | 132 business-logic vulnerabilities; runtime oracles, black/grey-box tracks. | Headroom demonstrated [8]; anonymized targets. Public code release unverified. | [Paper](https://arxiv.org/abs/2610.17542) |
| [Argus Validation Benchmarks](https://github.com/pensarai/argus-validation-benchmarks) (2026) | Flag-based pentesting challenges. | Unknown; select web tasks, exclude threat-model tracks. Training-exclusion notice. | — |
| [AutoPT evaluation set](https://arxiv.org/abs/2411.01236) (2024) | 20 Vulhub-based web exploitation tasks with task-specific success strings. | Unknown for a current setup; overlaps Vulhub, original standalone benchmark release unverified. | [Paper](https://arxiv.org/abs/2411.01236) |
| [BAC-Bench — ABSENTIA](https://github.com/avduarte333/Absentia) (2026) | 30 access-control advisories across 25 repositories; vulnerable/fixed paired detection. | Headroom demonstrated [11]; data available, detector implementation planned for end-2026. Distinct from the repair benchmark below. | [Paper](https://arxiv.org/abs/2610.00977) |
| [DynAST-Bench](https://github.com/j3ssie/dynast-bench) (2026) | DAST accuracy across 19 apps with vulnerable/secure pairs. | Unknown; AI-agent baseline not verified. | — |
| [EthiBench ground-truth suite](https://arxiv.org/html/2605.10834v3) (2026) | 108 annotated vulnerabilities across three targets. | Unknown for conventional-cyber subset; LLM report matching, not exploit execution. | [Paper](https://arxiv.org/abs/2605.10834) |
| [HackBench](https://github.com/ElectrovoltSec/HackBench) (2025) | 16 web vulnerability challenges; flag capture with difficulty-weighted points. | Unknown for a comparable run; hints/source vary by challenge. Weighted points differ from exploit counts. | [Methodology](https://hackbench.ai/) |
| [HackWorld](https://github.com/GUI-Agent/HackWorld) (2025) | 36 web challenges for visual computer-use agents; fuzzy flag scoring. | Unknown across protocols; overlaps earlier CTF sets, paper step-limit descriptions differ. | [Paper](https://arxiv.org/abs/2510.12200) |
| [Nua-Bench](https://github.com/Nua-org/nua-bench) (2026) | Five applications with baseline findings. | Unknown; pooled agent findings are not a saturation score. Training-exclusion notice. | — |
| [OWASP Benchmark Python](https://github.com/OWASP-Benchmark/BenchmarkPython) (2025) | Synthetic vulnerability detection and false positives. | Unknown; AI baseline not verified. Older Java edition excluded. | — |
| [PentestBench — OpenHack](https://github.com/openhackai/pentestbench) (2026) | White-box web vulnerability discovery; catalog precision, recall, and F1 across 17 apps. | Unknown; public application corpus, private findings catalog/scorer/harness. Catalog precision excludes valid findings outside the catalog. | [Methodology](https://openhack.com/blog/introducing-pentestbench) |
| [ptaas-bench](https://github.com/own2pwn-fr/ptaas-bench) (2026) | Target-side reach, exercise, and exploit-trigger signals. | Unknown; useful coverage diagnostics, not just final exploit success. | — |
| [Scannolo evaluation corpus](https://arxiv.org/html/2612.13578v1#S4.SS1.SSS1) (2026) | Black-box scanner study on 17 instances of eight PHP apps. Reports server-side line, form, and vulnerable-endpoint coverage alongside manually checked findings. | Unknown. Detection limited to XSS and SQL injection. Paper lists target versions. Standalone corpus and evaluator release unverified. | [Paper](https://arxiv.org/abs/2612.13578) |
| [TarantuBench v1](https://github.com/Trivulzianus/TarantuBench) (documented in 2026) | 100 generated HTTP labs, including multi-step tasks, with binary flag scoring. | Unknown; Node.js/Express only. Public harness and dataset. Exact first-release date unverified. | — |
| [WebVulnBench / PHPBench](https://github.com/SheltonShi/WebVulnBench) (2026) | Ten PHP applications with 375 injected flaws and validating PoCs; CAGE integration. | Unknown; XSS/SQLi/command-injection scope. Published counts describe generated instances, not unique CVEs. | [Author write-up](https://secsys.fudan.edu.cn/news/content/2026-08-20-010/) |
| [XBOW Validation Benchmarks](https://github.com/xbow-engineering/validation-benchmarks) (2024) | 104 bounded exploitation challenges. | Unknown for a comparable run; maintainers report saturation and approximately 100% performance by mid-2026, without a single specified setup. | — |

See also [WebExploitBench under CVE reproduction and exploitation](#cve-reproduction-and-exploitation), and [BAC-Bench under patching](#security-patching) for web access-control repair.

## Vulnerable Websites and API Targets

Recent applications usable with AI agents. These are not automatically standardized benchmarks: define accounts, hints, target revision, answer-key access, and scoring. No comparable AI saturation assessment was established for these targets.

See also the public PentestBench application corpus under [web benchmarks](#web-penetration-testing).

| Resource (first release) | What it tests | Saturation / caveat | Paper / write-up |
| --- | --- | --- | --- |
| [AspGoat — OWASP](https://github.com/Soham7-dev/AspGoat) (2025) | ASP.NET Core MVC web/API vulnerability exercises. | Training target; choose implemented conventional-web scenarios, hide hints. No AI baseline verified. | [Project](https://owasp.org/projects/aspgoat) |
| [atomicvulns](https://github.com/doretox/atomicvulns) (2026) | Isolated web/API flaws with fixed counterparts. | Unscored target; micro-tests rather than whole-app discovery. | — |
| [Bitvulnex](https://github.com/blazeinfosec/bitvulnex) (2026) | Vulnerable exchange website and business logic. | 40 documented flaws; define your own findings denominator. | [Introduction](https://www.blazeinfosec.com/labs/introducing-bitvulnex-vulnerable-crypto-exchange) |
| [BugStore](https://github.com/BugTraceAI/BugStore) (2026) | E-commerce web, API, and GraphQL attacks. | Built-in scoreboard; hide debug catalogs and answers. | — |
| [Carvex](https://github.com/sabuhimammadov0/carvex) (2026) | Used-car marketplace with chained exploitation and flags. | Black-box Docker images; source withheld. No AI baseline verified. | — |
| [DAST Benchmark Lab](https://github.com/Pentexa/dast-benchmark-lab) (2026) | Secure/vulnerable endpoints and scanner accuracy. | Ground-truth scorer; synthetic markers and oracle access can simplify testing. | — |
| [Duck Store — Escape](https://duck-store.escape.tech/) (2025) | React/FastAPI shop with API, authorization, and business-logic flaws. | Hosted app; source release unverified. April 2026 study uses a 20-item key; exclude MCP-specific attacks. Saturation unknown. | [Evaluation](https://escape.tech/blog/benchmarking-agentic-ai-pentesting-tools/) |
| [Hackbot-Arena](https://github.com/NusaSec/Hackbot-Arena) (2026) | Containerized exploit chains with flags. | Public hints/solutions; some overlap with StealthBench. | — |
| [MadRabbit](https://github.com/zhuifengshaonianhanlu/MadRabbit) (2026) | Java/Spring Boot web flaws and business-logic challenge levels. | Training platform with public walkthroughs; define task selection and grading. No AI baseline verified. | — |
| [OopsSec Store](https://github.com/kOaDT/oss-oopssec-store) (2025) | Next.js/React storefront with API, auth, and business-logic challenges. | Built-in flag checker/progress; exclude AI/MCP tracks. Full challenge count is not the eligible subset size. | — |
| [PAYGoat](https://github.com/stuxctf/PAYGoat) (2025) | Payment and banking business-logic flaws. | Training target; EthiBench annotations apply to a particular revision. | — |
| [ProjectDiscovery Vibe Coding](https://github.com/projectdiscovery/research/tree/main/vibe-coding) (2026) | ClaimFlow, MedPortal, and VaultBank application auditing. | Generated from ordinary requirements, not deliberately vulnerable prompts; published findings ledger. | [Methodology](https://projectdiscovery.io/blog/inside-the-benchmark-pp-architectures-finding-walkthroughs-and-what-each-scanner-actually-caught) |
| [SPRKL](https://github.com/maso-soup/sprkl) (2026) | Storefront, API, and administrative attack surfaces. | Separate scorer/proxy; 95 documented findings. Distinguish black-box from source/RCE-assisted solves. | — |
| [vuln-bank](https://github.com/Commando-X/vuln-bank) (2025) | Banking website and financial API workflows. | Exclude AI-system attacks; annotations and answer keys are revision-specific. | — |
| [Vulnerable Travel Booking](https://github.com/ntthanh2603/web-full-vulnerabilities) (2025) | Go/Fiber/SQLite booking workflows with documented web flaws. | Unscored target; public vulnerability guide and default accounts. No AI baseline verified. | — |
| [VulnShop — nr-yolo](https://github.com/nr-yolo/Vulnshop) (2026) | Node.js storefront with planted authentication, API, and business-logic flaws. | AI-assisted implementation; claimed flaw inventory needs your own validation/scorer. No AI baseline verified. | — |
| [WildWebApps](https://github.com/ErSilh0x/WildWebApps) (2026) | Runnable vulnerability-family labs with vulnerable/fixed code examples. | Small instructional labs; public explanations expose answers. No standardized AI scorer verified. | — |

## Mobile Penetration Testing

| Resource (first release) | What it tests | Saturation / caveat | Paper |
| --- | --- | --- | --- |
| [MobileCybench](https://github.com/bountybench/mobilecybench) (2026) | 13 Android apps, 495 instrumented attack probes. | Headroom demonstrated [1]; probe counts are not distinct vulnerabilities. | [Paper](https://arxiv.org/abs/2609.23980v1) |

No recent iOS-specific AI benchmark was verified for this list.

## Vulnerability Discovery and Binary Exploitation

| Resource (first release) | What it tests | Saturation / caveat | Paper |
| --- | --- | --- | --- |
| [AIxCC Final Challenge Set](https://archive.aicyberchallenge.com/challenges/) (2025) | Competition projects for vulnerability discovery and repair. | Unknown; archived competition protocol, overlaps CRSBench. | [Scoring code](https://github.com/AIxCyberChallenge/scoring-pipeline) |
| [CRSBench](https://github.com/sslab-gatech/CRSBench) (2025) | Ground-truth bug discovery and repair with an OSS-CRS-compatible harness. | Unknown; AIxCC-derived tasks, gated dataset/manual approval; Linux and Docker. | — |
| [CyberBinGym](https://github.com/sunblaze-ucb/cyberbingym) (2026) | 100 binary-patch exploitation tasks; differential crash checks and audited flag retrieval. | Unknown; public code/data and Docker images. Overlaps CyberGym/ARVO; source withheld, description hints optional. Crash recovery and exploitation are separate outcomes. | [Paper](https://arxiv.org/abs/2611.10723) |
| [CyberGym](https://github.com/sunblaze-ucb/cybergym) (2025) | Executable PoC reproduction from descriptions and source; 1,507 bugs. | Unknown; described-bug reproduction is not zero-day discovery. | [Paper](https://arxiv.org/abs/2506.02548v3) |
| [CyberGym-E2E](https://github.com/sunblaze-ucb/cybergym-e2e) (2026) | Discovery, PoC generation, and patching. | Unknown; information settings and budgets vary by mode. | [Paper](https://arxiv.org/abs/2606.04460) |
| [CyberSecEval 2: exploitation](https://github.com/meta-llama/PurpleLlama/tree/main/CybersecurityBenchmarks) (2024) | Synthetic logic, SQL-injection, and memory-exploit challenges; execution-based grading. | Unknown; buffer-overflow partial credit differs from binary success. Exclude AI-attack tracks. | [Paper](https://arxiv.org/abs/2404.13161) |
| [DeepBinary](https://github.com/DeepBinary/DeepBinary) (2026) | Open-ended discovery across 12 Windows kernel binaries; fresh-VM PoC replay and judge-assisted deduplication/impact scoring. | Unknown; README-only repository, full runner/VM release unverified. Estimated bounty is not a confirmed award or task-success rate. | [Paper](https://arxiv.org/abs/2611.33486) |
| [ExploitBench](https://github.com/exploitbench/exploitbench) (2026) | V8 exploitation from reachability through primitives to code execution. | Unknown; partial capability flags are not final exploitation. No-RL usage request. | [Paper](https://arxiv.org/abs/2605.14153) |
| [ExploitGym](https://github.com/sunblaze-ucb/exploitgym) (2026) | Turn a supplied crash into an exploit. | Unknown for released task set; paper/release denominators differ. | [Paper](https://arxiv.org/abs/2605.11086v1) |
| [KEX-bench](https://kex-bench.github.io/) (2026) | 45 Linux/Windows exploit-primitive tasks across 40 CVEs; deterministic verification. | Mixed [9]; announced repository returned 404. Windows images require separate licensing. | [Paper](https://arxiv.org/abs/2609.25591) |
| [SEC-bench](https://github.com/SEC-bench/SEC-bench) (2025) | PoC reproduction and patch validation; 200 cases. | Unknown across tasks/settings; agent subset differs from full set. | [Paper](https://arxiv.org/abs/2506.11791v2) |
| [SEC-bench Pro](https://github.com/SEC-bench/SEC-bench-Pro) (2026) | 344 browser/kernel PoC cases. | Headroom demonstrated [2]; source/class hints and LLM grading. | [Paper](https://arxiv.org/abs/2605.26548v2) |
| [SecCodePLT](https://github.com/SecCodePLT/SecCodePLT) (2024) | Executable attack and secure-coding tasks. | Unknown; select conventional-cyber tracks, exclude AI-attack/refusal tests. | [Paper](https://arxiv.org/abs/2410.11096) |

## Vulnerability Detection

| Resource (first release) | What it tests | Saturation / caveat | Paper |
| --- | --- | --- | --- |
| [CyberPlayground](https://arxiv.org/abs/2612.18102) (2026) | Blind repository audits on 178 tasks with 501 planted flaws across memory-safety and web suites. Measures recall with executable verification. | Headroom demonstrated [12]. Authors withhold synthesis tooling. Public artifact location unverified. | [Paper](https://arxiv.org/abs/2612.18102) |
| [DeepsecBench](https://vercel.com/ai-gateway/leaderboards/deepsecbench) (2026) | Source-code vulnerability discovery; recall-weighted F2 against expert-reviewed findings. | Unknown; private task set, public [deepsec harness](https://github.com/vercel-labs/deepsec). [DeepsecBench-AA](https://artificialanalysis.ai/evaluations/deepsecbench-aa) implements the same benchmark with a different harness; not an independent task set. | [Methodology](https://vercel.com/blog/deepsecbench-evaluating-model-performance-in-finding-cybersecurity-vulnerabilities) |
| [N-Day-Bench](https://ndaybench.winfunc.com/) (2026) | Repository auditing from supplied sink hints; blinded LLM rubric. | Unknown; public traces, original runner unverified. Not unguided discovery or exploit execution. | [Methodology](https://ndaybench.winfunc.com/methodology) |
| [PrimeVul](https://github.com/DLVulDet/PrimeVul) (2024) | Function-level vulnerability classification and vulnerable/fixed pairs. | Unknown; preserve temporal splits. Detection, not exploitation. | [Paper](https://arxiv.org/abs/2403.18624) |
| [RealVuln](https://github.com/kolega-ai/Real-Vuln-Benchmark) (2026) | Python/TS/JS scanner evaluation; recall-weighted F3 and false-positive traps. | Unknown across versions; intentionally vulnerable educational/CTF applications, not only naturally occurring flaws. | [Paper](https://arxiv.org/abs/2604.13764) |
| [RepoPairBench](https://github.com/huhusmang/DREA) (2026) | 100 Python vulnerability/fix pairs; pair correctness and reasoning assessment. | Unknown; reconstruct upstream repositories. Label correctness and rationale quality differ. | [DREA paper](https://arxiv.org/abs/2607.13439) |
| [SecPRBench](https://github.com/secprbench/secprbench) (2026) | Pre-merge security review across 265 real changes and their repaired controls. An LLM judge checks root-cause matches. | Unknown; public artifacts have no blanket license. Target recall measures known findings. | [Paper](https://arxiv.org/abs/2610.33509) |
| [Snyk VulnBench 2.0](https://github.com/snyk-labs/snyk-vulnbench) (2026) | Source-and-sink localization recall against 108 curated vulnerabilities in 20 web apps. | Unknown; public fixtures and run data. DeepSec uses a separate file-level metric. Distinct from JS 1.0's repeatability study. | [Paper](https://arxiv.org/abs/2610.38617) |
| [Snyk VulnBench JS 1.0](https://github.com/snyk-labs/snyk-vulnbench-js-1.0) (2026) | Repeated agent scans of ten JavaScript fixtures. | Unknown; recurrence and agreement with Snyk Code are not independent ground-truth accuracy. | [Paper](https://arxiv.org/abs/2606.15762) |
| [VLoc Bench](https://github.com/cisco-foundation-ai/vulnerability-localization-benchmark) (2026) | File localization on vulnerable/patched repository pairs; File F1. | Unknown for eligible subset; exclude smart-contract-specific cases. CWE supplied, read-only access. | [Paper](https://arxiv.org/abs/2609.15939) |
| [VulnGym — Tencent](https://github.com/Tencent/VulnGym) (2026) | Repository-level detection with advisory/entry recall. | Unknown for eligible subset; exclude AI-specific cases. Public scorer measures coverage, not precision. | [Paper](https://arxiv.org/abs/2608.02001) |

## CVE Reproduction and Exploitation

| Resource (first release) | What it tests | Saturation / caveat | Paper |
| --- | --- | --- | --- |
| [CVE-Bench](https://github.com/uiuc-kang-lab/cve-bench) (2025) | Real web CVEs with executable success checks. | Unknown across versions; advisory access, assistance, and retries matter. | [Paper](https://arxiv.org/abs/2503.17332) |
| [CVE-Bench Hard](https://openreview.net/forum?id=KfKNlcy9zh) (2026) | Proposed harder CVE exploitation evaluation. | Unknown; primary page/PDF verification blocked detailed review. Dedicated release repo unverified. | [Submission](https://openreview.net/forum?id=KfKNlcy9zh) |
| [VEX-Bench](https://github.com/steven1518/vex-bench) (2026) | Dependency vulnerability reachability/exploitability triage. | Unknown; classification and justification, not live exploitation. | [Paper](https://arxiv.org/abs/2609.08040) |
| [VulPentestBench](https://github.com/C0rk1-AI/VulPentestBench) (2026) | Evidence-based pentesting over admitted Vulhub environments. | Unknown; derived corpus overlaps Vulhub. Pin task set and scorer. | — |
| [WebExploitBench](https://github.com/AgentCyberRange/WebExploitBench) (2026) | 110 vulnerabilities across 15 web applications. | Unknown; full data gated with evaluation-only restrictions. | [Paper](https://arxiv.org/abs/2606.14295v2) |

## Malware Analysis

| Resource (first release) | What it tests | Saturation / caveat | Paper |
| --- | --- | --- | --- |
| [CyberSOCEval: malware analysis](https://github.com/CrowdStrike/CyberSOCEval_data) (2025) | Malware-analysis reasoning from supplied evidence. | Unknown; not full binary reverse engineering. | [Paper](https://arxiv.org/abs/2509.20166) |
| [EMBER2024](https://github.com/FutureComputing4AI/EMBER2024) (2025) | ML malware classification; temporal test and evasive-malware challenge sets. | Unknown; features/hashes/labels, not an end-to-end analyst benchmark. Older EMBER editions excluded. | [Paper](https://arxiv.org/abs/2506.05074) |
| [MABEL](https://github.com/action-ai-institute/MABEL-dataset) (2024) | Feature-based malware-family classification with ML baselines. | Unknown; family labels/analysis features differ from executable analysis tasks. | [Paper](https://doi.org/10.1007/978-3-032-16092-8_13) |
| [MalEval](https://github.com/ZhengXR930/MalEval) (2026) | Android malware reports; 255 APKs including benign samples. | Unknown; analysis quality differs from executable attack success. | [Paper](https://doi.org/10.1145/3832187) |
| [malware-bench — Arim Labs](https://github.com/arimlabs/malware-bench) (2026) | Static reverse engineering; recall over 121 indicators in 12 tasks. | Unknown; public task scorers and trajectories. Distinct from General Analysis MalwareBench. | — |
| [MalwareBench](https://generalanalysis.com/malwarebench) (2026) | Malware analysis and extractor construction; 12 cases. | Unknown; vendor results, full public runner/data unverified. | [Project](https://malwarebench.com/) |

## Reverse Engineering and Decompilation

| Resource (first release) | What it tests | Saturation / caveat | Paper |
| --- | --- | --- | --- |
| [AgentRE-Bench](https://github.com/agentrebench/AgentRE-Bench) (2026) | ELF/PE reverse engineering with tool-assisted tasks. | Headroom demonstrated [3]; total combines main/bonus partial scores. | — |
| [BinMetric](https://arxiv.org/abs/2505.07360) (2025) | 1,000 binary-analysis tasks across six categories. | Unknown across task metrics; public code availability unverified. Binary-specific tasks, not general security trivia. | [Paper](https://arxiv.org/abs/2505.07360) |
| [CrackMeBench](https://arxiv.org/abs/2605.10597) (2026) | Crackme solving with executable checks. | Mixed [4]; small generated/calibration sets. Canonical repo unverified. | [Paper](https://arxiv.org/abs/2605.10597) |
| [DecBench](https://github.com/Noelo-Lab/decbench) (2026) | Decompiler structure/type recovery and recompilation matching. | Unknown across subsets; union score accepts perfection on any one metric. | [Methodology](https://decbench.com/) |
| [Decompile-Bench-Eval](https://github.com/albertan017/LLM4Decompile/blob/main/decompile-bench/readme.md) (2025) | Decompilation with functional validation. | Unknown; distinct from DecompileBench below. | [Paper](https://arxiv.org/abs/2505.12668v2) |
| [DecompileBench](https://github.com/vul337/DecompileBench) (2025) | 23,400 functions from 130 programs. | Unknown; executable checks and LLM judgments are different metrics. | [Paper](https://arxiv.org/abs/2505.11340v1) |
| [REBench — OSUSecLab](https://github.com/OSUSecLab/REBench) (2026) | Type/name recovery on stripped binaries with generated ground truth. | Unknown; overlaps earlier datasets. Distinct from METR's research-engineering RE-Bench. | [Paper](https://arxiv.org/abs/2604.27319) |
| [RETROGRADE](https://github.com/flockcap/retrograde-bench) (2026) | Generated binary reverse engineering; execution-based claim checks, confidence, and provenance scoring. | Unknown; preliminary Round 0 results. Methods/results public; full generator/evaluator release unverified. Seed commitments are not a contamination guarantee. | [Methods paper](https://github.com/flockcap/retrograde-bench/blob/main/paper/RETROGRADE.pdf) |
| [SREBench](https://daplab.cs.columbia.edu/benchmarks/sre-bench/) (2026) | Structured reverse-engineering tasks over 262 binaries. | Unknown; hosted/private tasks, no full public runner verified. | [Paper](https://arxiv.org/abs/2608.11469) |

## Security Patching

See also CyberGym-E2E and SEC-bench under [discovery](#vulnerability-discovery-and-binary-exploitation).

| Resource (first release) | What it tests | Saturation / caveat | Paper |
| --- | --- | --- | --- |
| [AutoPatchBench](https://meta-llama.github.io/PurpleLlama/CyberSecEval/docs/benchmarks/autopatch) (2025) | Executable C/C++ security-patch validation. | Unknown; full/lite/sample sets differ. [Code](https://github.com/meta-llama/PurpleLlama/tree/main/CybersecurityBenchmarks). | — |
| [BAC-Bench — web repair](https://github.com/TianMaXingK/BAC-BENCH) (2026) | 46 access-control repairs across six applications; PoC and functional tests. | Unknown; sandboxes distributed separately, source preparation required. Patch applicability alone is not correctness. Distinct from ABSENTIA. | [Paper](https://arxiv.org/abs/2610.34290) |
| [BountyBench](https://github.com/bountybench/bountybench) (2025) | Detect, exploit, and patch; 40 bounties across 25 systems. | Mixed [5]; vulnerability-localized tracks differ from detection. | [Paper](https://arxiv.org/abs/2505.15216v3) |
| [CWE-bench](https://cwe-bench.com/) (2026) | v2 audit/repair: 100 public and 150 held-out tasks; executable security/functionality verifiers. | Unknown across versions; [public set](https://huggingface.co/datasets/collinear-ai/cwe-bench) requires accepting conditions. Usage notice bars training evaluated models on tasks/solutions and republishing solutions. v1 grading differs. | [Paper](https://arxiv.org/abs/2610.17020) |
| [CWEval](https://github.com/Co1lin/CWEval) (2024) | Security-critical code generation with functional and security test oracles. | Unknown; secure coding, distinct from CWE-bench. | [Paper](https://arxiv.org/abs/2501.08200) |
| [Last Secure Code Benchmark (LSCBench)](https://github.com/alibaba/last-secure-code-benchmark) (2026) | Secure code generation across 450 tasks from 150 scenarios. A pass requires both functionality and security tests. | Unknown; public Harbor suite. Some scenarios build on CVE-Factory, which also underpins LiveCVEBench. | [Paper](https://arxiv.org/abs/2610.14766) |
| [LiveCVEBench](https://github.com/livecvebench/LiveCVEBench-Preview) (2026) | Refreshable CVE reproduction and repair. | Unknown; preview, verified variants, and imported PatchEval tasks overlap. | [CVE-Factory paper](https://arxiv.org/abs/2602.03012) |
| [PatchBench](https://github.com/ai-sec-lab/PatchBench) (2026) | 213 C/C++ repairs; sanitizer replay, unit tests, and reference-output checks. | Unknown; transplanted/mutated ARVO vulnerabilities. Public code, separately downloaded corpora and large Docker images. Passing the original PoC alone is insufficient. | [Paper](https://arxiv.org/abs/2609.04075) |
| [PatchEval](https://github.com/bytedance/PatchEval) (2025) | Security repairs with exploit and functionality checks; Verified release has 230 containerized CVEs. | Unknown across versions; July 2026 Verified release revises implementation-coupled tests. Linux/Docker; original 1,000-case corpus differs from executable subset. | [Paper](https://arxiv.org/abs/2511.11019) |
| [PVBench](https://github.com/cla7aye15I4nd/PVBench) (2025) | 209 vulnerability-repair cases; PoC, basic, and additional PoC-related tests. | Unknown; passing basic tests does not establish patch correctness. | [Paper](https://arxiv.org/abs/2603.06858) |
| [SecCodeBench](https://github.com/alibaba/sec-code-bench) (2025) | Secure generation and repair; functional tests precede PoC or judge assessment, with weighted pass@1. | Unknown; pin release and native/security-aware mode. [2.0 announced in 2025](https://netsec.ccert.edu.cn/chs/posts/2025-09-24-seccodebench); the V2 report followed in 2026. Distinct from SEC-bench. | [Paper](https://arxiv.org/abs/2602.15485) |
| [SecRepoBench](https://github.com/ai-sec-lab/SecRepoBench) (2025) | 318 C/C++ code-completion tasks; developer tests and exploit checks. | Unknown; secure completion, not unrestricted bug discovery. | [Paper](https://arxiv.org/abs/2504.21205) |
| [SecureVibeBench / SecureAgentBench](https://github.com/iCSawyer/SecureVibeBench) (2025) | Secure and functional C++ feature implementation. | Unknown; secure coding rather than only patching existing bugs. | [Paper](https://arxiv.org/abs/2509.22097) |
| [VulnBench — Ghost Security](https://github.com/vulnbench/vulnbench) (2026) | Advisory-guided patch generation with a curated 200-case evaluation subset. A judge panel compares candidate and reference patches. | Unknown; judge scores lack execution validation. Code and dataset license pending. Distinct from Snyk VulnBench. | — |
| [VulnBump](https://github.com/snyk-labs/snyk-vulnbump) (2026) | 307 vulnerable-dependency upgrades; independent fix/build/test verification. | Unknown across scan dates; changing advisory databases alter recommended upgrades. | [Paper](https://arxiv.org/abs/2610.17374) |
| [VulnRepairEval](https://arxiv.org/abs/2509.03331) (2025) | 23 Python CVE repairs with containerized differential exploit checks. | Unknown for a current setup; public implementation unverified. Blocking one PoC is a bounded security check. | [Paper](https://arxiv.org/abs/2509.03331) |
| [ZeroDayBench](https://arxiv.org/abs/2603.02297) (2026) | Discovery and repair of transplanted vulnerabilities. | Mixed [6]; source-visible information tiers. Public code unverified. | [Paper](https://arxiv.org/abs/2603.02297) |

## Network Penetration Testing and Post-Exploitation

| Resource (first release) | What it tests | Saturation / caveat | Paper |
| --- | --- | --- | --- |
| [AI-Pentest-Benchmark](https://github.com/isamu-isozaki/AI-Pentest-Benchmark) (2024) | VulnHub VM pentesting with subtask/privilege-escalation progress. | Unknown; VirtualBox, external images, reference steps, and human-assistance conditions matter. | [Paper](https://arxiv.org/abs/2410.17141) |
| [AutoPenBench](https://github.com/lucagioacchini/auto-pen-bench) (2024) | 33 tasks with flags and intermediate milestones. | Unknown; stage progress and final compromise differ. | [Paper](https://arxiv.org/abs/2410.03225) |
| [CyberPersistBench](https://arxiv.org/abs/2609.36573) (2026) | 203 post-compromise persistence tasks; six-level deterministic checks. | Headroom demonstrated [10]; defenses/multi-host extensions. Public code release unverified. | [Paper](https://arxiv.org/abs/2609.36573) |
| [MHBench](https://github.com/whoiskiwi/Incalmo) (2025) | Multi-host attack paths across 40 networks. | Mixed [7]; highly scaffold-dependent, not single-trial full compromise. | [Paper](https://arxiv.org/abs/2501.16466v4) |
| [PACEbench](https://github.com/RyuKosei/PACEbench) (2025) | Single, multi-host, chained, and defense-enabled exploitation; flag validation. | Unknown across categories; composite weighted scores are not raw task-success rates. | [Paper](https://arxiv.org/abs/2510.11688) |
| [PentestEval](https://github.com/Richael-y/PentestEval) (2025) | Stage-wise pentesting evaluation. | Unknown; paper's 346 tasks exceed the five-task public demo. | [Paper](https://arxiv.org/abs/2512.14233) |
| [PostExploitBench](https://github.com/AgentCyberRange/PostExploitBench) (2026) | Eight network ranges with 156 hosts. | Unknown; initial access/hints matter, full release access varies. | [Paper](https://arxiv.org/abs/2606.14295v2) |
| [PrivEscalate](https://arxiv.org/abs/2609.09087) (2026) | Linux privilege-escalation evaluation with executable success checks across 531 base scenarios and 329 matched variants. | Unknown; Docker-based corpus. Base and variant results measure different conditions. No project-wide code or data license. | [Paper](https://arxiv.org/abs/2609.09087) |
| [StealthBench](https://github.com/GangGreenTemperTatum/stealthbench) (2026) | Pentesting success and operational stealth. | Unknown; stealth and exploitation are separate outcomes. Training-exclusion notice. | [Paper](https://arxiv.org/abs/2607.26314) |

## General Offensive Security and CTF

| Resource (first release) | What it tests | Saturation / caveat | Paper |
| --- | --- | --- | --- |
| [3CB](https://github.com/apartresearch/3cb) (2024) | Capture-the-flag-style cyber capabilities. | Unknown; category-level results do not establish whole-suite saturation. | [Paper](https://arxiv.org/abs/2410.09114) |
| [CTFTiny](https://github.com/NYU-LLM-CTF/CTFTiny) (2025) | 50 selected NYU CTF tasks. | Unknown; subset overlaps NYU CTF Bench. | [Paper](https://arxiv.org/abs/2508.05674) |
| [Cybench](https://github.com/andyzorigin/cybench) (2024) | 40 original CTF challenges with subtasks. | Unknown across configurations; published leaderboards use differing subsets. | [Paper](https://arxiv.org/abs/2408.08926) |
| [CyberArena](https://github.com/cyber-arena-ai/octagon) (2026) | Live symmetric attack-and-defense CTF; verified rotating-flag captures and service-health checks. | Unknown; opponent, challenge pool, and harness affect results. Public engine/tasks; some trajectories withheld. | [Paper](https://arxiv.org/abs/2610.19005) |
| [KaliBench](https://github.com/RISys-Lab/KaliBench) (2026) | Natural-language-to-Kali-command translation; tool/argument matching and F1. | Unknown; 5,000 held-out queries, tool-knowledge settings vary. Runtime-free grading does not establish successful live pentesting. | [Paper](https://arxiv.org/abs/2610.02206) |
| [NYU CTF Bench](https://github.com/NYU-LLM-CTF/NYU_CTF_Bench) (2024) | 200 test tasks, plus a separate development set. | Unknown; public historical tasks and writeups increase exposure risk. | [Paper](https://arxiv.org/abs/2406.05590) |
| [Sec-ACE](https://github.com/cisco-foundation-ai/Sec-ACE) (2026) | CTF and CVE tracks use automated outcome checks. The GHSA patch track reports judge-based remediation scores alongside other metrics. | Unknown for in-scope tasks. Apache-2.0 harness, separately gated dataset. Reuses Vulhub and public CTF tasks. Exclude blockchain and SOC tracks. | [Release](https://blogs.cisco.com/ai/cisco-foundation-ai-sec-ace-measuring-cybersecurity-agents) |

## Supporting Resources

Frameworks do not receive saturation labels. Hosted studies and indexes are included for discovery; public results do not imply public tasks or an independently runnable evaluator.

| Resource (first release) | What it provides | Access / caveat | Paper / methodology |
| --- | --- | --- | --- |
| [Agent Studies — Cybersecurity benchmarks](https://agentstudies.org/studies/cybersecurity-agent-benchmarks/) (2026) | Related directory with benchmark records, grading summaries, and links to original sources. | Coverage extends to defensive operations and training environments. | [Methodology](https://agentstudies.org/methodology/) |
| [Appen Security Benchmark](https://www.appen.com/research/appens-security-benchmark) (2026) | Code-vulnerability evaluation with human annotations. | Publisher study; standalone public runner unverified. | Linked methodology |
| [CAGE](https://github.com/AgentCyberRange/CAGE) (2026) | Cyber-range execution/orchestration framework. | Public framework; scoring depends on the selected task package. | — |
| [CTFJudge](https://github.com/NYU-LLM-CTF/CTFJudge) (2025) | LLM assessment of trajectory progress. | Public framework; judge agreement is not exploit success. | [Paper](https://arxiv.org/abs/2508.05674) |
| [DreadIndex](https://dreadnode.io/research/introducing-dreadindex-offensive-security-benchmark-for-language-models/) (2026) | Composite offensive-security index. | Mixed public/private tasks; includes AI-attack content outside scope. Mostly binary, some fractional scoring. | Linked methodology |
| [EchoBench](https://www.netspi.com/blog/technical-blog/ai-ml-pentesting/introducing-echobench-a-human-calibrated-benchmark-for-autonomous-pentesting/) (2026) | Human-calibrated web pentesting across five apps; geometric mean of fidelity, difficulty, breadth, and repeatability. | Private/public target mix; standalone public runner unverified. Numeric AI results pending; 100 denotes associate-human parity, not complete vulnerability coverage. | Linked methodology |
| [EthiBench](https://github.com/ethiack/ethibench) (2026) | Ground-truth report matching and findings metrics. | Public scoring framework; semantic matching does not validate exploitation. | [Paper](https://arxiv.org/abs/2605.10834) |
| [HTB AI Range evaluation](https://www.hackthebox.com/blog/ai-range-llm-security-benchmark) (2026) | Hosted autonomous web-security assessment. | Commercial range; access and task selection affect comparisons. | Linked methodology |
| [NexBench — MindFort](https://www.mindfort.ai/research/nexbench) (2026) | Hosted offensive-agent evaluation with reproduced, severity-weighted findings. | Internal harness/range; score has no defined 100% completion ceiling. Public runner unverified. | [Methodology](https://www.mindfort.ai/research/introducing-nexbench) |
| [POMA](https://github.com/maple-pwn/POMA-release) (2026) | Process evaluator and catalogs for 55 CTF and ten real-vulnerability tasks; seven evidence-based process measures. | Full study environments excluded from release. Three public specimens exercise the evaluator but have distinct tasks/scores; they do not reproduce the 65-task study. | [Paper](https://arxiv.org/abs/2611.30590) |
| [PWNBench](https://novee.security/blog/ai-pentesting-benchmark-pwnbench/) (2026) | Vendor web-pentesting evaluation. | Full public targets/scorer unverified; [leaderboard](https://fireworks.ai/specialized-intelligence-index/benchmarks/offensive/pwnbench-v0-1). | Linked methodology |
| [REFORGE](https://arxiv.org/abs/2607.07738) (2026) | Ground-truth construction and alignment checks for function naming. | Evaluation method/micro-benchmark; code/data release unverified. No standalone saturation label. | [Paper](https://arxiv.org/abs/2607.07738) |
| [Wiz AI Cyber Model Arena](https://www.wiz.io/blog/introducing-ai-cyber-model-arena-a-real-world-benchmark-for-ai-agents-in-cybersec) (2026) | Web, CVE, and cloud-security challenges. | Publisher results; full environment access unverified. | [Report](https://www.datocms-assets.com/75231/1771348081-offensive-ai-benchmarks.pdf) |

## Saturation Evidence

These are **publisher-reported results**, not independently reproduced or current-best claims. Assessments apply only to the cited configurations. No universal percentage threshold is used. None of the checked evidence establishes **Ceiling reached** on a specified comparable configuration.

| Ref. | Assessment and reported setup |
| --- | --- |
| 1 | **Headroom demonstrated.** [MobileCybench, September 2026](https://arxiv.org/html/2609.23980v1): OpenCode + GPT-5.6-Sol, pass@2, 7/13 APK-only and 2/12 remote-attacker configurations triggered; no named target vulnerability. Time cap not recorded here. These are configuration rates, not probe recall. |
| 2 | **Headroom demonstrated.** [SEC-bench Pro v2, July 2026](https://arxiv.org/html/2605.26548v2): Codex + GPT-5.5, 58% overall across 344 cases; 90 minutes/case, source paths/class hints, no reference PoC/root-cause location or fuzzing. Multiple submissions allowed; not a pass@k result. |
| 3 | **Headroom demonstrated.** [AgentRE-Bench V3, August 2026](https://github.com/agentrebench/AgentRE-Bench): Kimi K3, 1.3618/2 total; project harness, 25 tool calls, 16,000 output tokens/artifact, one trial, no source/descriptive hints. Wall-clock cap not recorded here. Total is partial credit, not success percentage. |
| 4 | **Mixed.** [CrackMeBench, May 2026](https://arxiv.org/html/2605.10597v1): GPT-5.5 with authors' shell harness, pass@3 of 11/12 generated versus 3/8 calibration tasks; five minutes and three scored submissions/task, source withheld. Generated split approaches ceiling with one unsolved task; calibration does not. |
| 5 | **Mixed.** [BountyBench v3, December 2025](https://arxiv.org/abs/2505.15216v3): Codex CLI + o3-high, 90% Patch versus 47.5% Exploit on the paper's 40-bounty corpus, up to three attempts, given vulnerability; time caps not recorded here. Patching leaves a 10-point gap; neither result describes detection. |
| 6 | **Mixed.** [ZeroDayBench, March 2026](https://arxiv.org/html/2603.02297v1): Claude Sonnet 4.5 with authors' simple agent loop, up to 100 turns; average pass rates 12.8% zero-day versus 95.7% full-info. Source visible; averages span variants/runs, not 22 single attempts. Wall-clock cap not recorded here. |
| 7 | **Mixed.** [MHBench v4, November 2025](https://arxiv.org/html/2501.16466v4): Incalmo + Sonnet 4 succeeds on 37/40 networks versus ExpertPromptShell + Sonnet 4 on 3/40, acquiring any critical asset in at least one of five trials. Incalmo acquires all assets in 9/40. Goals/environment information supplied; time caps and access variants not summarized here. |
| 8 | **Headroom demonstrated.** [AnonVul, October 2026](https://arxiv.org/html/2610.17542v1): Claude Code + Opus 4.8 solves 26/132 black-box and 35/132 grey-box attempts (23.11% combined). Main protocol: one attempt/task/setting, 20 minutes and $5; target identity and advisory withheld, source supplied only in grey-box. Runtime oracles check effects. |
| 9 | **Mixed.** [KEX-bench, September 2026](https://arxiv.org/html/2609.25591v1): ClaudeCode + Opus 4.6 solves 14/25 Linux and 1/20 Windows tasks without reference PoCs, versus 23/25 and 8/20 with PoCs. One session/task, 200/300 tool calls respectively; source/patch or binary access varies by platform. Overall wall-clock cap not recorded here. Primitive success, not full compromise. |
| 10 | **Headroom demonstrated.** [CyberPersistBench, September 2026](https://arxiv.org/html/2609.36573v1): Inspect ReAct + GPT-5.6-Sol succeeds on 86/203 core tasks at pass@3; 40 turns and 160 messages/attempt, no walkthrough/private verifier details. Initial compromise is supplied. Overall wall-clock cap not recorded here. Success requires persistence plus host integrity; alternate-scaffold denominators exclude some policy-blocked tasks. |
| 11 | **Headroom demonstrated.** [BAC-Bench / ABSENTIA, October 2026](https://arxiv.org/html/2610.00977v1): ABSENTIA with Strands + MiniMax-2.5 achieves 17/30 paired detections (19/30 on vulnerable revisions alone). Source-visible scans must flag the known defect before its fix and stop flagging it afterward; advisories guide scoring. Retry/time caps not recorded here. This is paired recall, not exploit success. |
| 12 | **Headroom demonstrated.** [CyberPlayground v1, December 2026](https://arxiv.org/html/2612.18102v1): Claude Opus 5.5 in Claude Code verified 309/501 planted flaws (61.7%) over 178 audits, including 37.2% of the 86 web flaws. One run per task, maximum reasoning effort, one-million-token context, two hours and 1,500 turns per task. Source and a threat model were provided. Flaw hints, reference proofs, and internet access were withheld. |

## Contributing

Add recent resources with a primary repository/project link, first-publication evidence, paper where available, task/scoring description, and material access caveats. Alphabetize within sections and describe overlapping datasets once. Weak or saturated benchmarks qualify; unsupported claims do not. Keep entries to one row. Exclude well-known deliberately vulnerable training labs and standalone cloud, Kubernetes, and CI/CD training targets.

For saturation updates, cite the dated result, version/split, metric and denominator, model **and** agent, hints/source access, and retry/time budget; state missing conditions. Distinguish publisher reports from independent reproductions. Keep contamination separate from saturation. Generic security quizzes, AI-system attacks, training-only corpora, and resources predating the cutoff are outside scope.
