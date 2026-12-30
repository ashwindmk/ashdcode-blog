---
title: "Git Setup on Mac"
date: 2021-02-14T20:44:55+05:30
lastmod: 2026-12-29T22:00:00+05:30
summary: "Git is the fundamental necessity of a software project, and hence it is essential to set it up correctly."
draft: false
author: "Ashwin Dinesh"
tags: ["software", "project"]
categories:
    - ["software"]
---

Git is the fundamental necessity of a software project, and hence it is essential to set it up correctly.

---

## 1. Install Git
 
If you've installed Xcode (or its Command Line Tools), Git may already be installed. To find out, open a terminal and enter the following command.

```bash
git version
```

Apple maintains and ships their own fork of Git, but it tends to lag behind mainstream Git by several major versions. You may want to install a newer version of Git.

There are several ways to install Git on a Mac but the easiest way is to install it using Homebrew.

```bash
brew install git
```

## 2. Setup SSH

Using SSH is the recommended way to use remote git repositories.

### 2.1. Generate SSH Keys

Create a `.ssh` directory in your home if it does not exist.

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

```bash
ssh-keygen -t ed25519 -C "<your@email.com>"
```

When prompted, give the filename to save the key in the following format: `/Users/<user>/.ssh/github-user-1`.

Remember the passphrase used, it will be asked for establishing connection every time.

### 2.2. Upload the SSH Public Key to the Remote Git Repository Account

Follow the instructions for your corresponding remote repository host accounts:

- [GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
- [Gitlab](https://docs.gitlab.com/user/ssh/)
- [Bitbucket](https://support.atlassian.com/bitbucket-cloud/docs/set-up-an-ssh-key/)

## 3. Create SSH Config

The SSH config file will help Git use the correct user, host, and SSH key to establish the connection via git commands.

Create a config file at `~/.ssh/config` and add the configuration entries in the following format.

```config
# user-1 github personal account
Host github-user-1
    HostName github.com
    User git
    IdentityFile ~/.ssh/github-user-1
    IdentitiesOnly yes

# user-2 github work account
Host github-user-2
    HostName github.com
    User git
    IdentityFile ~/.ssh/github-user-2
    IdentitiesOnly yes

# user-1 gitlab personal account
Host gitlab-user-1
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/gitlab-user-1
    IdentitiesOnly yes
```

**Note**: Replace `github-user-1`, `github-user-2`, and `gitlab-user-1` with your usernames/filenames.

## 4. Set Git User Name and Email

You can set a git user name and email globally using the following command.

```bash
git config --global user.email "<your@email.com>"
git config --global user.name "<name>"
```

You can override the global git user name and email for specific repositories by setting the local user name and email.

```bash
cd <your-git-repository>
git config --local user.email "<your@email.com>"
git config --local user.name "<name>"
```

## 5. Setup Repository

### Clone a Repository

After the setup, you must clone a new remote git repository using the following command format.

```bash
git clone git@github-user-1:user-name/my-repository.git
```

Enter your passphrase when prompted and you are ready to work with the remote repository.

### Set Remote URL of a Repository

After the setup, you must set or change the remote URLs of your repositories as per the following command format.

```bash
git remote add origin git@github-user-1:user-name/my-repository.git
```

```bash
git remote set-url origin git@github-user-1:user-name/my-repository.git
```

Enter your passphrase when prompted and you are ready to work with the remote repository.

## Conclusion

1. This setup allows you to use multiple remote git hosts on the same computer.
2. It is more secure as it prompts you for a passphrase every time you try to connect (push, pull, fetch, etc.) with your remote repositories.
3. You do not have to save your remote git account passwords locally.
4. You can easily disable connections with any of your computers by deleting the SSH public key from your remote git account.
