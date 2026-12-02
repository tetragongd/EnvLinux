Hey everyone,

Another urgent security heads-up regarding fake repositories impersonating the project on GitHub.

> **!! DO NOT CLONE OR DOWNLOAD FROM `tetragongmd/envlinux` !!**

It has come to our attention that a lookalike repository under the username `tetragongmd` is circulating. To be completely clear: **The only official EnvLinux repository is `tetragongd/envlinux`.**

## The Facts
* **Official Repository Only:** Every legitimate ISO, build script, and release note lives exclusively under `://github.com/tetragon**gd**/envlinux`.
* **No Package Repositories or Source Tarballs:** We do not have an official repository to install packages from, and we do not host source tarballs or recipes. **If you see source tarballs like Gentoo Linux, GET OUT OF THE REPOSITORY IMMEDIATELY.**
* **Unknown Impersonators:** We do not know who created or controls the `tetragongmd` account, and we have no affiliation with it.
* **Zero Investigation Policy:** Just like with `envlinux.org`, we will not be engaging with, probing, or investigating the operators behind `tetragongmd/envlinux` to avoid unnecessary risks, malware traps, or unwanted exposure.

## What You Need to Do
1. **Check your Git remotes** (`git remote -v`) and ensure you are only pulling from `tetragongd/envlinux`.
2. **Do not clone, fork, or run scripts** from `tetragongmd/envlinux` or any other typosquatted accounts.
3. **Leave immediately** if you see a repository offering package installs, recipes, or Gentoo-style source tarballs.
4. **Verify the exact URL** before downloading releases or adding any repository mirrors.

Double-check your URLs, keep your systems clean, and stick to the official repo.

— **The EnvLinux Team**
