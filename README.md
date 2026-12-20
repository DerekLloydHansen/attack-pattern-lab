# 101 Attack Patterns

Interactive, step-through demos of 101 common attack patterns drawn from [CAPEC](https://capec.mitre.org/), [MITRE ATT&CK](https://attack.mitre.org/), [MITRE ATLAS](https://atlas.mitre.org/), [CWE](https://cwe.mitre.org/), and the OWASP Top 10 lists (Web 2025, API 2023, LLM 2025), covering web, injection, credential, malware, network, wireless, physical, hardware, crypto, supply-chain, and AI attacks. Each demo is tagged with its related ATT&CK/ATLAS techniques, CWEs, and Top 10 categories, which are also searchable.

A second tab, **Pass-offs**, has 10 challenges (SQL injection, XSS, broken access control, email header forensics, hash cracking, port-scan analysis, a weak cipher, disguised filenames, prompt injection, and spray-vs-brute-force log analysis). Each has three quiz questions plus a hands-on task inside a safe in-browser simulation. Open it directly with `#passoffs`. Built for CYBER 266. Every demo is a conceptual walkthrough; none contains a working exploit.

## Run locally

It's a single static page with no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy

Works as-is on GitHub Pages (Settings → Pages → deploy from `main`, root folder), Netlify, or any static host.

Progress ("explored" cards) is saved in the browser's `localStorage`.
