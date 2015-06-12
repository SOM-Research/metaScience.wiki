# Development Protocol

* Branches "master" and "gh-pages" keeps the last released version of the the queries/webserver and webclient respectively. These branches now includes the first release we did, which is labeled as "v0.1.0" (support only for venues).
* Branches "v0.2.0" and "v0.2.0-web" includes the development of the next release, which will offer support for venues+authors. 
* Branches "dev" and "dev-web" includes everything beyond v0.2.0.

This means:

* master/gh-pages are usually static and will be updated each time we finish a vX.Y.Z release. For instance, once we finish v0.2.0 we update them.
* Bug fixing or any other development related with venues+authors will be done in branches "v0.2.0" and "v.0.2.0-web".
* Any extra support (e.g., journals) will be done in "dev" and "dev-web". Anything included in these branches does not have to do with the venues+authors support and therefore is not required for v0.2.0.
