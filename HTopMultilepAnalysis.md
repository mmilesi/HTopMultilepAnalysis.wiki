<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
  - [Installing](#installing)
  - [Current recommended tags](#recommendedtags)
  - [Setting up and running](#setupandrun)
  - [Configuring the algorithms](#configuring-algorithms)
  - [Working on the Grid](#work-on-the-grid)
- [Algorithms Available](#algorithms-available)
  - [Event Selection](#event-selection)
    - [HTopMultilepEventSelection.cxx](#htopmultilepeventselection)
  - [Analysis categorisation](#analysis-categorisation)
    - [HTopMultiepAnalysis.cxx](#htopmultilepanalysis)
  - [Truth Matching](#truth-matching)
    - [TruthMatchAlgo.cxx](#truthmatchalgo)
  - [NTuple Creation](#ntuple-creation)
    - [HtopMultilepTreeAlgo.cxx](#htopmultileptreealgo)
    - [HtopMultilepTree.cxx](#htopmultileptree)
- [Handling Systematics](#handling-systematics)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


# Introduction

Welcome to the HtopMultilepAnalysis wiki!

This is a RootCore package to be used alongside [xAODAnaHelpers](https://github.com/UCATLAS/xAODAnaHelpers) for the ATLAS RunII HTop to Multileptons analysis. 

It works by setting up an [ASG Base](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/AnalysisBase) release.

## Installing

In order to be up and running, you need first to check out some suitable tag of both HTopMultilepAnalysis and xAODAnaHelpers.
Both packages are developed in Git now and take also advantage of the very nice features of the GitHub web interface. However, we still release tags also on SVN at CERN for non-Git-acquainted users.

NB: in Git, you can’t really check out a tag, since they can’t be moved around. If you want to put a version of your repository in your working directory that looks like a specific tag, you can create a new branch at a specific tag with `git checkout -b [branchname] [tagname]` (see [here](https://git-scm.com/book/en/v2/Git-Basics-Tagging) for more info)

### For Git users

* checkout xAH:

```
git@github.com:UCATLAS/xAODAnaHelpers.git xAODAnaHelpers
cd xAODAnaHelpers
git checkout -b  myxAHTagLocalName XX-YY-ZZ
```

, where `myxAHTagLocalName` is a name of your choice for the local branch that points to the chosen tag. 


* checkout HTopML:

```
git clone git@github.com:mmilesi/HTopMultilepAnalysis.git HTopMultilepAnalysis
cd HTopMultilepAnalysis
git checkout -b  myHTopMLTagLocalName XX-YY-ZZ
```
, where ```myHTopMLTagLocalName``` is a name of your choice for the local branch that points to the chosen tag. 

### For SVN users

* checkout xAH:
```
svn co svn+ssh://svn.cern.ch/reps/atlasinst/Institutes/UChicago/xAODAnaHelpers/tags/xAODAnaHelpers-XX-YY-ZZ xAODAnaHelpers
```
* checkout HTopML:
```
svn co svn+ssh://svn.cern.ch/reps/atlasphys-hsg8/Physics/Higgs/HSG8/AnalysisCode/multileptons/xAOD/HTopMultilepAnalysis/tags/HTopMultilepAnalysis-XX-YY-ZZ  HTopMultilepAnalysis
```

## Current recommended tags

Make sure you download **both** packages and setup the correct ASG release!

Package name | Tag | ASG Release
------------ | ---------- | ----------
xAODAnaHelpers | 00-03-07 | 2.3.15
HTopMultilepAnalysis | 00-01-03 | 2.3.15

## Setting up and running

* Setup the release:

```
rcSetup Base,2.X.Y
``` 

* Checkout requested special tags of ASG packages (**una tantum**):

You need to manually checkout some ASG packages and apply some svn patches. Execute a handy python helper (remembering to give as command argument also the number identifier of this ASG release), and you'll automatically have all the recommended package tags for the release you are using:

```
python xAODAnaHelpers/scripts/checkoutASGtags.py 2.X.Y
```

* Compile with RootCore:

```
rc find packages
rc compile
```

* Run the analysis (on the local driver):

It's now time to run! Let's create a soft link to the `scripts/` directory first:

```
ln -s HTopMultilepAnalysis /scripts .
```
## Configuring the algorithms
## Working on the Grid

# Algorithms Available

## Event Selection
## Analysis categorisation
## Truth Matching
## NTuple Creation

# Handling Systematics