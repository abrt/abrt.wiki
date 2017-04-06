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

# FAF
## create release
1. update CHANGLELOG.md - add new items to "Changed" and "Added" sections
2. `./autogen.sh && ./configure`
3. `make release-minor` or `make release-major` as needed
4. `git push && git push --tags`
5. add blog post and link on google+

## build in COPRs
1. `make srpm`
2. build in https://copr.fedorainfracloud.org/groups/g/abrt/coprs/

## FAF internal
1. cd to your local faf internal clone
2. run merge-upstream.sh with 1 argument - path to your local faf clone,
   for example: `./merge-upstream.sh ../faf_UPSTREAM`
3. check the diffs, edit if needed and close
4. new commit will appear, do `git push`
5. run autogen with, path to your faf clone set in UPSTREAM_FAF_PATH variable, for example
   `UPSTREAM_FAF_PATH=../faf_UPSTREAM/ ./autogen.sh`
6. `make srpm`
7. go to your internal COPR and do a new build

# Retrace Server
## Create release in upstream

1. `./autogen.sh`
2. `make release-minor` or `make release-major`  or `make release-fix` as needed
3. `git push && git push --tags`
4. add blog post and link on google+

## Create release in dist-git repository 
1. `make srpm`
2. _if you make release for the first time:_
    _Clone the repository via `$ fedpkg clone retrace-server`._
2. cd retrace-server
3. `git pull`
4. import `.srpm` you created in step 1. `fedpkg import <path_to_srpm>`
5. check the specfile and edit if needed
6. stage spec file `$ git add $SPECFILE` and create a new commit `$ git commit -s`
7. try local build `$ fedpkg local`
8. try scratch build in koji `$ koji build --scratch $FEDORA_VERSION $SRPM` (FEDORA_VERSION is for example `rawhide` or `f25`)
9. push created commit into dist-git `$ fedpkg push`
10. do a build `$ fedpkg build`
11. repeat for all opsys's - `git checkout <opsys>` and repeat from step 3. (opsyses are el7, f26, f25 or whatever is currently supported)
12. submit update to bodhi `https://bodhi.fedoraproject.org/`
    1. log in
    2. create -> New Update
    3. fill 'Packages' and candidate builds should appear (one build for each opsys)
    4. fill BZ's, Update notes and Final details
    5. submit
