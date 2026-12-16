---
title: Why I Decided to Sync My Obsidian Vault with GitHub
image:
  path: /assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/qdr5qjqdr5qjqdr5.jpg
date: 2026-12-06 06:00:00 -0600
categories: [Work Smarter, Obsidian]
tags: [productivity, obsidian]     # TAG names should always be lowercase
---

I've been an Obsidian user for quite a long time. I use it every day as part of my daily routine, switching between my PC, smartphone, and tablet.

Over the years, I've tried other note-taking apps like _Apple Notes_, _Evernote_, _Bear_, and even _Notion_. Don't get me wrong, they're all fantastic great apps, but when it comes to taking notes, Obsidian is my go-to choice.

I'm not here to talk about all the great features Obsidian has to offer. That would be a whole different article, but if you've never tried it, here's the [link to download Obsidian](https://obsidian.md/). Give it a try. I think you'll fall in love with it!

In this article, I'm going to show you how to sync your Obsidian vault using GitHub. But, why GitHub you might ask?

Well, here's the thing: keeping your notes only on your local machine isn't ideal if you're looking to protect your work while having access to it across multiple devices. Obsidian actually offers you a paid sync service at $4 USD/month for this exact purpose. I haven't tried it my self, and honestly, I probably never will.

Instead, I've experimented a few other alternatives to keep my Obsidian vault in the Cloud. My first try was with _Google Drive_. Things were fine at the beginning, but eventually, I started running into some annoying issues: sometimes, while writing a note, its contents would suddenly disappear from the editor, just like that. I had to restart Obsidian just to make everything show up again 🫠

Around that time, I was using a Mac, an iPhone, and an iPad, so the logical decision for me was to move my entire Obsidian vault to _iCloud_.

For a while, everything worked just fine. I could access my notes from all my devices without any problems. Life was good! 😎

That is, until I decided to switch from Mac to Windows.

One of the first things I noticed was that whenever I typed too quickly in a note, _iCloud_ would sometimes create a duplicate of the same file. Picture this: you're editing `note.md`, and suddenly, out of nowhere, you find another file called `note(2).md` 🫪

My guess is that _iCloud_ detects a conflict between the file being uploaded and the newly modified local version. To prevent potential data loss, it creates a duplicate instead of simply overwriting one of the versions.

Whatever the reason, this was incredibly annoying. I mean, no way I could keep working like that!

Then I came across something interesting in Obsidian's own documentation. They actually warn users about potential [problems when using iCloud Drive on Windows](https://github.com/obsidianmd/obsidian-help/blob/master/en/Getting%20started/Sync%20your%20notes%20across%20devices.md): 

```
iCloud can be used to sync vaults between iOS and macOS. However, iCloud Drive on Windows 
may lead to file duplication or corruption.
```

Well, that explains a lot! What a bummer!

Then, I remembered reading somewhere that you could use GitHub to sync your Obsidian vault. And the more I thought about it, the more sense it made, after all, an Obsidian vault is nothing but a folder containing `.md` files along with other files and folders. So, why not use Git to keep track of everything?

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206194411.png)

Now, there's one thing you should keep in mind: **this approach won't give you real-time synchronization**. Unlike _Obsidian Sync_, _iCloud_, or _Google Drive_, GitHub won't automatically update your notes across all your devices as you type.

However, there is something I really like about this approach: _GitHub_ gives you a history of all your changes. Think of it as a time machine where you can travel back to a specific point in your note's history, see what changed, and even restore an earlier version if needed. 

Another thing I like is that nothing goes unnoticed. With real-time synchronization, an accidental change can be sync across all your devices before you even realize what happened. With Git, you review your changes, decide what you want to keep, and choose what gets uploaded to the Cloud. 

The tradeoff is clear and is one of the main reasons I decided to give it a try. 

So, if you're interested in learning how to set this up, stick around, and let's get started! 🤓

## Installing and Configuring Git

