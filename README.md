# bug_bounty: Web Testing Methodology Playbook

My personal notes and one-liners for web application security testing, collected while doing bug bounty work on [Intigriti](https://app.intigriti.com/profile/yousuf_ali_rafi).

> **For authorised testing only.** The domains in `commands.txt` are examples from public bug bounty programs. Always check a program's scope and rules before testing.

## What's inside (`commands.txt`)
- **Recon:** subdomain enumeration (subfinder, amass, assetfinder, knockpy, github-subdomains), live host detection (httpx, httprobe), CNAME checks
- **Endpoint discovery:** waybackurls, gau, gospider, ParamSpider, directory brute-forcing with dirsearch
- **JavaScript analysis:** endpoint extraction, hidden parameter mining, secret and API key discovery
- **SQL injection:** gf patterns + sqlmap
- **XSS:** reflected XSS fuzzing with qsreplace and dalfox, blind XSS in parameters and headers
- **Other checks:** CORS misconfiguration, path traversal, password-reset endpoints

## Workflow
1. Enumerate subdomains → 2. Keep live hosts → 3. Collect URLs and parameters → 4. Filter by bug class with `gf` → 5. Test automatically → 6. **Verify manually in Burp Suite** → 7. Report.

## Tokens
Tools such as `github-subdomains` need an API token. Pass it as an environment variable, never in the file:
```bash
export GITHUB_TOKEN=your_token_here
github-subdomains -d target.com -t "$GITHUB_TOKEN"
```
