1. Go to the Actions tab of https://github.com/puppylinux-woof-CE/woof-CE (or a fork):

![](https://i.imgur.com/kVWWdlQ.png)

2. If you need a quick test build, choose the Puppy to build and click "Run workflow":

![](https://i.imgur.com/iCkeN1l.png)

Test builds like this run all the time, so if all you want is a Puppy built from the testing branch, you can grab the build artifacts from a recently completed build (see step 6) and don't have to trigger a build.

Otherwise, if you want a full release, which is slower to build, select the "release" workflow:

![](https://i.imgur.com/GeUR3cY.png)

Then, specify a version number, specify a release name suffix, etc' and click "Run workflow":

![](https://i.imgur.com/2lmsurq.png)

The release name suffix can be empty, but otherwise must start with "-" (i.e. -alpha, -alpha1, -beta2, -rc1). 

3. Wait for the build to start (refresh the page if needed), then click it:

![](https://i.imgur.com/RNUUALr.png)

4. Select a job (there may be only one option):

![](https://i.imgur.com/jXoDpq6.png)

5. Get a healthy snack and monitor the logs:

![](https://i.imgur.com/4VxZ09s.png)

Bear in mind that unlike the continuous builds on every push or pull request to the testing branch, which use aggressive caching that reduces build times to several minutes, release builds like yours are slow. They download and build many things from scratch with an up-to-date kernel, to ensure the entire build flow works end-to-end.

6. If the build has passed and it's a release build go back to https://github.com/puppylinux-woof-CE/woof-CE (or your fork) and your shiny new Puppy should be available under Releases:

![](https://i.imgur.com/NWcZ95x.png)

Otherwise, the build output will be available as a build artifact (a .zip archive) for a couple of days:

![](https://i.imgur.com/5c5Zq0N.png)

7. Get more healthy snacks, call your friends and throw a Puppy testing party.