Whether you're using Linux, macOS, or Windows, make sure you have **[Git](https://git-scm.com/install/windows)** installed on your machine. 

If you're more comfortable working with a graphical user interface, I recommend you to install **[Git Desktop](https://github.com/apps/desktop)** as well, it's free and it provides you a visual way to manage your repositores without having to type commands in the terminal.

In my case, I'm on Windows 11, so I'll be using PowerShell. If you're on another operating system, you can use your preferred terminal. The commands I'll be using are pretty much the same.

Alright. Make sure Git is properly installed. Open a terminal and run:

```powershell
> git --version
```

You should see something similar to this: 

```
git version 2.x.x.windows.x
```

The exact version might be different depending on when you install it, but as long as Git returns its version number, you're good to go 👍

Next, you need to tell Git who you are. Run the following commands, replacing the values with your own information:

```powershell
> git config --global user.name = "Your Name"
> git config --global user.email = "you@email.com"
```

Git uses this information to identify who made each commit (we'll get to what commits are later).

Keep in mind though, that these settings are stored _Globally_, meaning they will apply to all the Git repositories on your machine, unless of course, you override for a particular repository.

Awesome! Now let's make sure everything was configured correctly:

```powershell
> git config --list
```

You should see something like this: 

```
user.name=Your Name
user.email=you@email.com
```

Git now knows who you are.

## Creating Your Obsidian Vault

For the sake of this tutorial, I'm going to create a folder called `SecondBrain` with the following structure:

```
SecondBrain/
├── 00 - Inbox/
│   ├── CVE-2026-4102 - Quick Triage.md
│   ├── Blog Idea - Phishing Trends.md
│   └── Unsorted - Nmap Cheat Sheet.md
├── 01 - Projects/
│   └── Home Lab - SIEM Deployment.md
├── 02 - Areas/
│   └── Threat Intelligence & OSINT.md
├── 03 - Resources/
│   ├── MITRE ATT&CK - Lateral Movement.md
│   ├── Playbook - Incident Response.md
│   └── Tool - Wireshark Filters.md
└── 04 - Archive/
    ├── 2025 - Security+ Study Notes.md
    └── Old Audit - Firewall Rules.md
```

Of course, you can name this `SecondBrain` folder whatever you want, organize it however you prefer, or even use an existing folder of your own. Remember, an Obsidian vault is simply a regular folder containing your notes and other files. 

Now, where you should store this `SecondBrain` vault?

My recommendation is to create an `Obsidian` folder inside your home user directory and put it there. For example, in my case: 

```
C:\Users\<user>\Obsidian\SecondBrain\
```

This way, all your Obsidian vaults can live in one place instead of being scattered around your computer. Of course, you can always pick a different location if you prefer.

Now, navigate to your `SecondBrain` folder and initialize a Git repository there as follows: 

```powershell
> git init
```

That's it! Git is now ready to track your file changes.

### The `.gitignore` File

At the root of your vault, create a file named `.gitignore`.

The purpose of this file is simple: it tells Git what files and folders should ignore, you don't want you notes bloated with garbage and undesired folders and files.

In my case, I'm not interested in tracking most of the Obsidian's settings, like workspace layouts, themes, caches, trash, or any plugin configuration. I only want to keep what matters most: **my notes**, and some personal customizations.

There's a reason behind this decision: I use Obsidian across different devices, and each one has its own plugins, settings, and workspace preferences. So, I don't want those configurations from my desktop to overwriting or interfering with the ones on my other devices.

Here's the content of my `.gitignore` file:

```text
# Obsidian cache
.obsidian/cache/

# Obsidian trash
.trash/

# Obsidian plugins
.obsidian/plugins/

# Obsidian themes
.obsidian/themes/

# Obsidian workspace
.obsidian/workspace.json
.obsidian/workspace-mobile.json

# Obsidian settings
.obsidian/app.json
.obsidian/appearance.json
.obsidian/backlink.json
.obsidian/community-plugins.json
.obsidian/core-plugins.json
.obsidian/core-plugins-migration.json
.obsidian/graph.json

# Operating system
.DS_Store
Thumbs.db
desktop.ini
```

As you can see, I'm ignoring most of Obsidian's configuration files, but I'm not excluding the entire `.obsidian/` folder. Things like `.obsidian/snippets/`, `.obsidian/types.json`, `.obsidian/templates.json`, and `.obsidian/hotkeys.json` will still be tracked by Git.

The idea is to keep your repository focused on what really matters: **your knowledge**, not the configuration of the app you're using to manage it.

###  Understanding Line Endings: CRLF vs. LF

Alright, before moving forward, I'd like to take a little detour and explain something that's worth keeping in mind.

If you're using Windows like me, chances are you'll eventually come across a warning similar to this when adding your changes to Git:

```
warning: LF will be replaced by CRLF the next time Git touches it
```

So, what's going on here? Let me break it down for you.

You see, different operating systems use different characters to represent the _end of a line_ in a text file. For example, Windows uses **CRLF (Carriage Return + Line Feed)**, while Linux and macOS typically use **LF (Line Feed)**. 

Let me show you what I mean.

Imagine one of your notes contains the following text: 

```text
# CVE-2026-4102: Quick Triage
- **Severity:** High (CVSS 8.4)
- **Affected Component:** `auth-service` v2.1.0 – v2.4.3
- **Immediate Action:** Apply security patch `v2.4.4`
```

Behind the scenes, on Windows, each line ends with `\r\n` (CRLF): 

```text
# CVE-2026-4102: Quick Triage\r\n
- **Severity:** High (CVSS 8.4)\r\n
- **Affected Component:** `auth-service` v2.1.0 – v2.4.3\r\n
- **Immediate Action:** Apply security patch `v2.4.4`\r\n
```

Meanwhile, on Linux and macOS, the same file would typically use just `\n` (LF): 

```text
# CVE-2026-4102: Quick Triage\n
- **Severity:** High (CVSS 8.4)\n
- **Affected Component:** `auth-service` v2.1.0 – v2.4.3\n
- **Immediate Action:** Apply security patch `v2.4.4`\n
```

Can you see the difference? Windows uses two characters `\r\n`, while Linux and macOS uses just one character `\n` to represent a _line break_.

Of course, you won't normally see these characters while working with your notes. They're hidden from you, but they're still part of the file.

So, what does this have to do with Git?

Well, imagine you're working on your notes using Windows today and then switch to Linux or macOS tomorrow. Since each operating system is using a different line-ending format, Git might detect changes in your files simply because their line endings changed, even when their actual content remains exactly the same 🫠

Git can automatically handle these differences for you.

You see, when you stage changes to Git, it automatically converts Windows _CRLF_ line endings into _LF_ line endings before storing them in the repository. Later, when you check your files out on Windows, those _LF_ endings are converted right back to _CRLF_.

That's why you might see those warnings while staging your changes. Should you worry? not really, it's not an error. Git is simply letting you know that a line-ending conversion is going to happen.

You can actually check how Git is handling line-ending conversions on your device by running:

```powershell
> git config --global core.autocrlf
```

Depending on your configuration, you might get one of these three values:

- `true`: Git converts _CRLF_ to _LF_ when staging your files, and converts them back to _CRLF_ when checking them out.
- `input`: Git converts _CRLF_ to _LF_ when staging your files, but doesn't convert them back when checking them out.
- `false`: No conversion happens. Your files are staged and checked out without automatic conversion.

Keep in mind though that `core.autocrlf` only applies to your current device. Git might handle line endings differently on other devices depending on their own configuration.

So, what if you want Git to handle line endings the same way across all your devices?

To do that, you need to create a `.gitattributes` file.

### The `.gitattributes` File

One of the best ways to keep line endings consistent across all your devices is to create a `.gitattributes` file and include it in your repository. This way, you won't have to rely entirely on each device's local Git configuration.

First, create a `.gitattributes` file at the root of your vault folder and add the following rule:

```text
* text=auto
```

The `* text=auto` rule tells Git to automatically detect text files and normalize their line endings to _LF_ when adding them to the repository, while leaving any binary file like images, pdfs, fonts, etc., left untouched. This is important because you don't want Git corrupting binary files by modifying their line endings.

Another thing to keep in mind though, it's that the line ending conversion still depends on your local Git configuration. For example, if you have `core.autocrlf=true` in your device, then Git will use _CRLF_ when checking out your text files.

In my particular case, this is something I don't want. I prefer to use _LF_ everywhere, at least for my notes. _LF_ is perfectly compatible with Windows, it's not an exclusive format for Linux or macOS.

So I use the following rule instead:

```text
* text=auto eol=lf
```

With this setting I get consistent line ending across devices regardless of the operating system. Git will use _LF_ when staging and checking out my text files.

I know that some Windows applications and tools traditionally will expect _CRLF_, but modern editors, like the ones I use like Obsidian and VS Code support _LF_ without any problems. So, unless you have a particular application that requires _CRLF_, this shouldn't be a practical concern.

Alright. Once that rule has been added, let's check if Git is applying it correctly.

Since your notes aren't tracked by Git yet, use the following command instead: 

```powershell
> git check-attr --all -- .gitignore
```

You should get an output similar to this:

```
.gitignore: text: auto
.gitignore: eol: lf
```

That confirms that Git recognizes the attributes defined in your `.gitattributes` file, and in this case, they're being applied to the `.gitignore` file.

At this point, you can proceed to stage the files in your vault (except those excluded by `.gitignore` of course) and let Git handle the normalization process for you: 

```powershell
> git add .
```

From now on, Git will automatically apply the rules defined in `.gitattributes` whenever you stage or check out files and modifications.

Once your files are being tracked by Git, you can use the following command to check their line endings:

```powershell
> git ls-files --eol
```

Or, if you want to check a particular file:

```powershell
> git ls-files .gitignore --eol
```

Git will give you three pieces of information for each file: 

```
i/lf    w/lf    attr/text=auto eol=lf   .gitignore
```

- `i/`: Line endings stored in Git's index (staging area).
- `w/`: Line endings in your working directory.
- `attr/`: The attributes applied to the file.

In the output above, both `i/lf` and `w/lf` indicate that the `.gitignore` file is using _LF_ line endings in the staging area and working directory, and the `attr/` shows the rules in your `.gitattributes` that are being applied to that same file.

As a side note, if you already have a repository where text files use _CRLF_ and want to convert them to _LF_ like in my case, you can use the following command to reapply the normalization rules defined in your `.gitattributes` files:

```powershell
> git add --renormalize .
```

 You can always check which files were modified: 

```powershell
> git status
```

Of course you don't need to run the renormalization command every time you make changes. Git will automatically apply the normalization rules whenever you stage files as you normally do. That command is only necessary when you want to reapply those rules to files that are already tracked, for example, after changing your `.gitattributes` configuration.

Notice that `git add --renormalize .` doesn't modify your previous commits or rewrite Git history. It basically stages the normalized versions as new changes for your next commit.

### The `.editorconfig` File

From time to time, I also like to work on my notes using _VS Code_ and other editors that support _EditorConfig_.

To keep formatting consistency across different editors, I include an `.editorconfig` file at the root of my vault with the following settings:

```text
# Stops EditorConfig from looking for configuration files in parent directories.
root = true

# All files
[*]
# Use UTF-8 encoding
charset = utf-8
# Use spaces instead of tabs for indentation
indent_style = space
# Use four spaces per indentation level
indent_size = 4
# Remove spaces and tabs at the end of lines
trim_trailing_whitespace = true
# Use Unix-style line endings (LF)
end_of_line = lf
# Ensure files end with a newline character
insert_final_newline = true
  
# Markdown files
[*.md]
# Preserve trailing spaces used for Markdown line breaks
trim_trailing_whitespace = false
```

So, what does this actually do for me?

1. While _editing_ a note or a configuration file, only settings like `charset = utf-8`, `indent_style = space`, and `indent_size = 4` are applied automatically to the file I'm working on.
2. When _saving_ a note or a configuration file, only rules like `end_of_line = lf`, `insert_final_newline = true`, and `trim_trailing_whitespace = false` are applied automatically.

This way, my notes and configuration files follow the same formatting rules, regardless of which supported editor I use at the moment.

One last thing, notice that `.editorconfig` and `.gitattributes` both define _LF_ line endings. That's intentional! They complement each other: `.editorconfig` tells compatible editors how to save files, while `.gitattributes` tells Git how to handle line endings when staging and checking out files and changes.

### The `README.md` File

I also recommend creating a `README.md` file at the root of your vault. Think of it as an introduction to your repository. It explains what it is, how it's organized, and which tools you use to manage it.

```text
# Second Brain

This repository can serve you as your personal **Second Brain**, a centralized
digital system designed to capture, organize, and connect your knowledge,
notes, and ongoing work. Built using the PARA method and powered by Obsidian,
it is version-controlled and backed up via Git and GitHub.

## Structure

- Projects: Active projects with defined outcomes.
- Areas: Ongoing responsibilities and areas of interest.
- Resources: Reference materials and learning resources.
- Archive: Completed or inactive projects, areas, or resources.

## Technology

- Obsidian
- Git
- GitHub
```

You don't need to make it overly complicated. A _brief description_ of your vault, its _folder structure_, and the _tools you use_ is more than enough to get started.

### Making Your First Commit

By now, your Obsidian vault should have an structure similar to this:

```
SecondBrain/
├── 00 - Inbox/
├── 01 - Projects/
├── 02 - Areas/
├── 03 - Resources/
├── 04 - Archive/
├── .gitignore
├── .gitattributes
├── .editorconfig
└── README.md
```

Previously, you've staged some of your file already, but let's make sure any newly created file is included as well.

Run the following command:

```powershell
> git add .
```

Now that everything is staged, you're ready to make your first commit!

In my case, I'll use the following commit message:

```powershell
> git commit -m "vault backup: init"
```

And there you have it! Your Obsidian vault is now version-controlled and ready to go. Now it's time to take it one step further and push it to GitHub!

## Creating Your GitHub Repository

The first step to getting your vault on GitHub is to create a remote repository where you'll store your files. So, head over to [GitHub](https://github.com), sign in using your account or create a new one, and proceed to create a new repository.

When creating your repository, give it the same name as your vault to keep things consistent. In this example, I'll use `SecondBrain`:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261130233322.png)

Since your vault may contain personal notes and other private information, make sure to set the repository visibility to **Private**. This ensures that only you and anyone you explicitly grant access to can view or clone the repository.

You should also leave the other options disabled. Don't add a `README` file or a`.gitignore`. You already created those files as part of your vault setup.

Once your settings match the image above, click the _"Create repository"_ button.

### Creating a Personal Access Token (PAT) for Your Repository

Before you can start pushing files or changes to GitHub, you first need to authenticate your Git client against the GitHub service.

There are several ways to do this, but the authentication method I'll use throughout this guide is GitHub's **Fine-grained Personal Access Tokens (PATs)**.

The reason I prefer this approach is that _fine-grained tokens_ let you control exactly which repositories a token can access and what actions it can perform on it. So, let's create a _PAT_ specifically for your vault. 

In the GitHub site, navigate to your account `Settings`:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261130233653.png)

