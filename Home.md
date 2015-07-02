# Development Protocol

* Branch "master" keeps the last released version of the the queries/webserver and webclient respectively. This branch now includes the v0.2.0 release.
* Branch "v0.3.0" includes the development of the next release, which will offer support for venues+authors+journals. 
* Branch "dev" includes everything beyond v0.3.0. 
* The tags of the project keep track of previous versions

This means:

* master branch includes the current published version. 
* Bug fixing or any other development related with v0.2.0 will be done following this process:
   - Creating a new branch from master. Please, call it following the
pattern: "feature/NAME", where NAME points at the issue or summarizes
the changes. For instance "feature/issue29" or
"feature/zoom-author-collaraboration" for issue 29.
   - Implementing the changes to address the fix/improvement in the new branch.
   - Sending a pull request over master branch.
* Support for journals (and other version-related features) will be done in v0.3.0 branch. Please check in the milestone description which feature this version is going to include.
* Any extra support not included in v0.3.0 will be done in "dev". 
