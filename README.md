<p align="center">
  <img src="banner.jpg" alt="BOLA KRAKEN v4.0 APEX" width="100%">
</p>

<h1 align="center">🦑 BOLA KRAKEN v4.0 APEX</h1>

<p align="center">
  <strong>Elite Broken Object Level Authorization hunter</strong><br>
  Multi-session · GraphQL · Cross-Auth · CVSS 3.1 · Triage · Burp/ffuf ready
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-4.0.0--apex-00ff9d?style=for-the-badge&logo=github" alt="version">
  <img src="https://img.shields.io/badge/focus-BOLA%20%2F%20IDOR-ff2d55?style=for-the-badge" alt="focus">
  <img src="https://img.shields.io/badge/single%20file-HTML%2BJS-3b9eff?style=for-the-badge" alt="single file">
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="license">
</p>

---

### Why this exists

Most BOLA tools are noisy, slow, or require you to already know the vulnerability exists.

**BOLA KRAKEN** is different.

It takes one or more production HAR files (User A + User B recommended), extracts every object identifier it can find, correlates them across sessions, methods, authentication contexts and time, then ranks the real candidates with CVSS 3.1 scores.

Less noise. More signal. Ready for manual validation and HackerOne.

---

### Key Features

| Feature | Description |
|---------|-------------|
| **Multi-session correlation** | Drop User A + User B HARs. Detects object IDs shared across different authenticated sessions — the strongest static BOLA signal. |
| **GraphQL Mutation BOLA** | Parses mutations + variables and flags object IDs accepted by write operations. |
| **Cross-Auth fingerprint** | Same object ID seen under different auth contexts / no-auth. |
| **Sequential & Arithmetic IDs** | Hardened detection of predictable numeric identifiers with high-value path boosting. |
| **Path / Query / Body / Response** | Full multi-source ID extraction with entropy and noise rejection. |
| **CORS + BOLA combo** | Flags endpoints that are both CORS-enabled and accept object IDs in the path. |
| **Triage system** | Mark findings as Confirmed / Interesting / False Positive. Persists per target host. |
| **Session Diff view** | Clear visual of IDs only in S1, only in S2, and shared. |
| **Noise Filter** | Aggressive mode that hides low-value and previously marked FPs. |
| **Export arsenal** | Markdown · JSON · CSV · HackerOne template · **Burp Repeater** · **ffuf** commands · Smart wordlists |
| **Keyboard navigation** | `j` / `k` to move, `Enter` to open, `Ctrl+K` to search |
| **Resizable panels** | Drag the left panel to your preferred width |

---

### Detectors included

- Sequential / Arithmetic ID clusters
- Object IDs in path (high-value path boost)
- Cross-method (read + write on same object)
- Authless endpoints accepting object IDs
- Multi-source ID leakage
- Sensitive parameters on write methods
- UUID v1 analysis
- ID harvest points (list/search endpoints)
- Request → Response ID echo
- Mass ID in body
- Ownership field hints
- GraphQL mutation BOLA
- Cross-session correlation
- Cross-auth fingerprint
- Timestamp correlation
- CORS + BOLA

---

### Quick Start

1. Download `bola-kraken-v4-apex.html`
2. Open it in Chrome / Firefox / Edge (no server needed)
3. Drag & drop one or more `.har` files
4. Prefer **two sessions** (User A + User B) for maximum power
5. Use the **Noise Filter** and triage to clean results
6. Generate Burp / ffuf / H1 PoC from the Evidence panel

> **Pro tip:** Always validate manually. This tool ranks candidates — it does not confirm exploitation.

---

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `j` / `↓` | Next finding |
| `k` / `↑` | Previous finding |
| `Enter` | Open evidence |
| `Ctrl + K` | Focus search |
| `Esc` | Close modal |

---

### Philosophy

> Less candidates. Higher confidence. Faster validation.

v4.0 APEX was built with aggressive anti-noise filters, high-value path prioritization, and multi-session correlation as first-class citizens. The goal is simple: give you the signals that actually matter for a real HackerOne report.

---

### Disclaimer

This tool is intended for authorized security testing only.  
Always obtain proper permission before analyzing traffic from any application.  
Manual confirmation of every finding is mandatory.

---

<p align="center">
  <strong>Built for hunters who actually ship reports.</strong><br>
  <sub>Happy hunting 🦑</sub>
</p>
