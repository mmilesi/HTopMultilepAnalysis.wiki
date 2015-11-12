<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
  - [Installing](#installing)
  - [Current recommended tags](#currentrecommendedtags)
  - [Setting up and running](#settingupandrunning)
  - [Configuring the algorithms](#configuringthealgorithms)
  - [Working on the Grid](#workingonthegrid)
- [Algorithms Available](#algorithmsavailable)
  - [Event Selection](#eventselection)
    - [HTopMultilepEventSelection.cxx](#htopmultilepeventselection)
  - [Analysis categorisation](#analysiscategorisation)
    - [HTopMultiepAnalysis.cxx](#htopmultilepanalysis)
  - [Truth Matching](#truthmatching)
    - [TruthMatchAlgo.cxx](#truthmatchalgo)
  - [NTuple Creation](#ntuplecreation)
    - [HtopMultilepTreeAlgo.cxx](#htopmultileptreealgo)
    - [HtopMultilepTree.cxx](#htopmultileptree)
- [Handling Systematics](#handlingsystematics)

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
git clone git@github.com:UCATLAS/xAODAnaHelpers.git xAODAnaHelpers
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
xAODAnaHelpers | HTopMultilep-00-01-00 | 2.3.32
HTopMultilepAnalysis | 00-01-13 | 2.3.32

**NB:**

**1. Do not trust the configuration in `.config` files blindly, not even for tags! That is, always check that the configuration for the algorithms is really the one you intend.**

**2.Also, make sure that the order of the algorithm calls in `util/test-HTopMultilep.cxx` reflects what you wish to do!**

**3.At present, a TauSelector module has not been implemented yet in xAODAnaHelpers. This implies that the OverlapRemoval is done by not including taus, at all. Make sure then you do not apply ANY cut on number of taus in your final plots (i.e., be inclusive in nTaus)** 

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
* `N`: must specify on how many events you wish to run over (`N = -1` : run on all events) 

Other options are available. They can be shown just by doing:

```
test-HTopMultilep --help
```

The macro executed by the above command is the:

```
test-HTopMultilepAnalysis.cxx
```

in the `util/` folder. It's fairly simple C++ macro that is used to:

* instantiate and configure all the xAH and HTopML algorithms needed by the user
* set the order of call of the algorithms
* send the job to the selected `EL::Driver` (local, grid, batch ... so far I tested only local and grid! )

## Configuring the algorithms

The configuration files are located into the `HTopMultilepAnalysis/data/` directory. For each algorithm category, the `*.config` files have been put into separate subdirectories:

```
Event/
Muons/
Electrons/
Jets/
Taus/
MET/
Tracks/
OverlapRemoval/
Analysis/
Tree/
```
The name of the configuration files themselves, and the lines where option flags, cut thresholds, WPs are set should be pretty straightforward to understand.

A few words on the:

```
InputContainer     MyContainer_IN
OutputContainer    MyContainer_OUT
```

lines.

The `MyContainer_IN` must be the name of the xAOD container that is going to be processed by this algorithm.
In this regard, the place of the algorithm in question in the ordered list defined in the steering macro is crucial. That is, if this algo is the first in the list to handle, say, muons, then the input container will be the original xAOD container name (i.e., the one you see when you open the xAOD with the `ROOT::TBrowser` or with the `checkxAOD.py` script available in the ASG release). Whereas, if this algorithm processes muons after another algorithm, then the input container will be the output container of the upstream algorithm!

Setting this I/O flags in the wrong way will result in an unpleasant crash at runtime.
To better understand, take some time to look at how the I/O are set with the current configuration I have.

The

```
InputAlgo   MyAlgo_IN
OutputAlgo  MyAlgo_OUT
```

lines concern systematics management. Will explain about these soon, just ignore them for the time being...

## Working on the Grid

A few important steps to do if you wish to run the analysis on the grid.

As a first thing when you log in on your machine, you will need to set up dq2 and PanDA:

```
localSetupDQ2Client

voms-proxy-init -voms atlas

localSetupPandaClient currentJedi --noAthenaCheck
```

Only **after** doing this, setup the ASG release and compile (see instructions above).

The steering macro provided handles grid jobs already. A typical submission command would be something like:

```
test-HTopMultilep --outDir OUTDIR --grid 1 -gridUser GRIDUSERNAME --inGridDSList HTopMultilepAnalysis /doc/{YOURSAMPLELIST}.txt --inDSType INDSTYPE --outDSID GRIDOUTDSIDENTIFIER
```

Have a look into the `doc/` folder to see how a sample list file looks like. The `GRIDOUTDSIDENTIFIER` is a name of your choice that will uniquely identify the output datasets of your grid job.

When you issue the above command, you will be prompted to confirm the output DS identifier. If you say "yes", then the submission will start (usually takes a bit of time, depending on how many samples you are processing).
Inside the steering macro, it's possible to configure the grid job using [EventLoop](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/EventLoop) metadata system, as like as you would do with a direct prun command.

# Algorithms Available

Let's now have a look at what the main parts of the code do.

## Event Selection

### HTopMultilepEventSelector.cxx

An algorithm that applies an event selection.
At the moment, the user can apply a cut based on:

```
( ( minimum number of leptons (muons + electrons) ) || ( minimum number of leptons and taus) ) && minimum number of b-jets.
```

NB: At this stage, the muons and electrons are combined into a "leptons" xAOD custom container, which is then used by all the algorithms downstream. 

## Analysis categorisation

### HTpMultilepAnalysis.cxx

The main HTop analysis algorithm.

It retrieves objects manipulated by the xAH algorithms upstream, and applies analysis-specific event/object categorisation.

The main methods of this class are:

* `HTopMultilepAnalysis::addChannelDecorations()`

A method used to decorate event and lepton objects with specific attributes used afterwards for category definitions.
These custom attributes are also crucial for the subsequent calculation of the MM weights.

* `HTopMultilepAnalysis::fakeWeightCalculator()`

A method that calculates the Matrix Method weights for the fake lepton background estimation. Real/fake rates are manually plugged in at the moment, but in the future the "baseline" rates will be read from an external ROOT file.

* `HTopMultilepAnalysis:: defineTagAndProbeRFRateVars()`

A method that performs a selection for real and fake-enriched CRs (low jet multiplicity, OS and SS respectively), and then defines "Tag&Probe" leptons. The probe in each CR (OS, SS) is used to derive the rates offline, by taking the ratio ( N. probe Tight / N. probe Tight ) binned in pT and eta.

## Truth Matching

### TruthMatchAlgo.cxx

An algorithm that applies truth matching to the reconstructed objects, and decorates them with info about the truth type and origin, as well as info for charge flip leptons.

The main methods of this class are:

* `TruthMatchAlgo::applyTruthMatchingMuon()`

* `TruthMatchAlgo::applyTruthMatchingElectron()`

In these methods we take advantage of the already stored info on the `xAOD::Electron` objects ( i.e., truthType and truthOrigin of the truth particle that has been found matching this electron at reconstruction level ).
To retrieve the same information for the `xAOD::Muon` objects, we either need to pass through the "MuonTruthParticles" `xAOD::TruthParticleContainer` or do a track matching, depending on whether the muon has an ID track or not.

The method:

* `TruthMatchAlgo::checkChargeFlip()`

gets automatically called in the above functions. It finds the primitive (i.e., non-secondary) truth ancestor of the *truth* electron/muon that matches the *reconstructed* electron/muon under question, and if the ancestor is an electron/muon, it compares its charge to the one of the reconstructed particle to assess whether the latter has been reconstructed with flipped charge.

## NTuple Creation

### HTopMultilepTreeAlgo.cxx	

An `EL::Algorithm` managing the `ROOT::TTree` writing.

This is the algorithm which gets instantiated and configured by the user through the `*.config` file in the `data/Tree/` folder.

Via configuration, the user can decide whether to dump or not some basic sets of branches for the event/object collections defined in the [xAH::HelpTreeBase](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/Root/HelpTreeBase.cxx) algorithm (e.g., basic kinematic variables for electrons, electron track parameters, isolation variables etc. ).

A configuration file to set the level of output in the final n-tuple is (e.g.):

```
HTopMultilepAnalysis/data/Tree/tree_HTopMultilep_DxAOD-DC14-8TeV.config
```

, specifically at the lines:

```
EventDetailStr  "pileup"

MuonDetailStr  "kinematic trackparams trackhitcont"

...
```

The available strings used to decide the sets of output branches for each "object" are defined in [xAH::HelperClasses.cxx](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/Root/HelperClasses.cxx) in the `*InfoSwitch::initialize()`methods. 

Beware that these string configurations will affect only the "basic" branches defined in the  xAH::HelpTreeBase](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/Root/HelpTreeBase.cxx) class, since these are branches that will most likely be in common between any analysis using xAH. 

At this stage, I haven't implemented such a thing for the branches defined in the `HTopMultilepTree.h` derived class, but can be easily done if needed.

The custom branches defined in HTopMultilepTree.cxx (see below) will be fully dumped instead.

### HTopMultlepTree.cxx

This is where the user defines the custom `ROOT::TTree` branches to be dumped in the n-tuple. 
They get filled by either accessing primitive attributes of the objects (e.g. `pt`, `eta`, ...) or by accessing previously applied decorations of the objects themselves (e.g., `isTight`, ... )

# Handling Systematics