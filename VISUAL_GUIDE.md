# Visual Workflow Comparison

## Scenario 03: Branch-Based CI Execution Flow

### Workflow File Structure
```
┌─────────────────────────────────────────────────────────┐
│           branch-ci.yml (GitHub Actions)                │
├─────────────────────────────────────────────────────────┤
│ Trigger: on push event                                  │
│ Branch Filter: [main, develop]                          │
│                                                          │
│ When developer pushes code:                             │
│   1. Is it pushed to 'main'? → YES → Run workflow       │
│   2. Is it pushed to 'develop'? → YES → Run workflow    │
│   3. Is it pushed to other branch? → NO → Skip workflow │
└─────────────────────────────────────────────────────────┘
```

---

## Branch Execution Decision Tree

```
        Developer Pushes Code
              │
              ├─→ Push to 'main'?
              │   └─→ YES ✓ → Execute workflow
              │       └─→ Step 1: Checkout code
              │       └─→ Step 2: Display branch name
              │       └─→ Step 3: Run validation
              │       └─→ ✓ COMPLETE
              │
              ├─→ Push to 'develop'?
              │   └─→ YES ✓ → Execute workflow
              │       └─→ Step 1: Checkout code
              │       └─→ Step 2: Display branch name
              │       └─→ Step 3: Run validation
              │       └─→ ✓ COMPLETE
              │
              └─→ Push to other branch?
                  └─→ NO ✗ → SKIP workflow
                      (e.g., feature-login, bugfix, experiment)
```

---

## Workflow Components Explained

### 1️⃣ TRIGGER (When to run)
```yaml
on:
  push:
    branches:
      - main
      - develop
```
**What it means**: 
- Listen for code push events
- Only care about pushes to `main` or `develop`
- Ignore pushes to all other branches

### 2️⃣ JOB (What to execute)
```yaml
jobs:
  branch-check:           ← Job identifier
    runs-on: ubuntu-latest ← Cloud environment
```
**What it means**:
- Create a job named `branch-check`
- Run it on GitHub's Ubuntu server

### 3️⃣ STEPS (How to execute)

#### Step 1: Get the Code
```yaml
- name: Checkout source code
  uses: actions/checkout@v4
```
- Downloads repository code into workflow

#### Step 2: Show Branch Info
```yaml
- name: Display current branch
  run: echo "Workflow running on branch: ${{ github.ref_name }}"
```
- Prints which branch triggered the workflow
- `${{ github.ref_name }}` = branch name variable

#### Step 3: Run Checks
```yaml
- name: Run basic validation
  run: echo "Code validation completed"
```
- Runs validation (could be tests, linting, builds, etc.)

---

## Real-World Example

### Scenario: Company with 3 active branches

```
Company Repository: my-app
├── main          (Production code)
├── develop       (Development code)
└── feature-login (Developer's feature work)
```

#### When Developer Pushes...

**📌 Case 1: Push to main**
```
git push origin main
↓
GitHub detects: push to 'main' ✓
↓
Checks filter: 'main' in [main, develop]? YES ✓
↓
Workflow RUNS → Serious checks (tests, quality gates)
```

**📌 Case 2: Push to develop**
```
git push origin develop
↓
GitHub detects: push to 'develop' ✓
↓
Checks filter: 'develop' in [main, develop]? YES ✓
↓
Workflow RUNS → Development checks
```

**📌 Case 3: Push to feature-login**
```
git push origin feature-login
↓
GitHub detects: push to 'feature-login' ✓
↓
Checks filter: 'feature-login' in [main, develop]? NO ✗
↓
Workflow SKIPPED → Developer works freely without CI
```

---

## Output Comparison

### ✅ When Workflow Runs (on main or develop)

```
✓ Run Name: Branch Based CI
✓ Status: Completed successfully
✓ Duration: ~10 seconds

Jobs:
  ✓ branch-check

  ✓ Checkout source code
    Uses: actions/checkout@v4
    
  ✓ Display current branch
    Workflow running on branch: main
    
  ✓ Run basic validation
    Code validation completed

Result: SUCCESS ✓
```

### ❌ When Workflow Skipped (on other branches)

```
No workflow triggered
No Actions executed
Branch: feature-login
Status: CI bypassed (not in filter list)

Reason: Branch not in [main, develop]
```

---

## Key Takeaways

| Point | Why It Matters |
|-------|----------------|
| **Selective Branching** | Only critical branches get CI checks |
| **Resource Saving** | Fewer workflow runs = Less GitHub cost |
| **Team Flexibility** | Developers can create feature branches without CI noise |
| **Controlled Deployment** | Ensure quality on main and develop only |
| **Simple Filter** | Easy to add/remove branches as needed |

---

## Quick Reference: How to Modify

Want to add another branch? Edit this section:

```yaml
on:
  push:
    branches:
      - main          ← Production
      - develop       ← Development
      - staging       ← New: Add staging environment
```

Now workflow runs on 3 branches instead of 2!

---

## Testing Checklist

After deploying to GitHub:

- [ ] Push code to `main` → Verify workflow runs
- [ ] Push code to `develop` → Verify workflow runs
- [ ] Push code to `feature-*` branch → Verify workflow does NOT run
- [ ] Check GitHub Actions tab shows only main/develop runs
- [ ] Verify branch name displays correctly in logs
