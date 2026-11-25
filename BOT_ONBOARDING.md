# Hermes GitHub Bot Onboarding Guide (`SpIvanM/aa-diagram`)

This guide configures a dedicated, least-privilege GitHub bot account (e.g., `hermes-aa-bot`) so Hermes `aa-monitor` can push daily `aa-diagram` updates to `SpIvanM/aa-diagram` without using the owner's personal credentials.

---

## 1. Create the Bot Account & Grant Repo-Scoped Write Access

1. Create a dedicated GitHub account (e.g., `hermes-aa-bot`) using a separate email or alias, and enable 2FA.
2. From the owner's Windows workstation (authenticated as `SpIvanM` in `gh`), invite the bot account as a **Write** (`push`) collaborator **strictly on `SpIvanM/aa-diagram`**:

   ```powershell
   gh api -X PUT repos/SpIvanM/aa-diagram/collaborators/hermes-aa-bot -f permission=push
   ```

3. Log in as `hermes-aa-bot` (in an incognito browser session) and accept the repository invitation.

---

## 2. Generate Repo-Scoped SSH Key in WSL (Outside Repositories)

Run inside WSL as user `h`:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -C "hermes-aa-bot@aa-diagram" -f ~/.ssh/id_ed25519_hermes_aa_bot -N ""
chmod 600 ~/.ssh/id_ed25519_hermes_aa_bot
chmod 644 ~/.ssh/id_ed25519_hermes_aa_bot.pub
cat ~/.ssh/id_ed25519_hermes_aa_bot.pub
```

Add the printed public key to `hermes-aa-bot` -> **Settings -> SSH and GPG keys -> New SSH key**.

Configure `~/.ssh/config` in WSL (`chmod 600 ~/.ssh/config`):

```sshconfig
Host github-aa-bot
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_hermes_aa_bot
  IdentitiesOnly yes
```

Verify SSH authentication:

```bash
ssh -T git@github-aa-bot
# Expected: Hi hermes-aa-bot! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## 3. Optional: Store Artificial Analysis API Key (Outside Repos)

If using the official Artificial Analysis API provider, store the key in an untracked `0600` env file:

```bash
mkdir -p ~/.config/hermes-secrets && chmod 700 ~/.config/hermes-secrets
cat <<'EOF' > ~/.config/hermes-secrets/aa-monitor.env
AA_API_KEY=your_api_key_here
EOF
chmod 600 ~/.config/hermes-secrets/aa-monitor.env
```

---

## 4. Clone & Configure Bot Workspace in WSL

Use a native Linux path (`/home/h/workspaces/aa-diagram`) to avoid DrvFs filemode/CRLF drift:

```bash
mkdir -p /home/h/workspaces
git clone git@github-aa-bot:SpIvanM/aa-diagram.git /home/h/workspaces/aa-diagram
cd /home/h/workspaces/aa-diagram

git config user.name "hermes-aa-bot"
git config user.email "<BOT_USER_ID>+hermes-aa-bot@users.noreply.github.com"
git config core.autocrlf input
```

Test push access without modifying `main`:

```bash
git push --dry-run origin main
```

---

## 5. Automated 1-Command Onboarding & Live Schedule Activation

Once the bot SSH key and collaborator invite are active, run the Hermes onboarding helper and switch the daily `aa-monitor` schedule from `--dry-run` to `--live`:

```bash
# Example invocation from Hermes web-intel/aa-monitor skill:
scripts/onboard-bot --bot-user hermes-aa-bot --bot-email "<BOT_USER_ID>+hermes-aa-bot@users.noreply.github.com" --enable-live
```

### Security Invariants
- Never store SSH private keys, `.env` files, or API tokens inside `aa-diagram` or any git-tracked directory.
- Never use personal/corporate emails in `git config user.email`; always use GitHub's `users.noreply.github.com` address.
- Never grant the bot account access to any repository other than `SpIvanM/aa-diagram`.
