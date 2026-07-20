### Reet Sharma

Security Engineer at Star Health Allied Insurance, Pune. I spend most of my time breaking web apps, APIs, and Android apps on purpose, then trying to make sure the fixes actually stick in CI/CD instead of living in a spreadsheet somewhere.

Currently focused on:
- Wiring security scanning (SAST/SCA) directly into pipelines instead of bolting it on after release
- API and business-logic testing — the stuff automated scanners tend to miss
- Poking at LLM/AI security as it starts showing up in more of our stack

**What's in this profile:**
- [`apisec-scanner`](https://github.com/exho-rose/apisec-scanner) — a CLI tool for catching common OWASP API Top 10 misconfigurations (missing security headers, CORS wildcards, JWT `alg:none`, missing rate limiting) before an app ships
- [`secure-cicd-pipeline`](https://github.com/exho-rose/secure-cicd-pipeline) — a GitHub Actions template that gates PRs on Semgrep, Trivy, and Gitleaks findings, with severity thresholds instead of "scan and ignore"
- [`iac-security-scanner`](https://github.com/exho-rose/iac-security-scanner) — scans Terraform for public S3 buckets, wildcard IAM policies, open security groups, unencrypted storage, and hardcoded secrets before `apply`
- [`k8s-hardening-linter`](https://github.com/exho-rose/k8s-hardening-linter) — flags Kubernetes manifests running as root, privileged, on the host network, or missing resource limits/read-only filesystems
- [`cloud-iam-auditor`](https://github.com/exho-rose/cloud-iam-auditor) — audits AWS IAM policies, stale access keys, missing MFA, open security groups, and public S3 buckets; runs against real accounts or a bundled mock dataset
- [`cicd-secrets-vault-demo`](https://github.com/exho-rose/cicd-secrets-vault-demo) — pattern for keeping secrets encrypted at rest with SOPS + age and decrypting only inside the CI pipeline, never in plaintext in git

Stack I work in most: Python, Bash, Burp Suite, GitLab CI/Jenkins, AWS/Azure/GCP, Docker/Kubernetes.

Reach me: s.reetify@gmail.com · [LinkedIn](https://www.linkedin.com/in/exho-rose/)