Then, in the left sidebar, scroll down to `Developer settings` and select it:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261130233744.png)

Next, navigate to `Personal acccess tokens -> Fine-grained tokens`:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261130233851.png)

You'll see the following page. Click _"Generate new token"_ to get started:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261130233925.png)

GitHub may ask you to confirm your identity before allowing you to create a new token. Once you've authenticated, you'll be taken to the token configuration page:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261130234410.png)

Provide a `name` and `description` for your PAT token, as well as an `expiration date`. I recommend setting it to 3 months as a reasonable balance between convenience and security, but feel free to choose whatever expiration date you prefer.

Scroll down and under `Repository access`, select `Only select repositories`. Then, use the dropdown menu to choose your private repository:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261130234451.png)

That ensures that the token can only access the repository you selected.

Next, scroll down to `Permissions` and click `Add permissions`

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261201000116.png)

A dropdown menu will appear with several permission options. Find and select the `Contents` permission option:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261201000152.png)

Next, in the Contents dropdown menu, select `Read and write`:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261201000237.png)

This permission is necessary because you'll need to perform several Git operations like `clone`, `pull`, and `push`. 

Your token configuration should now look similar to the following:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261201000309.png)

Once everything looks correct, click the _"Generate token"_ button to create it.

GitHub will display your newly generated token. Copy it and save it somewhere secure temporarily, because **this is the only time GitHub will show you the complete token in plain text**.

