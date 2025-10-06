# Understanding GitHub App for Branch Protection Bypass

## The Problem Without GitHub App

```
┌─────────────────────────────────────────────────────────────┐
│                      Protected Main Branch                   │
│  ✅ Requires PR reviews                                      │
│  ✅ Requires status checks                                   │
│  🚫 Blocks all direct pushes                                 │
└─────────────────────────────────────────────────────────────┘
                              ▲
                              │
                              │
                ┌─────────────┴─────────────┐
                │                           │
                │                           │
        ┌───────▼───────┐          ┌───────▼───────┐
        │   Developer   │          │   Release     │
        │   trying to   │          │   Workflow    │
        │     merge     │          │   trying to   │
        │      PR       │          │  push tags    │
        └───────┬───────┘          └───────┬───────┘
                │                           │
                │                           │
                ✅ ALLOWED                   ❌ BLOCKED!
            (goes through PR)           (direct push)
```

**Result:** Release workflow fails because it can't push version tags to the protected branch.

---

## The Solution With GitHub App

```
┌─────────────────────────────────────────────────────────────┐
│                      Protected Main Branch                   │
│  ✅ Requires PR reviews                                      │
│  ✅ Requires status checks                                   │
│  🚫 Blocks all direct pushes                                 │
│  ✅ EXCEPT: cse120-workshop-release-bot (GitHub App)         │
└─────────────────────────────────────────────────────────────┘
                              ▲
                              │
                ┌─────────────┼─────────────┐
                │             │             │
                │             │             │
        ┌───────▼───────┐    │    ┌───────▼───────────┐
        │   Developer   │    │    │   Release         │
        │   trying to   │    │    │   Workflow        │
        │     merge     │    │    │   (using GitHub   │
        │      PR       │    │    │    App token)     │
        └───────┬───────┘    │    └───────┬───────────┘
                │            │             │
                │            │             │
                ✅ ALLOWED    │             ✅ ALLOWED!
            (goes through PR) │      (app bypasses rule)
                              │
                    Via Bypass Exception
```

**Result:** Release workflow succeeds! It uses GitHub App credentials to bypass protection.

---

## How It Works: Step-by-Step Flow

```
1. PR Merged to Main
   │
   ├─► Triggers Release Workflow
   │
   └─► Workflow Execution:
       │
       ├─► Step 1: Checkout code
       │
       ├─► Step 2: Generate GitHub App Token
       │   │
       │   ├─► Uses APP_ID secret
       │   │
       │   ├─► Uses APP_PRIVATE_KEY secret
       │   │
       │   └─► Creates temporary token (1 hour validity)
       │
       ├─► Step 3: Semantic Release
       │   │
       │   ├─► Analyzes commits
       │   │
       │   ├─► Determines new version
       │   │
       │   ├─► Updates version files
       │   │
       │   └─► Pushes tag using App Token ✅ (BYPASSES PROTECTION)
       │
       ├─► Step 4: Create GitHub Release
       │   │
       │   └─► Publishes release notes
       │
       └─► Step 5: Build & Push Docker Image
           │
           └─► Publishes to GHCR
```

---

## Security Model

### Without GitHub App (Using GITHUB_TOKEN)
```
┌────────────────────────────────────────────┐
│           Default GITHUB_TOKEN             │
├────────────────────────────────────────────┤
│ ✅ Can read repository                     │
│ ✅ Can write to workflow artifacts         │
│ ❌ Cannot bypass branch protection         │
│ ❌ Limited permissions                     │
│ ⚠️  Same as user who triggered workflow    │
└────────────────────────────────────────────┘
```

### With GitHub App Token
```
┌────────────────────────────────────────────┐
│        GitHub App Generated Token          │
├────────────────────────────────────────────┤
│ ✅ Can read repository                     │
│ ✅ Can write to repository (Contents)      │
│ ✅ Can bypass branch protection            │
│ ✅ Explicitly granted permissions only     │
│ ✅ Acts as service account (not a user)    │
│ ✅ Auditable in GitHub logs                │
│ ⏱️  Token expires after 1 hour             │
└────────────────────────────────────────────┘
```

---

