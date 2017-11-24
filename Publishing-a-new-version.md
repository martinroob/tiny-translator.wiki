This page is a checklist of what to do for publishing a new version.

* Preparations before publishing
  * Update Changelog.md to the next version.
  * Update build version and build time in app.config.ts
  * extract i18n and commit
  * (for last test) use new version to translate newly generated texts in German and Russian (French is auto translated)
  * copy back changed translation files, commit and rebuild (`rpm build-prod`).
  * push to Git Hub and merge pull request to master
* Publishing to Git Hub Pages
* Publishing to Docker Hub