Treat this token like a password: never share it, publish it, or include it in your notes or repository. Anyone obtaining it could access your private repository with the permissions you granted.

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261201000600.png)

One last thing: if you token expires or you suspect it has been compromised, you can simply revoke it from the Fine-grained tokens page and generate a new replacement.

### Letting Git Remember Your Credentials

On Windows, modern versions of Git include _Git Credential Manager (GCM)_, a tool that will help you handle your _Personal Access Token (PAT)_ securely, so you don't have to paste the token every time you interact with your remote repository.

First, make sure you have _GCM_ installed on your machine:

```powershell
> git credential-manager --version
```

If _GCM_ is installed, you should see its version number. In my case I get the following: 

```
2.7.3+1p27411856c13161996a609dawc1c5ad90fe730c
```

Next, check whether Git is configured to use _GCM_ as its credential helper:

```powershell
> git config --show-origin --get credential.helper
```

My output looks like this:

```
file:C:/Program Files/Git/etc/gitconfig manager
```

Meaning that Git is configured to use _GCM_.

Now, let's check which GitHub authentication modes are configured for your repository:

```powershell
> git config --get-all credential.gitHubAuthModes
```

Depending on your configuration, it may return one or more values, such as `browser`, `device`, or `pat`. They're all authentication methods _GCM_ can use when connecting to GitHub.

