# Branch design

I keep three branches so I can follow Livox, maintain the driver I use day to day, and try changes in my own projects. In this clone, `origin` is my GitHub fork and `upstream` is the official Livox repository.

## master

This branch mirrors the official Livox `master`. I fetch from `upstream` and update it with `git merge --ff-only upstream/master`. It gives me a clean base for comparing changes and for creating a branch when I want to send a pull request to Livox.

## main

This is the default branch of my fork and the driver I normally use. It starts from the official code and includes upstream pull requests that I think are worth using before Livox merges them. When I integrate a PR, I add its entry to section 7 of the README in the same commit. I use [reviewed_pull_requests.md](reviewed_pull_requests.md) to remember which proposals I integrated, skipped, or want to revisit.

When Livox releases changes I want to use, I update `master` from `upstream` and then merge `master` into `main`.

## develop

This branch starts from `main` and includes changes I want to try or use in my own projects before deciding whether to keep them in my usual driver. I created it to use separate point-cloud and IMU frames for each LiDAR while Livox reviews the proposal. [PR #271](https://github.com/Livox-SDK/livox_ros_driver2/pull/271)

When I update `main`, I switch to `develop` and run `git merge main`. That brings in the pull requests I selected for everyday use and keeps the features I am working with. I prepare contributions to Livox on separate branches based on the official `master` and can merge those branches into `develop` for local use.
