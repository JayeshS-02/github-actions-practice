# GitHub Actions Practice

## Concept

**GitHub Actions** is a Continuous Integration and Continuous Deployment (CI/CD) platform that lets you automate your software development workflows directly from your GitHub repository.

---

## Table of Contents

1. [Workflows](#1-workflows)
2. [Workflow Structure](#2-workflow-structure)
3. [Important Components](#3-important-components)
4. [Workflow Triggers](#4-workflow-triggers)
5. [First GitHub Action](#5-first-github-action)
6. [Running the Workflow](#6-running-the-workflow)
7. [Benefits of GitHub Actions](#benefits-of-github-actions)
8. [References](#references)

---

## 1. Workflows

To create a GitHub Actions workflow, you need a folder called:

```text
.github/workflows
```

A **workflow** is an automated process defined in a YAML file inside this directory.

**Example:**

```text
.github/workflows/first-workflow.yml
```

---

## 2. Workflow Structure

Every workflow consists of:

| Element | Description |
|---|---|
| **Name** | Identifies the workflow |
| **Event Trigger** | Determines when the workflow runs |
| **Jobs** | Groups of tasks executed by a runner |
| **Steps** | Individual tasks within a job |
| **Actions** | Reusable units of code |

**Example:**

```yaml
name: First Workflow

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Print Message
        run: echo "Hello GitHub Actions!"
```

---

## 3. Important Components

### Workflow

A workflow is an automated process defined by a YAML file.

### Event

An event triggers the workflow execution.

Common events:

- `push`
- `pull_request`
- `workflow_dispatch`
- `schedule`

### Job

A job is a set of steps that execute on the same runner.

### Step

A step is an individual task within a job.

### Action

Actions are reusable applications that perform common tasks.

**Example:**

```yaml
uses: actions/checkout@v4
```

### Runner

A runner is a server that executes the workflow.

Common runners:

```yaml
runs-on: ubuntu-latest
runs-on: windows-latest
runs-on: macos-latest
```

---

## 4. Workflow Triggers

### Run on Push

```yaml
on:
  push:
```

### Run on Pull Request

```yaml
on:
  pull_request:
```

### Run Manually

```yaml
on:
  workflow_dispatch:
```

---

## 5. First GitHub Action

Create a file:

```text
.github/workflows/hello.yml
```

Add the following code:

```yaml
name: Hello Workflow

on:
  workflow_dispatch:

jobs:
  hello:
    runs-on: ubuntu-latest

    steps:
      - name: Display Message
        run: echo "Hello from GitHub Actions!"
```

---

## 6. Running the Workflow

1. Commit and push the workflow file.
2. Open your GitHub repository.
3. Navigate to the **Actions** tab.
4. Select **Hello Workflow**.
5. Click **Run workflow**.
6. View the workflow logs.

**Expected Output:**

```text
Hello from GitHub Actions!
```

---

## Benefits of GitHub Actions

- Automates repetitive tasks.
- Enables Continuous Integration (CI).
- Enables Continuous Deployment (CD).
- Integrates directly with GitHub.
- Supports Linux, Windows, and macOS environments.
- Provides access to reusable actions from the GitHub Marketplace.

---

## References

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Actions on GitHub](https://github.com/actions)
