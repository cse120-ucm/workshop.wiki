# GitHub App Setup Summary

This file provides a quick reference for the GitHub App setup process detailed in [Section 3](./03.-Setup-GitHub-App-for-Releases.md).

## Quick Reference

### Why?
Branch protection prevents automated workflows from pushing to `main`. A GitHub App with bypass permissions solves this.

### When?
**Complete this BEFORE merging your first pull request** (after section 2, before section 3).

### What You Need:
1. GitHub App created on your personal account
2. App ID (a number)
3. Private key (.pem file)
4. Both stored as repository secrets
5. App added to branch protection bypass list
6. Workflow updated to use app credentials

## Quick Steps

### 1. Create GitHub App
- Settings → Developer settings → GitHub Apps → New GitHub App
- Name: `cse120-workshop-release-bot` (or similar)
- Permissions: Contents (Read and write)
- Install on your repository

### 2. Generate Credentials
- Copy App ID
- Generate private key (downloads .pem file)

### 3. Store as Secrets
Repository Settings → Secrets → Actions:
- Secret 1: `APP_ID` = your app ID number
- Secret 2: `APP_PRIVATE_KEY` = entire .pem file contents

### 4. Update release.yml
Add before "Python Semantic Release" step:
```yaml
- name: Generate GitHub App Token
  id: generate_token
  uses: tibdex/github-app-token@v2
  with:
    app_id: ${{ secrets.APP_ID }}
    private_key: ${{ secrets.APP_PRIVATE_KEY }}
```

Change all `${{ secrets.GITHUB_TOKEN }}` to `${{ steps.generate_token.outputs.token }}`

### 5. Add to Bypass List
Repository Settings → Branches → Edit main protection → Add bypass → Apps → Select your app

## Verification

After setup, merge a PR and check:
- ✅ Release workflow runs
- ✅ New version tag created
- ✅ GitHub release published
- ✅ Docker image pushed

## Troubleshooting Quick Fixes

| Error | Fix |
|-------|-----|
| "Resource not accessible" | Check app has Contents: Read/write permission |
| "Token does not have permission" | Reinstall app on repository |
| "Workflow blocked" | Add app to branch protection bypass list |
| "Invalid private key" | Re-copy entire .pem file including BEGIN/END lines |

## Full Documentation
See [03.-Setup-GitHub-App-for-Releases.md](./03.-Setup-GitHub-App-for-Releases.md) for detailed step-by-step instructions with screenshots and explanations.
