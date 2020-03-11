# Quick links:
- [ABRT](#in-upstream-git-repository-httpsgithubcomabrt)
- [ABRT Server Info Page](#abrt-server-info-page)
- [FAF](#faf)
- [retrace-server](#retrace-server)

___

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

___

# abrt-server-info-page
## Create a new release in upstream
1. Tag a new release with `tito`.
```
$ tito tag NEW_TAG
```

2. Push the new release and tags to upstream.
```
$ git push NEW_TAG
```

3. Create a source archive for a new downstream release.
```
$ tito build --tgz
```

## Create new update in downstream
1. Clone downstream repository with fedpkg.
```
$ fedpkg clone abrt-server-info-page
$ cd abrt-server-info-page
```

2. Add new sources. (Taken from `/tmp/tito/abrt-server-info-page*.tar.gz`)
```
$ fedpkg new-sources abrt-server-info-page-NEW_TAG.tar.gz
``` 

3. Update spec file for the new release (Version, Release, Changelog, and other relevant changes.) 
4. Try a scratch-build. (*not required)
```
$ fedpkg srpm
$ fedpkg scratch-build --srpm abrt-server-info-page*.srpm
```

5. Push the changes and build new package.
```
$ fedpkg push
$ fedpkg build
```

6. Cherry-pick the new-release commit to older Fedora/EPEL releases.
```
$ fedpkg switch-branch f30
$ fedpkg cherry-pick XXYYZZ
```

7. Create an update in [bodhi](https://bodhi.fedoraproject.org/updates/new).

___

# FAF
## create release
1. update CHANGLELOG.md - add new items in the `[Unreleased]` section under `Added`, `Changed` and `Removed`, as needed
2. `./autogen.sh && ./configure`
3. `make release-fix` or `make release-minor` or `make release-major` as needed
4. `git push && git push --tags`

## build in COPRs
1. `make srpm`
2. build in https://copr.fedorainfracloud.org/groups/g/abrt/coprs/

## FAF internal
1. Make sure your faf clone HEAD is set to the latest release tag, e.g. `$ git checkout [version_number]`.
2. `cd` to your local faf internal clone.
3. Run autogen with the path to your faf clone set in the UPSTREAM_FAF_PATH variable, for example
   `UPSTREAM_FAF_PATH=../faf_UPSTREAM/ ./autogen.sh`
4. `make srpm`
5. Go to your internal COPR under https://copr.devel.redhat.com/coprs/abrt/ and do a new build.

## Docker image
1. `cd docker`
2. `make build`
3. `docker login` login into your docker hub account
4. `docker tag faf-image abrt/faf-image:latest`
5. `docker push abrt/faf-image:latest`
6. `docker tag faf-image abrt/faf-image:<version>`
7. `docker push abrt/faf-image:<version>`
8. In dockerhub edit tags (and point to correct dockerfile)

## _Docker DB image_
_Only release if some changes were either in base postgres image or in our image_
1. `cd docker`
2. `make build_db`
3. `docker login` login into your docker hub account
4. `docker tag postgres-semver abrt/postgres-semver:latest`
5. `docker push abrt/postgres-semver:latest`
6. `docker tag postgres-semver abrt/postgres-semver:<postgres_version>.<our_version>`
7. `docker push abrt/postgres-semver:<postgres_version>.<our_version>`
8. In dockerhub edit tags (and point to correct dockerfile)

___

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
2. `cd retrace-server`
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
