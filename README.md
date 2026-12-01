# Implementing a GitHub Repository to Compute and Collect AI Model Related Statistics

This repository contains a Python module that computes the **ModRel** performance metric for an AI model and lets users share their results, with their consent, so the main user can collect them into one dataset for training or testing models.

**How it works in one line:** you compute results with the module, answer a consent prompt, and the results are pushed to your own copy (fork) of this repository. You then open a pull request, and the main user reviews it and merges it into the shared `res.csv`.

---

## Algorithm

> 

## Requirements

- A free **GitHub account**
- **Google Colab** (the commands below use Colab notebooks)
- Python libraries: `pandas`, `numpy` (already available in Colab)

---

## Getting started (one-time setup)

### 1. Fork this repository

1. Open this repository on GitHub and sign in.
2. Click **Fork** (top right) and then **Create fork**.
3. You now have your own copy at `github.com/<your-username>/<repo-name>`.

### 2. Create a GitHub token

Pushing to GitHub always needs a token. Create it on **your own** account:

1. GitHub → your profile picture → **Settings** → **Developer settings**.
2. **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
3. Give it a name (for example `colab-push`) and choose an expiration date.
4. **Repository access** → **Only select repositories** → choose **your fork**.
5. **Permissions** → **Repository permissions** → **Contents** → **Read and write**.
6. Click **Generate token** and **copy it immediately**. GitHub shows it only once.

### 3. Save the token in Colab Secrets

1. In Colab, click the **key icon** in the left sidebar.
2. Add a new secret named `GITHUB_TOKEN` and paste the token as its value.
3. Turn on **Notebook access**.

> **Never** paste the token into a notebook cell, a screenshot, or a chat. If it is exposed, delete it under GitHub → Settings → Developer settings → Fine-grained tokens, and create a new one.

---

## Using the module

Run these steps in a Colab notebook.

### Step 1: Load your token and clone your fork

Run once per Colab session:

```python
from google.colab import userdata
token = userdata.get('GITHUB_TOKEN')
!git clone https://{token}@github.com/<your-username>/<repo-name>.git
```

Check the URL: it must be `https://` then `{token}` then `@github.com/...`. Clone **your fork**, not the main repository.

Before cloning in a later session, open your fork on GitHub and click **Sync fork** if it shows that it is behind, so you start from the latest data.

### Step 2: Load the module

The module file `module.py` is already in your cloned fork, so you don't need to download anything. Run:

```python
import sys
sys.path.append('/content/<repo-name>')
from module import *
```

(Alternative: download `<module_file>.py`, upload it to Colab with the Files panel on the left, and run `from <module_file> import *`.)

### Step 3: Compute the results

```python
process_result(Rvl, Rtl, Rva, k, df, row, x, Rdpd, Cpd, Rak)
```

| Parameter | Meaning | Required |
|---|---|---|
| `Rvl` | validation loss | Yes |
| `Rtl` | training loss | Yes |
| `Rva` | validation accuracy | Yes |
| `k` | number of most recent values(epochs) used in the calculation | Yes |
| `df`, `row`, `x` | DataFrame and current row, if you read your data from a CSV file | Optional |
| `Rdpd` | Vectors of size t | Optional |
| `Cpd` | Vectors of size t | Optional |
| `Rak` | Area Between Loss Curves | Optional |

Read the results of the latest call with:

```python
print(answer[-1][4])   # final value (ansr)
```

> **[answer[-1][0]  Rmp part 1
      answer[-1][1]  Rmp part 2
      answer[-1][2]  Rmp
      answer[-1][3]  Rdsg
      answer[-1][5]  Rak
      answer[-1][6]  Rak/k]**

### Step 4: Label the result

Right after each `process_result(...)` call:

```python
model_type = get_model_type()
shared_results[-1]["ModelType"] = model_type
```

Choose 1 Best Fit, 2 Underfit, 3 Overfit or 4 None, according to how your model behaved.

### Step 5: Share your results

```python
share_results('<repo-name>')
```

`<repo-name>` is the folder created by the clone. The function asks:

```
Do you want to share the generated results with other users? (y/n):
```

- **y** adds your rows to `res.csv` inside your fork and pushes them.
- **n** keeps the results on your machine only. Nothing is pushed.

### Step 6: Open a pull request

Pushing only updates your fork. To send your results to the main user:

1. Open your fork on GitHub.
2. Click **Contribute** → **Open pull request**.
3. Add a short description and click **Create pull request**.

The main user reviews your rows and merges them or closes the request. Nothing enters the shared dataset without that approval.

---

## For the main user (repository owner)

- **Review contributions:** open the **Pull requests** tab, open a request, check the changes to `res.csv`, and click **Merge pull request** or **Close pull request**.
- **Share your own results:** create a token for this repository (Contents: Read and write), clone this repository, and use the same module steps above. You can push directly, so no pull request is needed.
- **Get the latest dataset:** open `res.csv` in the browser, or run `git pull` inside your cloned folder.

---

## Troubleshooting

| Message | Cause and fix |
|---|---|
| `destination path '<repo>' already exists and is not an empty directory` | You already cloned in this session. Skip the clone step. |
| `Could not resolve host` or `ssh: Could not resolve hostname https` | The clone URL is mistyped. Use exactly `https://{token}@github.com/<user>/<repo>.git`. |
| `could not read Password ... No such device or address` | The token is expired, revoked or wrong. Create a new token, update the Colab secret, then run `!git -C <repo-name> remote set-url origin https://{token}@github.com/<your-username>/<repo-name>.git` |
| `Repository not found` | The username or repository name in the URL is wrong, or the token does not include this repository. |
| `Permission to <owner>/<repo>.git denied to <you>` (403) | You are pushing to the main repository. Clone **your fork** instead. |
| `nothing to commit` | Your results are already in the file. This is not an error. |
| Rows from the main user are missing | Your fork was out of date. Click **Sync fork** on GitHub, then clone again. |

---

## Notes

- Everything pushed to a public repository is visible to everyone, including older versions. Share only results and metadata you are comfortable making public.
- Colab sessions are temporary. After a session ends, clone again and reload the module.
