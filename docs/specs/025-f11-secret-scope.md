# Spec #25 — F11: Store and Read the Intervals.icu API Key from a Secret Scope

- **Issue:** [#25](https://github.com/samuelferoli/pacelake/issues/25)
- **Stage:** Stage 1 — Verify the Free Edition path
- **Related decisions:** D25 (proposed secret storage), D28 (portable configuration)
- **Evidence target:** [`docs/feasibility.md`](../feasibility.md)

---

## 1. Concepts Behind This Issue

The goal of **F11** is to prove that the Intervals.icu API key can be stored securely in Databricks Free Edition and read from both an interactive notebook and a scheduled/serverless job — without ever exposing the secret in Git, shell history, or logs.

### Configuration vs. Secrets
- **Configuration (D28):** non-sensitive values such as catalog name, schema names, volume paths, and lookback windows. These belong in versioned config files in Git.
- **Secrets (D25):** sensitive credentials such as API keys, passwords, and tokens. These must **never** be committed to Git, hardcoded in notebooks, passed as plain-text job parameters, or printed in logs.

### What Is a Databricks Secret Scope?
A **secret scope** is a logical namespace (a vault) that holds `key -> value` secret pairs. Databricks supports two backends:
- **Azure Key Vault-backed:** Databricks delegates storage to an Azure Key Vault (standard in enterprise Azure setups).
- **Databricks-backed (Workspace Secret Scope):** secrets are stored encrypted inside Databricks' own control plane. **This is what Free Edition uses.**

Because application code reads secrets through the same `dbutils.secrets` interface regardless of backend, migrating later to Azure Databricks + Azure Key Vault only changes the scope backend — not your code.

### Why Databricks CLI Instead of the Web UI?
Workspace secret scopes are managed through the **Databricks CLI** (or Secrets REST API) rather than a graphical UI screen.
- **CLI generation matters:** avoid the legacy Python `databricks-cli` (v0.18). Use the modern **Databricks CLI** (Go binary, v0.200+), which you will also reuse in `F15` for Databricks Asset Bundles.
- **Authentication:** the CLI stores workspace connection profiles locally (workspace URL + auth method such as OAuth or PAT).

### Avoiding Leaks in Shell History and Process Lists
Passing a secret value directly as a command-line argument is a classic security mistake: terminals persist command arguments in plain-text history files (e.g., PowerShell `ConsoleHost_history.txt`) and OS process lists can expose them.
- **What to study:** how the Databricks CLI `secrets` subcommand accepts secret values safely (via interactive prompt, temporary editor, or standard input) without putting the raw value into the command string.

### How `dbutils.secrets` and `[REDACTED]` Work
- Inside Databricks, `dbutils.secrets` lets you list scopes, list keys, and retrieve secret values at runtime.
- **Automatic redaction:** whenever the exact string value of a secret read through `dbutils.secrets` is printed or displayed in notebook output or job logs, Databricks replaces it with `[REDACTED]`.
- **Important security caveat:** redaction relies on exact string matching. If code transforms the secret (e.g., Base64 encoding, reversing, or spacing out characters), Databricks cannot redact it and the secret leaks into logs. Always pass secrets straight into the HTTP client and never log or manipulate them for debugging.

### Why Test Both a Notebook and a Job Task?
- An interactive notebook runs under your interactive user session.
- A **Databricks Job** runs in an automated serverless execution context, where scope ACLs and runtime behavior can differ.
- Proving both now ensures Stage 3 ingestion will not fail unexpectedly when automated in Stage 6.

---

## 2. Study & Execution Roadmap

Use the official [Workspace secret scopes](https://docs.databricks.com/aws/en/security/secrets/workspace-secret-scopes) and Databricks CLI documentation as your reference, and work through these steps yourself:

1. **Install and authenticate the Databricks CLI**
   - Confirm you are running the modern Databricks CLI (v0.200+) on Windows.
   - Configure authentication against your Databricks Free Edition workspace and verify connectivity.

2. **Create the secret scope and store the API key safely**
   - Inspect the CLI `--help` for the `secrets` command group.
   - Create a workspace secret scope with a clear, descriptive name.
   - Store the Intervals.icu API key inside that scope using a method that keeps the secret out of shell history and Git.
   - List scopes and secret keys (metadata only) to confirm it was created.

3. **Verify reading and redaction in a disposable serverless notebook**
   - Explore `dbutils.secrets` built-in help inside a serverless notebook.
   - Retrieve the secret and print it to confirm Databricks outputs `[REDACTED]`.
   - Validate that the retrieved value actually works (for example, checking it is non-empty and/or repeating the `F10` API call using the secret from the scope instead of a pasted key).

4. **Verify reading and redaction in a serverless Job**
   - Create a minimal Databricks Job with a single serverless task pointing to your test notebook.
   - Run the job and inspect the run output/logs to confirm the secret was read successfully and remained `[REDACTED]`.

5. **Record sanitized evidence**
   - Update [`docs/feasibility.md`](../feasibility.md) with the `F11` result (date, environment, method, expected vs. observed behavior, status, limitations — zero secret values).
   - Confirm whether `D25` in [`docs/decisions.md`](../decisions.md) is ready to move from *Proposed* to *Accepted*.

---

## 3. Done Criteria (from Issue #25)

- [ ] Scope and secret created without the value entering shell history or Git
- [ ] `dbutils.secrets.get` works in a notebook and in a job
- [ ] Printing the value shows `[REDACTED]`
- [ ] Evidence recorded in `docs/feasibility.md`
