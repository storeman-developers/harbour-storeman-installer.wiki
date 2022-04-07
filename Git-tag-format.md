### Summary

From 29 March 2022 on, for releases git tags are being used which conform to `sfosX.Y[.Z]_release/<version>-<release>`, e.g., `sfos4.2_release/0.3.0-5` as a tag name, which results at Jolla's OBS ([build.sailfishos.org](https://build.sailfishos.org/)) in, e.g., `harbour-storeman-0.3.0-1.13.1.jolla.armv7hl.rpm` as the resulting RPM file name, with its spec file initially containing `Version: 0.3.0` and `Release: sfos4.2_release5`, but the release is overwritten later in the build process.

Similarly alpha or beta versions are tagged as `sfosX.Y[.Z]_{alpha|beta}/<version>-<release>` (e.g., `sfos4.2_beta/0.3.0-5`), which results at Jolla's OBS in, e.g., `harbour-storeman-0.3.0-1.7.1.jolla.armv7hl.rpm`.<br />
Note that the release number must bye stubbornly increased for GitHub for all {alpha|beta|release} versions to achieve the correct order of releases, while the SailfishOS-OBS will do that automatically, but separately for each OBS repository!

The `sfosX.Y[.Z]` denotes the branch in which the tag is set and the `{alpha|beta|release}` the status of the software.  Hence other identifiers such as `abc` may be used to *not* trigger a build at GitHub and OBS.


### Requirements

* Have the regular `%version-%release` from the spec file in the tag names, because that is how the RPMs built at GitHub are named.


### Analysis of `tar_git`

Note that SUSE's `tar_scm` is something different (though it also supports git / GitHub) and not installed at [build.sailfishos.org](https://build.sailfishos.org/).

Jolla's `tar_git`'s source code repository: https://github.com/MeeGoIntegration/obs-service-tar-git<br />
The shell script, which does the job: https://github.com/MeeGoIntegration/obs-service-tar-git/blob/master/tar_git

I went through it until I fully understood the parsing of tags:
1. A valid tag for `tar_git` may be prefixed by either a small "v" or a "vendor string" ending in a slash ("/").  Both are cut out, a "v" is discarded, but a "vendor string" is prepended (without the slash) to the release field in the spec file (but see 4.).
2. A valid tag for `tar_git` may contain at most a single dash ("-").  If the sub-string starting at the dash conforms to the extended regular expression (ERE) `\-[[:alnum:]]+$`, it is put into the release field (without the dash) and the part up to the dash into the version field by `tar_git`.  Hence a valid tag can be used to fully rewrite the version and release fields in the spec file, before OBS builds this package (but see 4.).
3. The resulting, stripped tag must conform to the extended regular expression (ERE) `^[[:digit:]]+\.[[:alnum:].~+]*$` (but is actually [written much more complicated](https://github.com/MeeGoIntegration/obs-service-tar-git/blob/master/tar_git#L406)) and originate from the branch provided by the `branch` parameter, otherwise it is discarded.
4. Later in the build process, the release version is overwritten with `1.I.1`, with I being the build revision of this package.
5. If there is no valid tag or if a commit ID (short-hash) was provided, `tar_git` [looks for the "closest" tag](https://github.com/MeeGoIntegration/obs-service-tar-git/blob/master/tar_git#L960) which fulfils aforementioned rules (i.e., runs through steps 1 to 3 with it), but misses to filter for the branch provided by the `branch` parameter.  It then appends a date string and a short-hash, which are a clear indication that this code path was used.

Because older release tags always contained two dashes, they were discarded and the alternate code path found `v0.2.12-master` as then newest "valid" tag (although referring to the master branch instead one of the release branches) and used it.

Once understood how it works, one can play with it: For `1.2.3+git1`, `1.2.3~git1` and `1.2.3.git1` the whole string will become part of the RPM file-name, for `1.2.3-git1`, `git1/1.2.3`  and `foo/1.2.3-bar` only the `1.2.3`.  In the spec file utilised for building, the version field will be set to `1.2.3` for all examples and the release field to `foobar` for the last example.


### Usage of the `token` parameter

When the `token` parameter contains a non-empty string (not a regular expression), this is used as a sub-string a valid tag must match to, otherwise the tag is discarded.