1. Go to the Actions tab of https://github.com/puppylinux-woof-CE/woof-CE (or a fork):

![](https://i.imgur.com/kVWWdlQ.png)

2. Select the "release" workflow:

![](https://i.imgur.com/GeUR3cY.png)

Then, specify a version number, specify a release name suffix, etc' and click "Run workflow":

![](https://i.imgur.com/2lmsurq.png)

**Not all combinations will work**. Make sure you select a combination implemented in woof-CE, otherwise it won't work. Make sure the [architecture](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing/woof-distro), [distro](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing/woof-distro/x86_64) and [distro version](https://github.com/puppylinux-woof-CE/woof-CE/tree/testing/woof-distro/x86_64/ubuntu) are exactly how woof-CE calls them (for example, specify `x86_64`, `ubuntu` and `focal64` for a x86_64 build that uses Ubuntu 20.04 packages). If you want an Ubuntu 20.04 based build for ARM and there's no `ubuntu/focal` directory under `arm/`, this means this combination is not implemented.

Also, make sure the kernel you chose is available for the chosen architecture. For example, [4.19.x is available for both x86 and x86_64, but 5.10.x is available only for x86_64](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/kernel-kit.yml).

If you wish to build an updated version of a previous Puppy release using the latest woof-CE, without guarantee of 100% faithful reproduction, use these configurations:
* `x86_64`, `slackware64`, `14.2`, `4.19` (similar to [Slacko64 7.0](http://slacko7.eezy.xyz/download.php))
* `x86_64`, `ubuntu`, `focal64`, `5.4` (similar to [Fossapup64](http://distro.ibiblio.org/puppylinux/puppy-fossa))
* `x86`, `slackware`, `14.2`, `4.19` (similar to [Slacko 7.0](http://slacko7.eezy.xyz/download.php))
* `x86_64`, `ubuntu`, `bionic64`, `4.19` (similar to [BionicPup64 8.0](https://blog.puppylinux.com/bionicpup-32-bit-and-64-bit-released))

Generally, the combinations built by [scheduled runs of woof-CE](https://github.com/puppylinux-woof-CE/woof-CE/actions/workflows/build.yml) are the ones most likely to work.
 
The release name suffix can be empty, but otherwise must start with "-" (i.e. -alpha, -alpha1, -beta2, -rc1). 

3. Wait for the build to start (refresh the page if needed), then click it:

![](https://i.imgur.com/RNUUALr.png)

4. Select a job (there may be only one option):

![](https://i.imgur.com/jXoDpq6.png)

5. Get a healthy snack and monitor the logs:

![](https://i.imgur.com/4VxZ09s.png)

6. If the build has passed, go back to https://github.com/puppylinux-woof-CE/woof-CE (or your fork) and your shiny new Puppy should be available under Releases:

![](https://i.imgur.com/NWcZ95x.png)

This new release is release draft: it's visible only to woof-CE members (or you, if it's a fork of woof-CE). You can either discard it (for example, if you tested it and found it to be buggy), or publish it so users can see and download it.

7. Get more healthy snacks, call your friends and throw a Puppy testing party.