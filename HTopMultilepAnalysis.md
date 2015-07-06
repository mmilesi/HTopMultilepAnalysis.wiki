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
Both packages are maintained in Git now and take also advantage of the very nice features of the GitHub web interface. However, we still release tags also on SVN at CERN for non-Git-acquainted users.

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

This has to be done only for the first time you set up a given ASG release!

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

Have a look at the content of the scripts/ folder:

```
submit-grid-HTopMultilep.sh
submit-grid-singleDS-HTopMultilep.sh
submit-local-HTopMultilep.sh
submit-lxbatch-HTopMultilep.sh
```

These one-liner bash scripts contain just the shell command sequence that is used to run the job steering macro on the various drivers (local, grid ...). As an example, let's see how to submit a local job for the main HTopMultilepAnalyis, running on a single dataset:

```
test-HTopMultilep --inDSType INDSTYPE --inDir /PATH/TO/DIR/CONTAINING/DATASET/ --inDSName DATASETFOLDER --outDir OUTDIR --maxEvents N
```

where:

* `INDSTYPE` is a string that is used to identify the sample processed. It's needed to distinguish full xAODs from DxAODs, and should have a structure like (e.g.) `INDSTYPE=DxAOD-2015-13TeV`
* `/PATH/TO/DIR/CONTAINING/DATASET/` is the path to the directory containing the datasets sub-directories
* `DATASETFOLDER` is the name of the folder relative to the dataset under question
* `OUTDIR` is the name of the output directory which will be created where the job has been executed. It will contain the output histograms, trees, cutflow histograms etc. The choice of the name of this folder is up to the user
* `N`: must specify on how many events you wish to run over ( N = -1 : run on all events ) 

Other options are available. They can be shown just by doing:

```
test-HTopMultilep --help
```

## Configuring the algorithms


## Working on the Grid

# Algorithms Available

## Event Selection
## Analysis categorisation
## Truth Matching
## NTuple Creation

# Handling Systematics