Since you're using _PAT_, the authentication method you should be interested in is `pat`. 

If `pat` isn't configured, simply add it like so: 

```powershell
> git config --local credential.gitHubAuthModes pat
```

The `--local` option is important because it limits this setting to your current repository instead of applying it globally to every Git repository on your machine.

With this configuration in place, _GCM_ will authenticate with GitHub using a _PAT_. The first time you push your repository, _GCM_ will display an authentication window prompting you to enter your _Personal Access Token (PAT)_. Make sure to have it ready when that happens. 

One last note, if _GCM_ isn't installed, or Git isn't configured to use it, you can download and install it from its official repository: [Git Credential Manager (GitHub)](https://github.com/git-ecosystem/git-credential-manager).

That's it! _GCM_ is now ready to handle your GitHub authentication using a _PAT_.

### Connecting Your Local Repository to GitHub

With your local repository ready, your _PAT_ at hand, your GitHub repository created, and _GCM_ properly configured in your machine. It's time to finally get your vault to GitHub. 

First, make sure you're inside your local vault directory. Then, rename your current branch to `main`: 

```powershell
> git branch -M main
```

Confirm the change was made: 

```powershell
> git branch
```

You should get something like this: 

```
* main
```

Next, you're going to tell Git where your remote repository lives by adding a _remote_.  Call this _remote_ `origin`, which is Git’s standard convention for your primary remote repository: 

```powershell
> git remote add origin https://github.com/jjeuribe/SecondBrain.git
```

Since PATs only work over HTTPS, be sure to use the repository's HTTPS URL.

Verify that the _remote_ was successfully added:

```powershell
> git remote -v
```

You should get an output similar to this:

```
origin  https://github.com/jjeuribe/SecondBrain.git (fetch)
origin  https://github.com/jjeuribe/SecondBrain.git (push)
```

Now comes the part you've been preparing for: pushing your local repository to GitHub! Run the following:

```powershell
> git push -u origin main
```

_GCM_ will pop up an authentication window asking for your _Personal Access Token (PAT)_. Paste your token into the field and submit it:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261205212613.png)

