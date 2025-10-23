# Day 1 - Session 1: Creating SSH Key Pairs for GitLab on Windows

This session introduces the process of creating, configuring, and using SSH key pairs for secure authentication with **GitLab** on **Windows**. It provides a step-by-step approach for beginners using **Git Bash**.

---

## Objective

By the end of this session, you will be able to:

1. Generate an SSH key pair on Windows.
2. Add your SSH key to the local SSH agent.
3. Register the SSH key with your GitLab account.
4. Verify and troubleshoot the SSH connection.

---

## Prerequisites

* **Git for Windows** installed (includes Git Bash and SSH tools).
* A valid **GitLab account**.
* Internet access.

Check your Git installation:

```bash
git --version
```

Example output:

```
git version 2.46.0.windows.1
```

If Git is not installed, download it from [https://git-scm.com](https://git-scm.com) and install with default settings.

---

## Step 1: Open Git Bash

1. Click **Start**, type **Git Bash**, and press **Enter**.
2. A terminal window opens in your home directory, for example:

```
C:/Users/<YourUser>
```

You will perform all the following steps inside **Git Bash**.

---

## Step 2: Generate an SSH Key Pair

Run the following command (replace the email address with your GitLab email):

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

This command creates an Ed25519 key pair for secure communication with GitLab.

If your system doesn’t support Ed25519, use RSA instead:

```bash
ssh-keygen -t rsa -b 4096 -C "you@example.com"
```

When prompted:

```
Enter file in which to save the key (/c/Users/<YourUser>/.ssh/id_ed25519):
```

Press **Enter** to accept the default location.

Then you’ll see:

```
Enter passphrase (empty for no passphrase):
```

* Press **Enter** for no passphrase (simpler for learning), or
* Enter a secure passphrase for better protection.

Expected output:

```
Your identification has been saved in /c/Users/alex/.ssh/id_ed25519
Your public key has been saved in /c/Users/alex/.ssh/id_ed25519.pub
```

Now two files exist in your SSH directory:

* `id_ed25519` — your private key (keep this secret)
* `id_ed25519.pub` — your public key (used for authentication)

---

## Step 3: Start the SSH Agent and Add the Key

The SSH agent holds your private key in memory, so you don’t need to re-enter your passphrase.

Start the agent:

```bash
eval $(ssh-agent -s)
```

You should see:

```
Agent pid 595
```

Add your private key:

```bash
ssh-add ~/.ssh/id_ed25519
```

Expected output:

```
Identity added: /c/Users/<YourUser>/.ssh/id_ed25519
```

If you are using PowerShell instead of Git Bash, run:

```powershell
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

---

## Step 4: View and Copy Your Public Key

Display your public key in Git Bash:

```bash
cat ~/.ssh/id_ed25519.pub
```

The output will look similar to this:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIEeXv5fN7Tj3... you@example.com
```

Select and copy the entire line, starting with `ssh-ed25519`.

---

## Step 5: Add the Key to Your GitLab Account

1. Log in to your **GitLab** account at [https://gitlab.com](https://gitlab.com).
2. In the top right corner, click your **avatar → Edit profile**.
3. In the left sidebar, go to **Preferences → SSH Keys**.
4. Click **Add new key**.
5. Paste the copied public key into the **Key** field.
6. Optionally give it a title (e.g., “Windows Laptop”).
7. Click **Add key**.

Your key is now registered with your GitLab account.

---

## Step 6: Verify the SSH Connection

Use the following command to verify that your setup works:

```bash
ssh -T git@gitlab.com
```

If everything is configured correctly, you should see:

```
Welcome to GitLab, @yourusername!
```

If you are prompted with a security message like:

```
The authenticity of host 'gitlab.com (x.x.x.x)' can't be established.
Are you sure you want to continue connecting (yes/no)?
```

Type `yes` and press **Enter**.

---

## Step 7: Troubleshooting Common Issues

| Issue                           | Possible Cause                                     | Solution                                                                                       |
| ------------------------------- | -------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `Permission denied (publickey)` | The SSH key was not added or loaded into the agent | Run `ssh-add ~/.ssh/id_ed25519` and ensure the public key is added to GitLab.                  |
| Key not found                   | Wrong path or filename                             | Verify the key files exist in `C:/Users/<YourUser>/.ssh/`.                                     |
| Connection refused              | SSH agent not running                              | Start the agent with `eval $(ssh-agent -s)`.                                                   |
| Git still asks for password     | Using HTTPS remote instead of SSH                  | Replace the remote URL with SSH: `git remote set-url origin git@gitlab.com:username/repo.git`. |

List your loaded keys to confirm:

```bash
ssh-add -l
```

You should see a fingerprint similar to:

```
256 SHA256:abcd1234... /c/Users/<YourUser>/.ssh/id_ed25519 (ED25519)
```

---

## Step 8: Best Practices

* Keep your private key secure; never upload or email it.
* Use a descriptive title for each SSH key you register in GitLab.
* Regularly remove old or unused SSH keys from your GitLab account.
* Back up your `.ssh` folder securely.

---

## Summary

In this session, you have:

1. Generated a new SSH key pair using Git Bash on Windows.
2. Added your key to the SSH agent for convenient access.
3. Registered your public key with GitLab.
4. Verified that your GitLab SSH connection is working.

You are now ready to securely clone, push, and pull repositories from GitLab using SSH authentication.
