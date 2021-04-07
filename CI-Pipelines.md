## Overview

The woof-CE project on GitHub is configured to run automated Puppy builds, for three purposes:
1. Automated releases of new Puppy versions
2. Easy publishing of alpha releases, to allow quick and frequent testing
3. To continuously run woof-CE with the changes in pull requests, to make sure it still works as expected

The continuous builds use aggressive caching that reduces build times to several minutes:
* Packages downloaded by 1download are cached, and only the delta (updated or newly added packages) is downloaded
* Packages built during 3builddistro are cached, and get rebuilt only if their build script has changed, or the packages selection has changed
* When 3builddistro cross-compiles packages, [busybox](https://busybox.net/) and [bash](https://www.gnu.org/software/bash/) are replaced with native executables that speed up [autoconf](https://www.gnu.org/software/autoconf/)
* 3builddistro uses [ccache](https://ccache.dev/), so slightly changed packages are very fast to build

Therefore, they notify the pull request author that the changes break woof-CE, in a matter of minutes:

![](https://i.imgur.com/EGwEEbk.png)

In contrast, in manually-triggered builds, only downloaded files are cached (for example, cross-compilation output is not cached), to ensure the entire Puppy build flow works end-to-end.

## [kernel-kit](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/kernel-kit.yml)

Every Monday, this pipeline builds following kernels using the testing branch kernel-kit:
- Latest 4.19.x, for x86 and x86_64
- Latest 5.4.x, for x86_64
- Latest 5.10.x, for x86_64

These kernel versions are chosen for their ["longterm" status](https://www.kernel.org/category/releases.html), which means they receive bug fixes and security fixes for years. This stability guarantee allows safe upgrade to a later bugfix release, i.e. from 4.19.185 to 4.19.186.

The output of kernel-kit is available for download, as build artifacts, and other CI pipelines download it. It is accompanied by matching, up-to-date firmware.

To save time and space, forks of woof-CE use the build artifacts from puppylinux-woof-CE/woof-CE.

## [kernel-kit](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/kernel-kit.yml)

Every Monday, this pipeline builds following kernels using the testing branch kernel-kit:
- Latest 4.19.x, for x86 and x86_64
- Latest 5.4.x, for x86_64
- Latest 5.10.x, for x86_64

The output of kernel-kit is available for download, as build artifacts, and other CI pipelines download it. It is accompanied by matching, up-to-date firmware.

To save time and space, forks of woof-CE use the build artifacts from puppylinux-woof-CE/woof-CE.

## [release](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/release.yml)

This builds a Puppy and creates a GitHub draft release with the build output. This draft be published to make it generally available for download, or discarded (for example, if it's found to be broken).

## [slacko-7](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/slacko-7.yml)

This is a 32-bit build of Slacko 7.0 with woof-CE updates, updates from Slackware and the most recent 4.19.x kernel.

It is built for every PR or push that changes files under woof-distro/x86/slackware/14.2, and on every Thursday.

Build output is uploaded as a build artifact, and discarded at some point.

## [slacko64-7](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/slacko64-7.yml)

This is a 64-bit build of Slacko 7.0 with woof-CE updates, updates from Slackware and the most recent 4.19.x kernel.

It is built for every PR or push that changes files under woof-distro/x86_64/slackware64/14.2, and on every Thursday.

Build output is uploaded as a build artifact, and discarded at some point.

## [fossa64](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/fossa64.yml)

This produces a 64-bit Puppy similar to [FossaPup64 9.5](http://blog.puppylinux.com/fossapup64-release) with woof-CE updates, updates from Ubuntu and the most recent 5.4.x kernel.

It is built for every PR or push that changes files under woof-distro/x86_64/ubuntu/focal64, and on every Thursday.

Build output is uploaded as a build artifact, and discarded at some point.

## [bullseye64](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/bullseye64.yml)

This produces a 64-bit, relatively minimalistic Puppy with the most recent 5.10.x kernel. It is built using Debian packages and packages built from source, and zero PET packages. Therefore, some things, like the Puppy installer, are broken due to missing dependencies.

It is built for every PR or push that changes files under woof-distro/x86_64/debian/bullseye64, and on every Thursday.

Build output is uploaded as a build artifact, and discarded at some point.

## [bullseye](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/bullseye.yml)

This produces a 32-bit, relatively minimalistic Puppy with the most recent 4.19.x kernel. It is built using Debian packages and packages built from source, and zero PET packages. Therefore, some things, like the Puppy installer, are broken due to missing dependencies.

It is built for every PR or push that changes files under woof-distro/x86_64/debian/bullseye64, and on every Thursday.

Build output is uploaded as a build artifact, and discarded at some point.