## General rules/lessons learned

1. Always work out of your own forked repository, on a branch that is not `master` (avoid confusion) e.g. `rosskevin/feature-xyz`
1. Do not release code to the world (unless it is a private tester) that is not merged to `openvrmc/OpenVR-MotionCompensation/master` and tagged as a release
1. Always create a `release` on https://github.com/openvrmc/OpenVR-MotionCompensation/releases from your commit when you are ready.  You can mark it as a `pre-release`
1. Always summarize (bullet points) changes in the release page for history