Once authenticated, _GCM_ will securely store your credentials, and you won't have to enter your token again for subsequent operations.

Wait for Git to finish uploading your local repository files to GitHub:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261205212716.png)

Once finished, head over to your GitHub repository and check that  all your files are there:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261205212856.png)

Congrats! Your Obsidian vault is now backed up on  GitHub and fully version-controlled.

Feel free to explore [the finished repository on GitHub](https://github.com/jjeuribe/SecondBrain) to review everything you've built throughout this guide.

## The Obsidian Git Plugin

If you're using Obsidian in your desktop or laptop, I recommend installing the [Obsidian Git plugin](https://community.obsidian.md/plugins/obsidian-git). 

I find this plugin particularly useful to create commits, push and pull changes, and track modifications to your notes without leaving the app. 

To install it, simply open Obsidian's settings, navigate to `Community Plugins`, and click the `Browse` button:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206143834.png)

Search for _Git_, and select _Git By Vinzent_: 

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206143927.png)

Click `Install` and then `Enable`. In my case, the plugin is already installed and enabled:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206144033.png)

You can always customize the plugin's behavior by opening your Obsidian's settings and going to `Community Plugins -> Git` to access its configuration options:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206144411.png)

But, what does the _Obsidian Git plugin_ look like in practice?