## What Gets Stored Where

### In Your Repository (Public)
```
📁 .github/workflows/release.yml
   ├─ References: ${{ secrets.APP_ID }}
   └─ References: ${{ secrets.APP_PRIVATE_KEY }}
   
   ⚠️ Never contains actual credentials
   ✅ Safe to commit to Git
```

### In Repository Secrets (Encrypted)
```
🔒 Repository Settings → Secrets
   ├─ APP_ID: "123456"
   └─ APP_PRIVATE_KEY: "-----BEGIN RSA PRIVATE KEY-----..."
   
   🔐 Encrypted at rest
   🔐 Only accessible to workflows
   🔐 Cannot be viewed after creation
```

### In GitHub App Settings (Your Account)
```
👤 Your GitHub Account → Developer Settings → GitHub Apps
   ├─ App ID: Visible to you
   ├─ Private Key: Generated once, cannot retrieve
   └─ Permissions: Contents (Read and write)
   
   ⚙️ Controls what the app can do
   🔍 Installation logs show all actions
```

---

## Timeline: When Things Happen

```
Day 1: Workshop Start
  ├─► Create Repository (Section 1)
  ├─► Create Milestones & Issues (Section 2)
  └─► ⚠️  Setup GitHub App (Section 3) ◄── DO THIS NOW!
      │
      ├─► Create app (~5 min)
      ├─► Generate credentials (~2 min)
      ├─► Store secrets (~2 min)
      └─► Configure bypass (~3 min)

Day 1: Development Begins
  ├─► Setup Dev Environment (Section 4)
  ├─► Add Health Endpoint (Section 5)
  └─► Setup CI & Docker (Section 6)
      └─► Create release.yml (uses GitHub App credentials)

Day 1: First PR
  ├─► Create Pull Request (Section 7)
  ├─► Review & Approve
  ├─► Merge to Main
  └─► ✅ Release Workflow Runs Successfully!
      └─► Creates v0.1.0 release
```

**Critical:** If you skip Section 3, your first PR merge will trigger the release workflow, which will fail because it can't push to the protected branch!

---

## Troubleshooting Decision Tree

```
Release Workflow Failed?
│
├─► Error: "Resource not accessible by integration"
│   └─► Fix: Check GitHub App permissions
│       └─► Go to: App Settings → Permissions → Contents → Read/write
│
├─► Error: "Token does not have permission"
│   └─► Fix: Reinstall app on repository
│       └─► Go to: App Settings → Install App → Reinstall
│
├─► Error: Still blocked by branch protection
│   └─► Fix: Add app to bypass list
│       └─► Go to: Repo Settings → Branches → Edit Rule → Add Bypass
│
└─► Error: "Invalid private key format"
    └─► Fix: Recopy entire .pem file
        └─► Include: -----BEGIN RSA PRIVATE KEY-----
            └─► Include: -----END RSA PRIVATE KEY-----
```

---

## Comparison: Before vs After

### Before GitHub App Setup
```
❌ Manual workarounds needed
   ├─► Disable branch protection to merge
   ├─► Manually create version tags
   ├─► Manually create releases
   └─► Re-enable branch protection
   
😓 Tedious and error-prone
🐛 Easy to forget steps
⚠️  Leaves branch unprotected temporarily
```

### After GitHub App Setup
```
✅ Fully automated
   ├─► Branch always protected
   ├─► Automatic version bumping
   ├─► Automatic release creation
   └─► Automatic Docker publishing
   
🎉 One-time setup
🤖 Consistent and reliable
🔒 Security maintained
```

---

## Key Takeaways

1. **Timing is Critical**: Set up GitHub App BEFORE first PR merge
2. **One-Time Setup**: Configure once, works forever
3. **Security First**: App has minimal, specific permissions
4. **Automation Friendly**: Enables full CI/CD pipeline
5. **Best Practice**: Industry-standard approach for protected branches

## Need More Help?

- 📖 [Full Instructions](./03.-Setup-GitHub-App-for-Releases.md)
- 📋 [Quick Reference](./GitHub-App-Setup-Summary.md)
- 💬 Ask your instructor or TA if stuck
