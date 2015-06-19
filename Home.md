# Development Protocol

* Branches "master" and "gh-pages" keeps the last released version of the the queries/webserver and webclient respectively. These branches now includes the first release we did, which is labeled as "v0.1.0" (support only for venues).
* Branch "v0.2.0" includes the development of the next release, which will offer support for venues+authors. As this release will he published in SOM server, both client and server are integrated in the tomcat webapp.
* Branches "dev" and "dev-web" includes everything beyond v0.2.0. To be merged as done in v0.2.0

This means:

* master/gh-pages are the current version. As soon as v0.2.0 is released, we will remove gh-pages and keep only master to include the last version.
* Bug fixing or any other development related with venues+authors will be done in branches "v0.2.0".
* Any extra support (e.g., journals) will be done in "dev" and "dev-web". Anything included in these branches does not have to do with the venues+authors support and therefore is not required for v0.2.0.