Here you can see the plugin's main features, along with a dedicated Git section in the side bar:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206145413.png)

As you start working on your notes, the plugin will keep track of any changes you make and display the modified files in that section. For example, I've modified the contents of these three files:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206150208.png)

You can inspect exactly what changed by simply clicking on each file to view a _diff_:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206150427.png)

Once your edits look good, you can stage the files you want to include in your next commit:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206150821.png)

Next, proceed to commit your staged changes:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206151151.png)

 Notice that the plugin already provides a default commit message {% raw %}`vault backup: {{date}}`{% endraw %}. I recommend keep it for now. As you become more familiar with Git, you can start customizing your commit messages to better describe the changes you make.

Finally, push your commit to GitHub to update your remote repository:

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206151232.png)

The _Obsidian Git plugin_ offers other useful features, such as syncing your changes in one go or automatically syncing at regular intervals. However, I recommend start staging, committing, and pushing manually, once you feel comfortable with the process, you can explore the plugin's automation options and customize your workflow.

## Your New Workflow - From Notes to GitHub

Here's the step-by-step routine you'll use when working with your notes in your version-controlled Obsidian vault: 

![Desktop View](/assets/2026-12-06-why-i-decided-to-sync-my-obsidian-vault-with-github/20261206161904.png)

The `git pull` step is particularly important when you make changes from multiple devices. It ensures you start with the latest version of your repo before start editing. If you're the only one making changes and working from a single device, you might not always have new changes to pull, but keeping this step in your routine is a good habit.

And that's all there is to keeping your Obsidian vault tracked locally and backed up to GitHub. No more worrying about losing your notes, everything is safely stored in your private repository. 

Now, you might be wondering what about _mobile devices_?. I decided to leave that out of this article to keep things focused and avoid making it unnecessarily long. I'll cover that in a separate post, where we'll explore how to access and sync your GitHub-backed notes on your mobile devices.

Hopefully, this makes using GitHub with Obsidian feel a lot less intimidating. Thanks for reading, and happy note-taking! 📝

See you in the next one! 👋
