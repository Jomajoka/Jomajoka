<h1 align="center">Joel Mathew Joseph</h1>

<p align="center">
  Final-year CSE student at DSU, Bangalore · I fix bugs in large open-source codebases and build security-minded tools
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/joelmathewjoseph"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:joelmkalloor@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/pulls?q=is%3Apr+author%3AJomajoka+is%3Amerged+-user%3AJomajoka"><img src="https://img.shields.io/badge/All_merged_PRs-8957E5?style=for-the-badge&logo=github&logoColor=white" alt="All my merged PRs"></a>
</p>

<p align="center"><b>Open to:</b> software engineering roles starting 2027 (Bangalore, India)</p>

---

### 🔧 Open source: merged upstream

| | Project | Stars | What I fixed | PR |
|:-:|---|---|---|---|
| <img src="https://github.com/elastic.png?size=40" width="32" alt="Elastic"> | **[Kibana](https://github.com/elastic/kibana)**<br><sub>Elastic</sub> | <img src="https://img.shields.io/github/stars/elastic/kibana?style=flat&label=%E2%98%85&color=555" alt="stars"> | In-page links in Fleet integration READMEs opened a new browser tab. Now they scroll to the right heading, including when headings have the same name. Added tests and checked it in the running app before and after. Backported to 9.6. | [<img src="https://img.shields.io/github/pulls/detail/state/elastic/kibana/309626?label=%23309626" alt="#309626">](https://github.com/elastic/kibana/pull/309626) |
| <img src="https://github.com/element-hq.png?size=40" width="32" alt="Element"> | **[Synapse](https://github.com/element-hq/synapse)**<br><sub>Matrix homeserver</sub> | <img src="https://img.shields.io/github/stars/element-hq/synapse?style=flat&label=%E2%98%85&color=555" alt="stars"> | Removed support for the unstable MSC4284 policy server across federation and the room-policy handler. Changed the tests based on maintainer review. | [<img src="https://img.shields.io/github/pulls/detail/state/element-hq/synapse/20618?label=%2320618" alt="#20618">](https://github.com/element-hq/synapse/pull/20618) |
| <img src="https://github.com/vimalloc.png?size=40" width="32" alt="flask-jwt-extended"> | **[flask-jwt-extended](https://github.com/vimalloc/flask-jwt-extended)**<br><sub>Flask JWT auth</sub> | <img src="https://img.shields.io/github/stars/vimalloc/flask-jwt-extended?style=flat&label=%E2%98%85&color=555" alt="stars"> | A security bug: when a claims loader reused one dict, claims from one token (say `role: admin`) leaked into every later token. Now the loader results are copied before use. Added regression tests, coverage stays at 100%. | [<img src="https://img.shields.io/github/pulls/detail/state/vimalloc/flask-jwt-extended/598?label=%23598" alt="#598">](https://github.com/vimalloc/flask-jwt-extended/pull/598) |

### 🕐 In review

| | Project | Stars | What it does | PR |
|:-:|---|---|---|---|
| <img src="https://github.com/elastic.png?size=40" width="32" alt="Elastic"> | **[Elastic UI (EUI)](https://github.com/elastic/eui)**<br><sub>Elastic</sub> | <img src="https://img.shields.io/github/stars/elastic/eui?style=flat&label=%E2%98%85&color=555" alt="stars"> | Moves `EuiDualRange` (a 786-line class component) to a function component with hooks. | [<img src="https://img.shields.io/github/pulls/detail/state/elastic/eui/10449?label=%2310449" alt="#10449">](https://github.com/elastic/eui/pull/10449) |
| <img src="https://github.com/qos-ch.png?size=40" width="32" alt="QOS.ch"> | **[Logback](https://github.com/qos-ch/logback)**<br><sub>Java logging</sub> | <img src="https://img.shields.io/github/stars/qos-ch/logback?style=flat&label=%E2%98%85&color=555" alt="stars"> | Hardened deserialization streams were dropping the JVM-wide `jdk.serialFilter`. Now they merge with it. | [<img src="https://img.shields.io/github/pulls/detail/state/qos-ch/logback/1097?label=%231097" alt="#1097">](https://github.com/qos-ch/logback/pull/1097) |
| <img src="https://github.com/OpenPrinting.png?size=40" width="32" alt="OpenPrinting"> | **[ipp-usb](https://github.com/OpenPrinting/ipp-usb)**<br><sub>OpenPrinting</sub> | <img src="https://img.shields.io/github/stars/OpenPrinting/ipp-usb?style=flat&label=%E2%98%85&color=555" alt="stars"> | Rejects requests with a foreign `Host` header, which blocks DNS-rebinding attacks on the local printer proxy. | [<img src="https://img.shields.io/github/pulls/detail/state/OpenPrinting/ipp-usb/152?label=%23152" alt="#152">](https://github.com/OpenPrinting/ipp-usb/pull/152) |

<sub>Also: 5 merged PRs to <a href="https://github.com/sharkohark1234/redact-sensitive/pulls?q=is%3Apr+author%3AJomajoka">redact-sensitive</a>, a zero-dependency JS secret redactor (IBAN, Google API keys, Netlify and LangSmith tokens).</sub>

**How I work:** I check for existing issues and PRs before writing code. I prove a bug with a test that fails before the fix. I run the project's own lint, type and test checks. I follow each project's contribution rules (CLAs, changelog entries, review feedback).

---

### 🚀 Featured project

**[FileDora](https://github.com/Jomajoka/filedora)**: a command-line agent that finds files from plain-language questions ("the internship notes I edited last month") using a **local** model through Ollama.
- **Safe by design:** read-only tools and no shell. Only folders you approve, enforced in code. Symlink and hard-link checks. PDF parsing runs in a separate process with time and size limits.
- **Measured:** BM25 ranking, and a 30-task evaluation set that compares it with plain keyword search.
- Python 3.12 · Ollama · CI with a guard that stops security tests being removed or skipped

### Other projects
- **[Sanrakshak FRA Atlas](https://github.com/Jomajoka/Sanrakshak_FRA_ATLAS)**: Smart India Hackathon 2025 prototype
- **[AI-EmailAssistant](https://github.com/Jomajoka/AI-EmailAssistant)**: sorts emails and pulls out tasks and deadlines with NLP, shown on one dashboard
- **[GeckoChat](https://github.com/Jomajoka/GeckoChat)**: real-time chat with Next.js and Firebase

---

### 🧰 Tech I've shipped code in

<p>
  <img src="https://skillicons.dev/icons?i=py,ts,js,java,go&perline=13" alt="Python, TypeScript, JavaScript, Java, Go">
  <br>
  <img src="https://skillicons.dev/icons?i=react,nextjs,flask,firebase,jest,maven,git,linux&perline=13" alt="React, Next.js, Flask, Firebase, Jest, Maven, Git, Linux">
</p>

**Areas:** web security hardening (auth/JWT, deserialization, DNS rebinding) · frontend refactoring · local LLM tooling
