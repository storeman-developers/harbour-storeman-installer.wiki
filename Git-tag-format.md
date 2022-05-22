### Summary

From 22 May 2022 on, for releases git tags are used which conform to `<version>-<release>`, e.g., `1.2.4-release1` as a tag name, which results at Jolla's OBS ([build.sailfishos.org](https://build.sailfishos.org/)) in, e.g., `harbour-storeman-installer-1.2.4-1.13.1.jolla.armv7hl.rpm` as the resulting RPM file name, with its spec file initially containing `Version: 1.2.4` and `Release: release1`, but the release is overwritten later in the build process.

The `<version>` is a [semantic version](https://semver.org/).

The `<release>` is comprised of `{alpha|beta|rc|release}` postfixed by a natural number ≥ 1, e.g., `beta3`.  `{alpha|beta|rc|release}` indicates the status of the software.  No other identifiers shall be used for any published version, but for the purpose of testing infrastructure other nonsensical identifiers as `adud` may be used, which do *not* trigger a build at GitHub and OBS, when configured accordingly; mind the sorting (`adud` < `alpha`).

Only increasing the postfixed number in the `<release>` field is solely allowed for spec file changes.  As soon anything is changed outside of the spec file (code, supplementary data etc.), at least the micro release number must be increased.  Note that it is irrelevant, if these changes do not end up in the binary RPM, because they will definitely end up in the SRPM and the Source-Tarball!


### Analysis of `tar_git`

[Documented at the Storeman Wiki](https://github.com/storeman-developers/harbour-storeman/wiki/Git-tag-format#analysis-of-tar_git).