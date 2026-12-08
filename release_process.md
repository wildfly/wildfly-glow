# Releasing WildFly Glow

* `bash release.sh -d <next SNAPSHOT> -r <release>`
* Commit the updated documentation (`docs/index.html`).
* `git push upstream main`
* Create a release in github with the newly created tag, upload the `cli/target/wildfly-glow-<version>.zip` file.
