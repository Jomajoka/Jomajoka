<h1 align="center">Joel Mathew Joseph</h1>

<p align="center">
  Final-year CSE student at DSU, Bangalore · I build backend systems and AI tools, and contribute to large production codebases and open source projects. I care about clean design, privacy, and software that holds up for the people relying on it.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/joelmathewjoseph"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:joelmkalloor@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/pulls?q=is%3Apr+author%3AJomajoka+is%3Amerged+-user%3AJomajoka+-repo%3Asharkohark1234%2Fredact-sensitive+-repo%3Azeus-3115s%2FFence-website"><img src="https://img.shields.io/badge/All_merged_PRs-8957E5?style=for-the-badge&logo=github&logoColor=white" alt="All my merged PRs"></a>
</p>

<p align="center"><b>Open to:</b> software engineering roles starting 2027 (Bangalore, India)</p>

---

### 🔧 Major open-source contributions

| Project | Stars | What I fixed | PR |
|---|---|---|---|
| <img src="https://github.com/elastic.png?size=40" width="32" alt="Elastic"><br>**[Kibana](https://github.com/elastic/kibana)**<br><sub>Elastic</sub> | <img src="https://img.shields.io/github/stars/elastic/kibana?style=flat&label=%E2%98%85&color=555" alt="stars"> | In-page links in Fleet integration READMEs opened a new browser tab. Now they scroll to the right heading, including when headings have the same name. Added tests and checked it in the running app before and after. Backported to 9.6. | [<img src="https://img.shields.io/github/pulls/detail/state/elastic/kibana/309626?label=%23309626" alt="#309626">](https://github.com/elastic/kibana/pull/309626) |
| <img src="https://github.com/element-hq.png?size=40" width="32" alt="Element"><br>**[Synapse](https://github.com/element-hq/synapse)**<br><sub>Matrix homeserver</sub> | <img src="https://img.shields.io/github/stars/element-hq/synapse?style=flat&label=%E2%98%85&color=555" alt="stars"> | Removed support for the unstable MSC4284 policy server across federation and the room-policy handler. Changed the tests based on maintainer review. | [<img src="https://img.shields.io/github/pulls/detail/state/element-hq/synapse/20618?label=%2320618" alt="#20618">](https://github.com/element-hq/synapse/pull/20618) |
| <img src="https://github.com/vimalloc.png?size=40" width="32" alt="flask-jwt-extended"><br>**[flask-jwt-extended](https://github.com/vimalloc/flask-jwt-extended)**<br><sub>Flask JWT auth</sub> | <img src="https://img.shields.io/github/stars/vimalloc/flask-jwt-extended?style=flat&label=%E2%98%85&color=555" alt="stars"> | A security bug: when a claims loader reused one dict, claims from one token (say `role: admin`) leaked into every later token. Now the loader results are copied before use. Added regression tests, coverage stays at 100%. | [<img src="https://img.shields.io/github/pulls/detail/state/vimalloc/flask-jwt-extended/598?label=%23598" alt="#598">](https://github.com/vimalloc/flask-jwt-extended/pull/598) |
| <img src="https://github.com/OpenPrinting.png?size=40" width="32" alt="OpenPrinting"><br>**[ipp-usb](https://github.com/OpenPrinting/ipp-usb)**<br><sub>OpenPrinting · IPP-over-USB daemon</sub> | <img src="https://img.shields.io/github/stars/OpenPrinting/ipp-usb?style=flat&label=%E2%98%85&color=555" alt="stars"> | Security hardening: with DNS rebinding, a web page could send print and scan requests to a USB printer through ipp-usb and read the replies. Now every request to the loopback address with a non-localhost `Host` is redirected to `localhost`. Reported the issue, then reworked the fix to the maintainer's design. Added tests for each method and `Host`. | [<img src="https://img.shields.io/github/pulls/detail/state/OpenPrinting/ipp-usb/152?label=%23152" alt="#152">](https://github.com/OpenPrinting/ipp-usb/pull/152) |
| <img src="https://github.com/dojo.png?size=40" width="32" alt="Dojo"><br>**[Dijit](https://github.com/dojo/dijit)**<br><sub>Dojo 1 UI library</sub> | <img src="https://img.shields.io/github/stars/dojo/dijit?style=flat&label=%E2%98%85&color=555" alt="stars"> | Improved security and Content Security Policy compatibility:<br>• **#214**: many widgets threw errors on pages that enforce Trusted Types. Now their HTML goes through the page's own policy.<br>• **#215**: popup background iframes used a `javascript:` URL, which triggered CSP violations. Now they are created without one.<br>• **#217**: switched the ViewSource editor plugin to the browser HTML parser so its filters catch unsafe markup that regular expressions missed.<br>Added browser regression tests for all three fixes. | [<img src="https://img.shields.io/github/pulls/detail/state/dojo/dijit/214?label=%23214" alt="#214">](https://github.com/dojo/dijit/pull/214)<br>[<img src="https://img.shields.io/github/pulls/detail/state/dojo/dijit/215?label=%23215" alt="#215">](https://github.com/dojo/dijit/pull/215)<br>[<img src="https://img.shields.io/github/pulls/detail/state/dojo/dijit/217?label=%23217" alt="#217">](https://github.com/dojo/dijit/pull/217) |

**How I work:** I check for existing issues and PRs before writing code. I prove a bug with a test that fails before the fix. I run the project's own lint, type and test checks. I follow each project's contribution rules (CLAs, changelog entries, review feedback).

---

### 🚀 Featured project

**[FileDora](https://github.com/Jomajoka/filedora)**: a command-line agent that finds files from plain-language questions ("the internship notes I edited last month") using a **local** model through Ollama.
- **Safe by design:** read-only tools and no shell. Only folders you approve, enforced in code. Symlink and hard-link checks. PDF parsing runs in a separate process with time and size limits.
- **Measured:** BM25 ranking, and a 30-task evaluation set that compares it with plain keyword search.
- Python 3.12 · Ollama · CI with a guard that stops security tests being removed or skipped

### Other projects
- **Squadron** *(in progress, private repo)*: group motorcycle ride app where riders see each other live on a map. React Native (Expo) Android app, Node/TypeScript backend with a WebSocket live hub, packaged with Docker for Azure Container Apps
- **[Sanrakshak FRA Atlas](https://github.com/Jomajoka/Sanrakshak_FRA_ATLAS)**: Smart India Hackathon 2025 prototype
- **[AI-EmailAssistant](https://github.com/Jomajoka/AI-EmailAssistant)**: sorts emails and pulls out tasks and deadlines with NLP, shown on one dashboard
- **[GeckoChat](https://github.com/Jomajoka/GeckoChat)**: real-time chat with Next.js and Firebase

---

### 🧰 Tech I've shipped code in

**Languages**<br>
<img src="https://skillicons.dev/icons?i=java,py,ts,js,go&perline=13" alt="Java, Python, TypeScript, JavaScript, Go">

**Backend & databases**<br>
<img src="https://skillicons.dev/icons?i=spring,nodejs,express,fastapi,flask,postgres,mysql&perline=13" alt="Spring Boot, Node.js, Express, FastAPI, Flask, PostgreSQL, MySQL">

**Frontend & mobile** <sub>(React, React Native / Expo)</sub><br>
<img src="https://skillicons.dev/icons?i=react,nextjs,firebase&perline=13" alt="React, React Native, Next.js, Firebase">

**Cloud & tools**<br>
<img src="https://skillicons.dev/icons?i=azure,docker,maven,jest,git,linux&perline=13" alt="Azure, Docker, Maven, Jest, Git, Linux">

**Areas:** backend development (Java, Spring Boot, REST APIs, PostgreSQL/MySQL) · cloud and containers (Docker multi-stage builds, GitHub Container Registry, Azure Container Apps via the `az` CLI) · real-time apps (WebSockets) · web security hardening (auth/JWT, deserialization, DNS rebinding) · frontend and mobile (React, React Native/Expo, TypeScript) · local LLM tooling
