# ayg-install

Installs `ayg`, the command an operator's laptop runs for an Ayg robot:

    curl -fsSL https://raw.githubusercontent.com/Cyber-Fusion/ayg-install/main/install.sh | sh

It needs [GitHub's CLI](https://cli.github.com), logged in (`gh auth login`) with an account
that was given access to the releases: the script downloads nothing for anybody else.

Linux on x86_64 or arm64 (Ubuntu 22.04 or newer), macOS on Apple Silicon.

## After the install

The guide is inside `ayg`. Start with its first page; everything else is found from there:

    ayg docs overview

An AI agent that was given this repository to set up an Ayg for someone does the same: run
the install line, then read that page and follow it. If the installer says GitHub's CLI is
not logged in, that login is your user's step.

This repository is the script's temporary home.
