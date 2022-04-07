### Summary

From 7 April 2022 on, for releases git tags are used which conform to `<version>` being a semantic version, e.g., `1.2.4` as a tag name, which results at Jolla's OBS ([build.sailfishos.org](https://build.sailfishos.org/)) in, e.g., `harbour-storeman-installer-1.2.4-1.13.1.jolla.armv7hl.rpm` as the resulting RPM file name, with its spec file initially containing `Version: 1.2.4` and `Release: <release>`, but the release is overwritten later in the build process.

The `<release>` is comprised of `{alpha|beta|release}` postfixed with a natural number, e.g., `beta3`.  `{alpha|beta|release}` indicates the status of the software.  Other identifiers such as `adud` may be used to *not* trigger a build at GitHub and OBS, when configured accordingly.

Because alpha, beta and release versions are tagged the same (just `<version>`), the version number must be stubbornly increased for GitHub for all {alpha|beta|release} versions to achieve the correct order of releases, while the SailfishOS-OBS will do that automatically, but separately for each OBS repository!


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
4. Later in the build process, the release version is overwritten with `1.I.1`, with I being an internal build revision of this package, counted up separately for each OBS repository.
5. If there is no valid tag or if a commit ID (short-hash) was provided, `tar_git` [looks for the "closest" tag](https://github.com/MeeGoIntegration/obs-service-tar-git/blob/master/tar_git#L960) which fulfils aforementioned rules (i.e., runs through steps 1 to 3 with it), but misses to filter for the branch provided by the `branch` parameter.  It then appends a date string and a short-hash, which are a clear indication that this code path was used.

Because older release tags for `harbour-storeman` always contained two dashes, they were discarded and the alternate code path found `v0.2.12-master` as the newest "valid" tag (although referring to the master branch instead one of the release branches!) and used it.

Once understood how it works, one can play with it: For `1.2.3+git1`, `1.2.3~git1` and `1.2.3.git1` the whole string will become part of the RPM file-name, for `1.2.3-git1`, `git1/1.2.3`  and `foo/1.2.3-bar` only the `1.2.3`.  In the spec file utilised for building, the version field will be set to `1.2.3` for all examples and the release field to `foobar` for the last example (which is later substituted by 1.I.1).

#### Source archive name
`tar_git` always renames the source archive to `<name>-<version>.<extension>`, while retaining the name and the extension, there seems to be no way to achieve `<name>-<version>-<release>.<extension>` as its source archive.  If no valid {https|http|ftp} path to a source archive is provided, it performs a git check out using the tag determined as described above.

Hence the `%prep` section of a spec file **must** contain `%setup [-q] [-n %{name}-%{version}]`, but no other `-n` parameter can be used (which might as well be omitted)!


### Usage of the `token` parameter

When the `token` parameter contains a non-empty string (not a regular expression), this is used as a sub-string a valid tag must match to, otherwise the tag is discarded.  Hence `sfos` can be used as a token.