# Zodevia — SonarQube GitHub Integration

This GitHub App connects selected repositories to our SonarQube server to enable automatic code analysis and quality reporting.

**What it does**
- Reads repository contents to run code analysis.
- Posts quality statuses and checks back to commits/PRs (where supported).
- Minimal requested permissions: read repository contents and create commit statuses/checks.

**Installation**
1. Install the GitHub App on your repository or organization.
2. Create a SonarQube connection using the GitHub App ID and uploaded private key.
3. Run analyses from CI or the Sonar scanner to send results to the Sonar server.

**Support**
Contact: support@zodevia.com

