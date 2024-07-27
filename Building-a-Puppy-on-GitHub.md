(It's recommend to have some basic understanding of woof-CE before you attempt this: see [README.md](https://github.com/puppylinux-woof-CE/woof-CE/blob/testing/README.md).)

1. Go to the Actions tab of your fork of https://github.com/puppylinux-woof-CE/woof-CE:

![](https://i.imgur.com/kVWWdlQ.png)

2. Select the "release" workflow:

![](https://i.ibb.co/wsnsfR1/screenshot-2022-11-20-1366x768-001.png)

Then, specify a version number, specify a release name suffix, etc' and click "Run workflow":

![](https://i.ibb.co/h1ckKrn/screenshot-2022-11-20-1366x768-002.png)

**Not all parameter combinations will work**:
* Make sure the [architecture](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing/woof-distro) is supported
* Make sure the [distro](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing/woof-distro/x86_64) is supported
* Make sure [distro version](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing/woof-distro/x86_64/ubuntu) is supported and exactly how woof-CE calls it.

To check if the **architecture**, **distro** and **distro version** is supported, follow these steps-
* Go to [this](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing/woof-distro) webpage (The link takes you to `woof-distro` directory of **woof-CE**. Please check [README.md](https://github.com/puppylinux-woof-CE/woof-CE#directory-structure) to understand what `woof-distro` does).
* The webpage opened will contain all **architectures** supported. You can fill either of these in `Architecture` parameter while running the github action.
* Click the desired architecture in the webpage. This will open up another webpage, which contains all the supported **distros** for that specific architecture. You can fill either of these in `Compatible distro` parameter while running the github action.
* Click the desired distro in the webpage. This will open up another webpage, which contains all the supported **distro versions** for that specific distro for that specific architecture. You can fill either of these in `Compatible distro version` parameter while running the github action.

For example, specify `focal64` **and not `20.04`** in an x86_64 build, to use build puppy based on Ubuntu 20.04 packages.

* Make sure the kernel you selected is [available for the chosen architecture](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/kernel-kit.yml).

For example, if you want an Ubuntu 20.04 based build for ARM and there's no `ubuntu` directory under `arm/`, or no `focal` subdirectory under `arm/ubuntu`, this means this combination is not implemented and won't work (the configuration files are missing).

If you wish to build an updated version of a previous Puppy release using the latest woof-CE, without guarantee of 100% faithful reproduction, use these configurations:
* `x86_64`, `void`, `voidpup64`, `6.6.x` (similar to [VoidPup64 22.02](https://forum.puppylinux.com/viewtopic.php?t=5270))
* `x86`, `void`, `voidpup32`, `6.1.x` (similar to [VoidPup32 22.02](https://forum.puppylinux.com/viewtopic.php?t=5270))
* `x86_64`, `slackware64`, `s15pup64`, `5.15.x` (similar to [S15Pup64 22.12](https://forum.puppylinux.com/viewtopic.php?t=7464))
* `x86`, `slackware`, `s15pup32`, `5.10.x` (similar to [S15Pup32 22.12](https://forum.puppylinux.com/viewtopic.php?t=7464))
* `x86_64`, `debian`, `bullseye64`, `debian-bullseye` (similar to [Vanilla Dpup 9.3.x](https://forum.puppylinux.com/viewtopic.php?t=7656))
* `x86`, `debian`, `bullseye`, `debian-bullseye` (similar to [Vanilla Dpup 9.3.x](https://forum.puppylinux.com/viewtopic.php?t=7656))
* `x86_64`, `debian`, `bookworm64`, `debian-bookworm` (similar to [Vanilla Dpup 10.0.x development builds](https://forum.puppylinux.com/viewtopic.php?t=7502))
* `x86`, `debian`, `bookworm`, `debian-bookworm` (similar to [Vanilla Dpup 10.0.x development builds](https://forum.puppylinux.com/viewtopic.php?t=7502))
* `x86_64`, `ubuntu`, `focal64`, `5.4.x` (similar to [Fossapup64 9.5](http://distro.ibiblio.org/puppylinux/puppy-fossa))
* `x86_64`, `ubuntu`, `bionic64`, `4.19.x` (similar to [BionicPup64 8.0](https://blog.puppylinux.com/bionicpup-32-bit-and-64-bit-released))
* `x86_64`, `slackware64`, `14.2`, `4.19.x` (similar to [Slacko64 7.0](http://slacko7.eezy.xyz/download.php))
* `x86`, `slackware`, `14.2`, `4.19.x` (similar to [Slacko 7.0](http://slacko7.eezy.xyz/download.php))

Generally, the combinations built by [scheduled runs of woof-CE](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/build.yml) are the ones most likely to work.
 
The release name suffix can be empty, but otherwise must start with "-" (i.e. -alpha, -alpha1, -beta2, -rc1). 

**If you don't intend to publish a publicly-available release that can be later downloaded by others including people without a GitHub account, leave "Upload release draft" unchecked. But in case you're planning to publish the build output in a release, select "Upload Release draft" option** (read [#3760](https://github.com/puppylinux-woof-CE/woof-CE/issues/3760) for reason). If you don't want to keep the build and still select "Upload Release draft" option, you are wasting storage space: if you abuse [GitHub Actions resource limits](https://docs.github.com/en/actions/learn-github-actions/usage-limits-billing-and-administration), build will start to fail and can cost you money. In case your builds start to fail for such a reason, you can try deleting a few of your draft releases. Release draft upload is disabled for puppylinux-woof-CE/woof-CE, so available storage space can be used for shared resources like kernels: publish releases only in forks of woof-CE, under your personal account.

3. Wait for the build to start (refresh the page if needed), then click it:

![](https://i.imgur.com/RNUUALr.png)

4. Select the build job (only needed if you want to monitor the build logs - logs can be downloaded after the job has completed):

![](https://i.imgur.com/jXoDpq6.png)

5. Get a healthy snack and monitor the logs (can take some time before the logs appear):

![](https://i.imgur.com/4VxZ09s.png)

6. If the build has passed, your shiny new Puppy should be available under Artifacts **for one day**:

![artifacts](https://user-images.githubusercontent.com/1471149/198894671-2fe590c1-b333-4908-9378-18058ec4983f.png)
![artifacts2](https://user-images.githubusercontent.com/1471149/198894673-f82f017b-470d-467e-ac04-e076ddb9e9c5.png)

In addition, if you checked the "Upload release draft" checkbox, it should be available under the Releases page.

![](https://i.ibb.co/hYVFMpx/screenshot-2.png)

Click **Releases** as shown here to visit your woof-CE fork's Release page, or directly visit `https://github.com/your-github-username/woof-CE/releases`.

![](https://i.ibb.co/hyQyphr/screenshot-1.png)

This new release is release draft: it's visible only to woof-CE members (or you, if it's a fork of woof-CE):

![](https://i.imgur.com/1djajsl.png)

You can discard it (for example, if you tested it and found it to be buggy):

![](https://i.imgur.com/dD26P3Z.png)

**Make sure you delete all unwanted draft releases, to free storage space for other builds.**

Or, you can publish it so users can see and download it:

![](https://i.imgur.com/B6VjIcj.png)

8. Get more healthy snacks, call your friends and throw a Puppy testing party.