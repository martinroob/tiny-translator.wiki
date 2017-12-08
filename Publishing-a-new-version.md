This page is a checklist of what to do for publishing a new version.

* Preparations before publishing
  * Update Changelog.md to the next version.
  * Update build version and build time in app.config.ts
  * extract i18n and commit
  * (for last test) use new version to translate newly generated texts in German and Russian (French is auto translated)
  * copy back changed translation files, commit and rebuild (`npm build-prod`).
  * push to Git Hub and merge pull request to master, delete the feature branch
  * `git checkout master; git pull`
  * tag it with actual version: `git tag v0.10.0`, `git push --tags`
* Publishing to Git Hub Pages
  * Be sure, everything is commited, tagged, and working.
  * `npm run build-prod`
  * `export HOME=/c/users/martin` (on my pc only)
  * `angular-cli-ghpages --no-silent`
  * Check it by clicking the link on Readme page [Tiny Translator](https://martinroob.github.io/tiny-translator)
* Publishing to Docker Hub
  * Be sure, everything is commited, tagged, and working.
  * `export DOCKER_ID_USER="martinroob"`
  * `export VERSION=0.x` (set to current version)
  * Build image for version x: `docker build -t tiny-translator:$VERSION .`
  * Build it as "latest": `docker build -t tiny-translator:latest .`
  * `docker tag  tiny-translator:$VERSION $DOCKER_ID_USER/tiny-translator:$VERSION`
  * `docker tag  tiny-translator:latest  $DOCKER_ID_USER/tiny-translator:latest`
  * `docker push $DOCKER_ID_USER/tiny-translator:$VERSION`
  * `docker push $DOCKER_ID_USER/tiny-translator:latest`
