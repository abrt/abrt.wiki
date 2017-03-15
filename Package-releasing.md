# In upstream git repository (https://github.com/abrt)
All following steps are automated by Makefile release-{major,minor,fix} targets.

1. create source (tarball)
2. add a new entry into changelog in spec file
3. create a release commit
4. create git tag
5. add a new entry into CHANGELOG.md

Then you need to push the created commit and tag into git repository.

Example for a minor release:

1. `$ make release-minor`
2. `$ git push origin master`
3. `$ git push --tags origin master`


# In dist-git repository 
Clone the repository via `$ fedpkg clone $REPO_NAME`.

1. add a new source file (you get the file from upstream repo) `$ fedpkg new-sources $UPSTREAM_SOURCE`
2. modify spec file
    * change `Version` to the new one
    * set `Release` to `1`
    * address all changes which was done in upstream spec file from last release (specfile is not shipped by source file)
    * add a changelog entry
3. stage spec file `$ git add $SPECFILE` and create a new commit `$ git commit -s`
4. try local build if you are on the right system `$ fedpkg local`
4. try scratch build in koji `$ koji build --scratch $FEDORA_VERSION $SRPM` (FEDORA_VERSION is for example `rawhide` or `f25`)
5. push created commit into dist-git `$ fedpkg push`
6. do a build `$ fedpkg build`
7. submit update to bodhi `https://bodhi.fedoraproject.org/`
