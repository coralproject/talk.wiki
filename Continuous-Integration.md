We work hard to keep Talk's architecture simple so that you can implement your CI / deployment flow(s) of choice.

At Coral, we use circleci to run our ci: [https://circleci.com/gh/coralproject/talk](https://circleci.com/gh/coralproject/talk).

Our pipeline commands can be found in [circle.yml](https://github.com/coralproject/talk/blob/master/circle.yml).

Our pipeline will _test_, _lint_, and _build_ all pushes to the repo.

Any branch not passing CI will not be merged into master.

If you're working in a fork, please run each of the steps locally before submitting a PR.

