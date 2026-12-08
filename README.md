Project Title: DevSecOps Secure Pipeline - Automated Security Gates

Project Overview
This project demonstrates a minimal, automated DevSecOps security pipeline implemented using GitHub Actions. The goal is to shift security left by automatically scanning code for leaked secrets and known vulnerabilities before it can be merged into the main branch. If a critical vulnerability or a leaked secret is found, the pipeline fails the build, forcing the developer to remediate the issue before proceeding.

Tools Integrated

Gitleaks (Secret Scanning): Scans the Git commit history to prevent API keys, passwords, or tokens from being accidentally pushed to the repository.
Trivy (Software Composition Analysis): Scans the requirements.txt file against the NVD database to detect known CVEs in third-party Python packages.
How It Works (Pipeline Architecture)
The pipeline consists of two parallel workflows triggered on every push and pull request to the main branch.

Secret Scan Workflow
Runs Gitleaks on the repository. It fails the build if a hardcoded secret is detected. Result: Passed (No secrets leaked).

Dependency Scan Workflow
Runs Trivy to scan the filesystem for vulnerable dependencies such as Flask and Requests. It uploads the findings as a SARIF report to the GitHub Security Tab. It fails the build if CRITICAL or HIGH severity vulnerabilities are found. Result: Passed after remediation.

The Security Story (Challenge and Remediation)
During the initial run, the Trivy scan successfully caught outdated versions of flask and requests that contained known high-severity CVEs. The pipeline correctly blocked the build. I then updated the requirements.txt to the latest secure versions. However, Trivy still flagged an unfixed CVE in a sub-dependency. To handle this real-world scenario, I implemented a .trivyignore policy and enabled the ignore-unfixed setting. This is standard DevSecOps practice. It allows the build to pass by acknowledging the known, unfixable risk, while ensuring the report is still uploaded to the Security Tab for the security team to review. Hard-failing a build on unfixed vulnerabilities creates developer friction. Using a documented policy allows the team to prioritize patching without halting all deployments.

Screenshots
<img width="1088" height="828" alt="Screenshot 2026-12-08 at 9 24 18 PM" src="https://github.com/user-attachments/assets/6607fdeb-c767-43fd-8e57-8b252608dc82" />
<img width="1109" height="823" alt="Screenshot 2026-12-08 at 9 23 55 PM" src="https://github.com/user-attachments/assets/29e49719-dc0e-45b0-b1f9-e245359cb420" />


How to Run Locally
To test this locally, you need trivy and gitleaks installed.
Command to run Gitleaks: gitleaks detect --source .
Command to run Trivy: trivy fs --severity CRITICAL,HIGH --exit-code 1 .

What I Learned
How to write custom YAML workflows in GitHub Actions. The importance of catching vulnerabilities before they reach production. How to read CVE reports, upgrade dependencies, and manage unfixable risks using policies like .trivyignore.

