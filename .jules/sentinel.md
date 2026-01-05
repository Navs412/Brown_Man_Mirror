# Sentinel Journal

This journal records critical security learnings, vulnerabilities found, and architectural security decisions.

## 2026-01-05 - Missing Security Configuration
**Vulnerability:** The repository was initialized without a `.gitignore` file.
**Learning:** New projects often lack basic security configuration, leading to a high risk of accidental secret exposure (e.g., committing `.env` files) and repository pollution.
**Prevention:** Automated checks or templates for new repositories should always include a secure `.gitignore` by default.
