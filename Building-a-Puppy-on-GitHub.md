1. Go to the Actions tab of https://github.com/puppylinux-woof-CE/woof-CE (or a fork):

![](https://i.imgur.com/kVWWdlQ.png)

2. Select the Puppy to build:

![](https://i.imgur.com/RBb37jx.png)

3. Click "Run workflow". Specify a version number, specify a release name suffix and click "Run workflow":

![](https://i.imgur.com/D0yaV9U.png)

The release name suffix can be empty, but otherwise must start with "-" (i.e. -alpha, -alpha1, -beta2, -rc1). 

4. Wait for the build to start (refresh the page if needed), then click it:

![](https://i.imgur.com/RNUUALr.png)

5. Select a job (there may be only one option):

![](https://i.imgur.com/jXoDpq6.png)

6. Get a healthy snack and monitor the logs:

![](https://i.imgur.com/4VxZ09s.png)

Bear in mind that unlike the continuous builds on every push or pull request to the testing branch, which use aggressive caching that reduces build times to several minutes, release builds like yours are slow. They download and build many things from scratch with an up-to-date kernel, to ensure the entire build flow works end-to-end.

7. If the build has passed, go back to https://github.com/puppylinux-woof-CE/woof-CE (or your fork) and your shiny new Puppy should be available under Releases:

![](https://i.imgur.com/NWcZ95x.png)

8. Get more healthy snacks, call your friends and throw a Puppy testing party.