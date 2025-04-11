# 🧪 Static Analysis & Code Quality Guidelines

Static analysis helps maintain high-quality, secure, and maintainable code. This page outlines how we use tools like **SonarQube** to enforce code standards in this repository.

---

## 🐞 Known Issues Detected by Static Analysis

These are issues currently flagged by SonarQube or other tools that require attention:

| 🔢 ID | 🧩 Description | 📂 File | 🏷️ Issue Type | Severity | 🕑 Detected On | ✅ Status |
|------|----------------|--------|--------|-------|----------------|-----------|
| 1 | Unexpected invalid hex color `#F53F3Dd0d` | `src/app/components/login/login.component.css` | Reliability | Blocker| 2025-02-11 | ✅ Fixed |
| 2 | Refactor this asynchronous operation outside of the constructor | `chat/component/channelSideBar.component.ts` | Maintainability, Reliability | High | 2025-03-15 | ✅ Fixed |
| 3 | Refactor this asynchronous operation outside of the constructor | `dialogue/add-member-channel/add-member-channel-dialogue.ts` | Maintainability, Reliability | High | 2025-03-10 | ✅ Fixed |
| 4 | Refactor this asynchronous operation outside of the constructor | `chat/dialogue/delete-message/delete-message.dialogue.ts` | Maintainability, Reliability | High | 2025-03-22 | ✅ Fixed |
| 5 | Refactor this asynchronous operation outside of the constructor | `chat/dialogue/join-request/join-request.dialogue.ts` | Maintainability, Reliability | High | 2025-03-22 | ✅ Fixed |


---

## 🔧 Tools Used

| Tool        | Purpose                          |
|-------------|----------------------------------|
| SonarQube   | Comprehensive static code analysis |

---

## 📦 Setup & Integration

### 1. CI Integration (GitHub Actions)

Static analysis is automatically triggered on:

- Push to any branch
- Pull requests

We use [SonarQube GitHub Action](https://github.com/SonarSource/sonarqube-scan-action):

```yaml
- name: SonarQube Scan
  uses: SonarSource/sonarqube-scan-action@v5
  with:
    projectBaseDir: ./chathaven/backend
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
```
---

## 🚦 Quality Gates

Our SonarQube setup enforces the following gates:

- No critical or blocker-level issues
- Test coverage thresholds
- No duplicated code above threshold
- No unresolved bugs or vulnerabilities

---

## 🧯 Handling False Positives

- Justified false positives can be suppressed with inline comments
- Reasoning should be documented in the pull request
- If temporary, open an issue for tracking

---

## 🧹 Periodic Maintenance

- 🔁 Review SonarQube results monthly
- 📊 Track improvements or regressions

---

## 📘 Resources

- [SonarQube Docs](https://docs.sonarsource.com/)
