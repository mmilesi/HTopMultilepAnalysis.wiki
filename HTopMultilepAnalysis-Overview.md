<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
  - [Current recommended tags](#currentrecommendedtags)
  - [Installing](#installing)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<a name="introduction"/>
# Introduction

This package perfomrs the ATLAS Run2 ttH to multileptons analysis.

It compiles in RootCore environment, by setting up an appropriate ASG [AnalysisBase](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/AnalysisBase)/[AnalysisTop](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/AnalysisTop) release.

In general, this package is to be used in combination with the [xAODAnaHelpers](https://github.com/UCATLAS/xAODAnaHelpers) FW package. However, several algorithms (`HTopMultilepMiniNTupMaker`, `HTopMultilepNTupReprocesser`) can be run in stand-alone mode, hence the user can happily ignore the content of xAODAnaHelpers.

However, xAODAnaHelpers needs to be checked out as we rely on the powerful job submission script which lives in it.

<a name="currentrecommendedtags"/>
## Current recommended tags

Make sure you download **both** packages and setup the correct ASG release! The package works in both Base and Top flavours of the ASG release.

Package name | Tag | Date | ASG Release
------------ | ---------- | ---------- | ----------
xAODAnaHelpers | HTopMultilep-00-02-02 | 03 Oct 2016 | 2.4.18 (Top,2.4.18)
HTopMultilepAnalysis | 00-02-04 | 03 Oct 2016 | 2.4.18 (Top,2.4.18)

<a name="installing"/>
## Installing

In order to be up and running, you need first to check out some suitable tag of both HTopMultilepAnalysis and xAODAnaHelpers.

Both packages are maintained in Git now and take also advantage of the very nice features of the GitHub web interface. However, **upon request** we can still release tags also on SVN at CERN for non-Git-acquainted users. This will be done only if strictly necessary, and does not imply the most recent tag is already available in SVN (it will always be in Git!).

### Checkout: Git

NB: in Git, you can’t really check out a tag, since they can’t be moved around. If you want to put a version of your repository in your working directory that looks like a specific tag, you can create a new branch at a specific tag with `git checkout -b [branchname] [tagname]` (see [here](https://git-scm.com/book/en/v2/Git-Basics-Tagging) for more info)

* checkout xAH:

```
git clone https://github.com/UCATLAS/xAODAnaHelpers xAODAnaHelpers
cd xAODAnaHelpers
git checkout -b myxAHTagLocalName XX-YY-ZZ
```

, where ```myxAHTagLocalName``` is a name of your choice for the local branch that points to the chosen tag. I recommend to use the same name ```XX-YY-ZZ``` as the tag you want to check out.

* checkout HTopMultilepAnalysis:

```
git clone https://github.com/mmilesi/HTopMultilepAnalysis.git HTopMultilepAnalysis
cd HTopMultilepAnalysis
git checkout -b myHTopMLTagLocalName XX-YY-ZZ
```

, where ```myHTopMLTagLocalName``` is a name of your choice for the local branch that points to the chosen tag. I recommend to use the same name ```XX-YY-ZZ``` as the tag you want to check out.

**NB**: if you have a GitHub account and [SSH keys set up](https://help.github.com/articles/generating-an-ssh-key/), you can also clone over SSH instead of https:

```
git clone git@github.com:UCATLAS/xAODAnaHelpers.git xAODAnaHelpers
git clone git@github.com:mmilesi/HTopMultilepAnalysis.git HTopMultilepAnalysis
```

### Checkout: SVN

* checkout xAH:
```
svn co svn+ssh://svn.cern.ch/reps/atlasinst/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-XX-YY-ZZ xAODAnaHelpers
```
* checkout HTopMultilepAnalysis:
```
svn co svn+ssh://svn.cern.ch/reps/atlasphys-hsg8/Physics/Higgs/HSG8/AnalysisCode/multileptons/xAOD/HTopMultilepAnalysis/tags/HTopMultilepAnalysis-XX-YY-ZZ  HTopMultilepAnalysis
```
