# Scenario 03 Implementation Summary

## What We Did

Created a **branch-based CI workflow** that demonstrates GitHub Actions triggered only on specific branches (`main` and `develop`), while ignoring other feature branches.

---

## Project Structure Created

```
branch-ci-demo/
├── README.md
└── .github/
    └── workflows/
        └── branch-ci.yml
```

---

## Step-by-Step Breakdown

### **Step 1: Create Project Directory**
Created `branch-ci-demo` folder to house all project files.

### **Step 2: Create Workflow File**
Location: `.github/workflows/branch-ci.yml`

**Key Components:**

```yaml
name: Branch Based CI
```
- Descriptive name for the workflow

```yaml
on:
  push:
    branches:
      - main
      - develop
```
- **Trigger**: `push` event
- **Filter**: Only runs on `main` OR `develop` branches
- **Behavior**: Does NOT run on `feature-login` or other branches

```yaml
jobs:
  branch-check:
    runs-on: ubuntu-latest
```
- **Job Name**: `branch-check`
- **Runner**: Ubuntu Latest version (cloud environment)

```yaml
steps:
  - name: Checkout source code
    uses: actions/checkout@v4
```
- **Step 1**: Clones repository code into workflow environment

```yaml
  - name: Display current branch
    run: echo "Workflow running on branch: ${{ github.ref_name }}"
```
- **Step 2**: Prints current branch name using GitHub context variable
- `${{ github.ref_name }}` is a built-in variable containing the branch name

```yaml
  - name: Run basic validation
    run: echo "Code validation completed"
```
- **Step 3**: Runs basic validation (simulated)

---

## How It Works: Branch Filtering

### ✅ **Triggers Workflow** (Branches Included)
- Push to `main` → Workflow runs
- Push to `develop` → Workflow runs

### ❌ **Does NOT Trigger** (Branches Excluded)
- Push to `feature-login` → Workflow ignored
- Push to any other branch → Workflow ignored

---

## Implementation Steps (For Actual Use)

```bash
# Step 1: Navigate to project
cd branch-ci-demo

# Step 2: Initialize Git repository
git init

# Step 3: Add all files
git add .

# Step 4: Initial commit on main
git commit -m "Added branch based CI workflow"

# Step 5: Create and switch to develop branch
git checkout -b develop

# Step 6: Create feature branch (for testing)
git checkout -b feature-login

# Step 7: Push to remote (after connecting to GitHub)
git push origin main
git push origin develop
git push origin feature-login
```

---

## Expected Behavior When Deployed

### **Scenario A: Push to main**
```
✓ Workflow starts
✓ Checkout code
✓ Display: "Workflow running on branch: main"
✓ Display: "Code validation completed"
```

### **Scenario B: Push to develop**
```
✓ Workflow starts
✓ Checkout code
✓ Display: "Workflow running on branch: develop"
✓ Display: "Code validation completed"
```

### **Scenario C: Push to feature-login**
```
✗ Workflow does NOT start
✗ No GitHub Actions triggered
```

---

## Key Learning Points

| Concept | Explanation |
|---------|------------|
| **Trigger** | `push` - runs on code push |
| **Branch Filter** | `branches: [main, develop]` - restricts to these branches only |
| **Runner** | `ubuntu-latest` - GitHub-hosted cloud environment |
| **Context Variables** | `${{ github.ref_name }}` - access workflow metadata |
| **Use Case** | Avoid running CI on every temporary branch, saving resources |

---

## Why This Matters in Real Projects

1. **Resource Efficiency**: Don't waste CI minutes on feature branches
2. **Focused Testing**: Run checks only on important branches
3. **Clean Workflows**: Teams can create feature branches without triggering automation
4. **Production Safety**: Ensure strict controls on main branch

---

## Common Mistakes to Avoid

| ❌ Mistake | ✓ Fix |
|-----------|------|
| Use `branch` instead of `branches` | Always use `branches:` (plural) |
| Misspell branch names | Match exact branch names: `main`, `develop` |
| Bad YAML indentation | Use exactly 2 spaces (not tabs) |
| Forget to push workflow file | `.github/workflows/` must be in repository |

---

## Next Steps (If Deploying to GitHub)

1. Create GitHub repository named `branch-ci-demo`
2. Clone repository locally
3. Add these files to the local clone
4. Commit and push to GitHub
5. Create `develop` branch and push
6. Create `feature-login` branch and push
7. Verify workflow runs on `main` and `develop`, but not on `feature-login`
8. Check GitHub Actions tab to see workflow runs

---

## Files Created

✓ `branch-ci-demo/.github/workflows/branch-ci.yml` - GitHub Actions workflow  
✓ `branch-ci-demo/README.md` - Project documentation

**Status**: Ready for deployment to GitHub
