## Prerequisites

### GPG

#### Setup
Follow this [tutorial](http://central.sonatype.org/pages/working-with-pgp-signatures.html#generating-a-key-pair).

#### Troubleshooting
 * `No route to host`: probably an IPv6 issue. List available servers with `gpg-connect-agent --dirmngr 'keyserver --hosttable'` and pick one with IPv4.
 * `Inappropriate ioctl for device`: `GPG_TTY=$(tty); export GPG_TTY` does the trick (source https://github.com/pstadler/keybase-gpg-github/issues/11).

### SSH
Make sure you created an SSH key and added it to your Github account (see https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/).

### OSSRH/Maven settings
Make sure your OSSRH JIRA account is properly set up in `~/.m2/settings.xml` (see https://github.com/liquigraph/liquigraph/blob/master/deploy-settings.xml).

## Release
Just run:
1. `mvn release:prepare -Prelease-sign-artifacts` (SCM label is `liquigraph-$VERSION` **NOT the default one!**) and 
1. `mvn release:perform -Prelease-sign-artifacts`
1. then go to https://oss.sonatype.org/ and validate the release:
     * go to staging repositories and locate Liquigraph
     * inspect and close the release
     * then release it!

## Next steps

* Edit the release notes
* Update the online documentation (including the Maven plugin sections!)
* Update the Homebrew recipe (both in https://github.com/Homebrew/homebrew-core and https://github.com/liquigraph/homebrew-liquigraph)