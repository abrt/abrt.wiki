# How to generate patches for CentOS 7

This wiki page describes the workflow to create patches for ABRT and libreport for CentOS 7.

We maintain `rhel7` and `centos7` branches in libreport's and ABRT's repository. The `rhel7` branch is the  version of ABRT and libreport that is currently in RHEL7 and the same applies to `centos7` branch for CentOS 7.

When a new RHEL7 is released, we rebase our `centos7` branch by running the following command:
```
$ git rebase rhel7 centos7
```
After that the changes that were made in 'rhel7' branch are reflected in `centos7` branch as well.
If it is necessary, we add additional patches to the `centos7` branch to ensure the right functionality in CentOS 7.

After everything is done, we create patches from the `centos7` branch by running the following command:
```
$ git format-patch $LATEST_RHEL7_RELEASE -N --start-number 1000 --topo-order
```

Then follow the steps that are described here: https://wiki.centos.org/Sources

## Example of the workflow for ABRT:
1. Clone our ABRT repository for RHEL7.
```
$ mkdir ~/rhel
$ cd ~/rhel
$ git clone abrt/abrt.git
```
2. Rebase the `centos7` on top of the `rhel7` work.
```
$ cd ~/rhel/abrt
$ git rebase rhel7 centos7
```
3. Generate patches from the `centos7` branch.
```
$ git checkout centos7
$ git format-patch $LATEST_RHEL7_RELEASE -N --start-number 1000 --topo-order
```
4. Clone ABRT from the CentOS's dist-git repository and download the sources.
```
$ mkdir ~/centos
$ cd ~/centos
$ git clone  https://git.centos.org/git/centos-git-common.git
$ git clone  https://git.centos.org/git/rpms/abrt.git
$ ls
abrt centos-git-common
$ cd abrt
$ git checkout c7
$ ../centos-git-common/get_sources.sh
```
5. Copy all patches we've generated from our `centos7` branch to the **SOURCE** directory in the cloned repository.
```
$ cp ~/rhel/abrt/1000-name-of-the-commit.patch ~/centos/abrt/SOURCES/
```
6. Manually modify the spec file.
* Add the generated patches (_Patch0001: 0001-patch-name etc_) to the spec file.
* Apply changes from patches that are related to the spec file (_these usually have a `spec:` prefix_), then remove these patches.
* Increase the release number by 1.
* Update the changelog.

7. Locally build the RPMs with the changes in the cloned ABRT's CentOS dist-git directory.
```
$ rpmbuild --nodeps --define "%_topdir `pwd`" -bs SPECS/abrt.spec
# if that works, 
$ rpmbuild --define "%_topdir `pwd`" -ba SPECS/abrt.spec
```
8. Test the builded RPMs on CentOS machine. 
9. Create a commit in ABRT's CentOS dist-git.
```
# add spec file
$ git add SPECS/abrt.spec
# add the new patches
$ git add SOURCES/0001-patch-name [SOURCES/0002-patch-name]
$ git commit -s
```
10. Generate a patch from the commit that you've created (_in CentOS dist-git_).
```
$ git format-patch HEAD~
```
11. Send an email to `centos-devel` list with the patch as an attachment or/and to `johnny AT CentOS DOT org`.