# Development Protocol

* Branch "master" keeps the last released version of the the queries/webserver and webclient respectively. This branch now includes the v0.3.0 release.
* Branch "v0.4.0" includes the development of the next release. 
* Branch "dev" includes extra things that are out of the scope of any branch
* The tags of the project keep track of previous versions

This means:

* master branch includes the current published version. 
* Bug fixing or any other development related with v0.4.0 will be done following this process:
   - Creating a new branch from master. Please, call it following the
pattern: "feature/NAME", where NAME points at the issue or summarizes
the changes. For instance "feature/issue29" or
"feature/zoom-author-collaraboration" for issue 29.
   - Implementing the changes to address the fix/improvement in the new branch.
   - Sending a pull request over master branch.
* Any extra support not included in v0.4.0 will be done in "dev". 
