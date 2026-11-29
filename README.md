# pekko-site

## Status

This repo is used to publish the home page of the [Apache Pekko website](https://pekko.apache.org). 

Anyone looking to help improve our module specific docs should look at the Git repos
(eg [apache/pekko](https://github.com/apache/pekko)) for the modules.

## Build

The site is built using [Paradox](https://lightbend.github.io/paradox/).

Use Java 17 to build the site locally. Try run:

```
sbt paradox
```

To browse the site locally, run:

```
sbt paradoxBrowse
```

**Note that the `content` folder needs to be updated manually with the latest output in the `target/paradox/site/main` folder.**

There are some details about how to deploy the pages associated with this repo in the
[wiki](https://github.com/apache/pekko-site/wiki/Manual-Publishing).

## Build formatting

The sbt build uses Apache Pekko's Scalafmt configuration. Run `sbt applyCodeStyle`
to format build files and `sbt checkCodeStyle` to check them. The site has no Java
sources, so it does not need the Java formatter plugin.

## Pull request titles

A type prefix is optional. Both `Document the site build` and
`doc: document the site build` are descriptive pull request titles.
Individual commits do not need a type prefix. When squash-merging, maintainers can edit
the final commit subject to describe the change.
