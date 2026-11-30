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

## Reviewing changes

**Check new-file license headers before pushing or merging.** List added files separately against the
target mainline (for example, `git diff --name-only --find-renames --diff-filter=A upstream/main...HEAD`).
For stacked pull requests, also compare against the direct parent branch to identify the files added
by this layer. Check the origin and header of each added file. New source and test files written
independently must use the repository's standard ASF Apache-2.0 header without Akka attribution.
Using an existing API or independently implementing equivalent behavior does not make a file
Akka-derived. If you copy or adapt upstream code, check its license and preserve the required notices.
Passing formatting, tests, or CI does not replace this check.

**Keep a stack of focused commits during development and review.** Each commit should explain one
coherent change. Append focused commits for review feedback so reviewers can see what changed
since the previous round. Do not squash or force-push simply to tidy a branch under review.
If the pull request is squash-merged, squash at merge time. For separately reviewable changes
that depend on each other, use stacked pull requests and identify the order in the descriptions.

## Pull request titles

A type prefix is optional. Both `Document the site build` and
`doc: document the site build` are descriptive pull request titles.
Individual commits do not need a type prefix. When squash-merging, maintainers can edit
the final commit subject to describe the change.
