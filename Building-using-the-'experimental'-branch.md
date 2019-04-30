Currently there is an 'experimental' branch. It's not that experimental, some changes, even minor changes, are really dramatic. So there's the need for an experimental branch.

If you know what you're doing, then stop reading.

Sometimes i need to rebase against the testing branch so that commits in experimental are clearly "visible"

If there is activity in the experimental branch you might want to clone it every 2 weeks or so and build from scratch

```
rm -rf woof-CE-exp
git clone -b experimental --depth 1 https://github.com/puppylinux-woof-CE/woof-CE woof-CE-exp
```

This is a small download as it ignores other branches and the git history.

