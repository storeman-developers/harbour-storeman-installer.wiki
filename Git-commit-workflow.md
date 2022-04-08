**Git commit workflow for Storeman**

This is the commit workflow used for `harbour-storeman-installer`.

<br />
&nbsp;Pull requests<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▼

`devel` branch ───► `master` branch

<br />

All "horizontal" pull requests (i.e., from `devel` to `master` and from `master` to the release branches) *must* be regular merge commits, except for PRs comprised of a single commit for which a "squash merge"-commit is adequate (i.e., better than a regular merge commit, which is also working)!

Note that the basic idea is to accumulate pull requests (PRs) merged into the `devel` branch, move them in tranches (i.e., from time to time) into the `master` branch (which is subjected to different CI builds for quality assurance, see below).