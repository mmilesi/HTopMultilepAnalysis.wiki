<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
  - [Current recommended tags](#currentrecommendedtags)
  - [Installing](#installing)
  - [Setting up ](#settingup)
  - [Running the analysis](#runningtheanalysis)
- [Analysis Algorithms](#analysisalgorithms)
  - [HTopMultilepEventSelection.cxx](#htopmultilepeventselection)
  - [HTopMultiepAnalysis.cxx](#htopmultilepanalysis)
  - [TruthMatchAlgo.cxx](#truthmatchalgo)
  - [HTopMultilepTreeAlgo.cxx](#htopmultileptreealgo)
  - [HTopMultilepTree.cxx](#htopmultileptree)
- [Support Algorithms](#supportalgorithms)
  - [HTopMultilepMiniNTupMaker.cxx](#htopmultilepminintupmaker)
    -[Job options](#minintupjoboptions)
  - [MiniNTup Job Submission Scripts](#minintupjobsubscripts)
- [Plotting Utilities](#plotutils)


<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<a name="introduction"/>
# Introduction

Welcome to the HTopMultilepAnalysis wiki!

This is a RootCore package to be used alongside [xAODAnaHelpers](https://github.com/UCATLAS/xAODAnaHelpers) for the ATLAS Run2 ttH to multileptons analysis.
It works by setting up an appropriate [ASG Base](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/AnalysisBase) release.

<a name="currentrecommendedtags"/>
## Current recommended tags

Make sure you download **both** packages and setup the correct ASG release!

Package name | Tag | ASG Release
------------ | ---------- | ----------
xAODAnaHelpers | HTopMultilep-00-02-00 | 2.4.15
HTopMultilepAnalysis | 00-01-30 | 2.4.15

<a name="installing"/>
## Installing

In order to be up and running, you need first to check out some suitable tag of both HTopMultilepAnalysis and xAODAnaHelpers.
Both packages are maintained in Git now and take also advantage of the very nice features of the GitHub web interface. However, **upon request** we can still release tags also on SVN at CERN for non-Git-acquainted users.

### Tags in Git

NB: in Git, you can’t really check out a tag, since they can’t be moved around. If you want to put a version of your repository in your working directory that looks like a specific tag, you can create a new branch at a specific tag with `git checkout -b [branchname] [tagname]` (see [here](https://git-scm.com/book/en/v2/Git-Basics-Tagging) for more info)

### For Git users

* checkout xAH:

```
git clone git@github.com:UCATLAS/xAODAnaHelpers.git xAODAnaHelpers
cd xAODAnaHelpers
git checkout -b  myxAHTagLocalName XX-YY-ZZ
```

, where `myxAHTagLocalName` is a name of your choice for the local branch that points to the chosen tag.


* checkout HTopMultilepAnalysis:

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
* checkout HTopMultilepAnalysis:
```
svn co svn+ssh://svn.cern.ch/reps/atlasphys-hsg8/Physics/Higgs/HSG8/AnalysisCode/multileptons/xAOD/HTopMultilepAnalysis/tags/HTopMultilepAnalysis-XX-YY-ZZ  HTopMultilepAnalysis
```

<a name="settingup"/>
## Setting up

* Setup the release:

```
rcSetup Base,X.Y.Z
```

* Checkout requested special tags of ASG packages (**una tantum**):

Sometimes in order to get `xAODAnaHelpers` work you need to manually checkout some ASG packages (and/or apply some svn patches to the packages in the ASG release).
By executing a handy python helper (remembering to give as command argument also the number identifier of the ASG release of your choice), and you'll automatically have all the recommended package tags:

```
python xAODAnaHelpers/scripts/checkoutASGtags.py X.Y.Z
```

This has to be done only for the first time you set up a given ASG release! Remember to execute it every time you update the release though.

* Compile with RootCore:

This needs to be done every time you log into a new session and setup the release:

```
rc find packages
rc compile
```

If you have changed ASG release, or added new algorithms to your package, cleanup RootCore before executing the two commands above:

```
rc clean
rc clean_dep
```

<a name="runningtheanalysis"/>
## Running the analysis

It's now time to run! For convenience, let's create a soft link to the `HTopMultilepAnalysis/scripts/` directory first:

```
ln -s HTopMultilepAnalysis/scripts .
```

Let's look at the content of the `scripts/` folder.

 * Configuration scripts

```
HTopMultilep_config.py
jobOptions_HTopMultilep.py
```

In `HTopMultilep_config.py` the user configures the analysis algorithms by means of python dictionaries setting the values for the algo's options. In `jobOptions_HTopMultilep.py`, the order of call of the algorithms is set and the configuration is read.

**NB:**

**1. Do not trust the configuration in `scripts/HTopMultilep_config.py` files blindly, not even for tags! That is, always check that the configuration for the algorithms is really the one you want.**

**2. Also, make sure that the order of the algorithm calls in `scripts/jobOptions_HTopMultilep.py` reflects what you wish to do.**

 * Execution scripts

```
submit-FAX-HTopMultilep.sh
submit-grid-HTopMultilep.sh
submit-local-HTopMultilep.sh
```

These bash scripts contain just the command sequence that is used to run the job steering macro `xAH_run.py` on various drivers (local, grid, FAX).
Soon they will be converted to handier python scripts...

For instance, to submit a local job for the main HTopMultilepAnalyis, simply modify the parameters into `submit-local-HTopMultilep.sh` (should be pretty straightforward to figure out how :wink: ) and source the script:

```
source scripts/submit-local-HTopMultilep.sh
```

A large number of options is available for `xAH_run.py`. Just type:

```
xAH_run.py --help
```

or look up into the [xAH docs](https://xaodanahelpers.readthedocs.org/en/latest/UsingUs.html)


 * Setup scripts

```
setupForFAX.sh
setupForGrid.sh
```

A few helper scripts which need to be sourced whether you wish to run on the Grid, or using FAX. Remember to source these scripts first, and only **after** doing this, setup the ASG release and compile (see instructions above).

<a name="analysisalgorithms"/>
# Analysis Algorithms

Let's now have a look at what the main parts of the analysis code do.

<a name="htopmultilepeventselection"/>
## HTopMultilepEventSelector.cxx

An algorithm that applies an event selection based on object counting.
At the moment, the user can apply a cut based on:

 * minimum/maximum number of *leptons* (muons + electrons)
 * minimum/maximum number of *b-jets* (BTagging can be configured)
 * minimum/maximum number of jets (inclusive LF+HF)

**NB**: In this algorithm, muons and electrons are combined into a "leptons" `xAOD` container, which is then used by all the algorithms downstream. Thus, the inclusion of this algorithm is **mandatory**.

<a name="htopmultilepanalysis"/>
## HTopMultilepAnalysis.cxx

The main HTop analysis algorithm.

It retrieves objects manipulated by the algorithms upstream, and applies analysis-specific event/object categorisation.

The main methods of this class are:

* `HTopMultilepAnalysis::addChannelDecorations()`

A method used to decorate event and lepton objects with specific attributes used afterwards for category definitions.
These custom attributes are also crucial for the subsequent calculation of the MM weights.

* `HTopMultilepAnalysis::fakeWeightCalculator()`

A method that calculates the Matrix Method/Fake Factor weights for the fake lepton background estimation. Rates are read from an external ROOT file.

* `HTopMultilepAnalysis::defineTagAndProbeRFRateVars()`

Definition of tag and probe leptons used to measure real/fake efficiencies for background estimation.

* `HTopMultilepAnalysis::QMisIDWeightCalculator()`

A method that calculates the weights for data-driven charge flip background estimation. Rates are read from an external ROOT file.

* `HTopMultilepAnalysis::computeEventLepTrigSF()`

Compute the event weight for lepton trigger scale factors, starting from the per-object weights.

* `HTopMultilepAnalysis::computeEventLepSF()`

Compute the event weight for lepton reconstruction, ID, isolation... SFs, starting from the per-object weights.

<a name="truthmatchalgo"/>
## TruthMatchAlgo.cxx

An algorithm that applies truth matching to the reconstructed objects, and decorates them with info about the truth type and origin, as well as info for charge flip leptons.

The main methods of this class are:

* `TruthMatchAlgo::applyTruthMatchingMuon()`

* `TruthMatchAlgo::applyTruthMatchingElectron()`

In these methods we take advantage of the already stored info on the `xAOD::Electron` objects ( i.e., truthType and truthOrigin of the truth particle that has been found matching this electron at reconstruction level ).
To retrieve the same information for the `xAOD::Muon` objects, we either need to pass through the "MuonTruthParticles" `xAOD::TruthParticleContainer` or do a track matching, depending on whether the muon has an ID track or not.

The method:

* `TruthMatchAlgo::checkChargeFlip()`

gets automatically called in the above functions. It finds the primitive (i.e., non-secondary) truth ancestor of the *truth* electron/muon that matches the *reconstructed* electron/muon under question, and if the ancestor is an electron/muon, it compares its charge to the one of the reconstructed particle to assess whether the latter has been reconstructed with flipped charge.

<a name="htopmultileptreealgo"/>
## HTopMultilepTreeAlgo.cxx

An `EL::Algorithm` managing the output tree writing.

Via job options configuration, the user can decide whether to dump or not some basic sets of branches for the event/object collections defined in the [xAH::HelpTreeBase](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/Root/HelpTreeBase.cxx) algorithm (e.g., basic kinematic variables for electrons, electron track parameters, isolation variables etc. ).

The available strings used to decide the sets of output branches for each "object" are defined in [xAH::HelperClasses.cxx](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/Root/HelperClasses.cxx) in the `*InfoSwitch::initialize()`methods.

Beware that these string configurations will affect only the "basic" branches defined in the [xAH::HelpTreeBase](https://github.com/UCATLAS/xAODAnaHelpers/blob/master/Root/HelpTreeBase.cxx) class, since these are branches that will most likely be in common between any analysis using xAH.

At this stage, I haven't implemented such a thing for the branches defined in the `HTopMultilepTree.h` derived class, but can be easily done if needed.

The custom branches defined in HTopMultilepTree.cxx (see below) will be fully dumped instead.

<a name="htopmultileptree"/>
## HTopMultlepTree.cxx

This is where the user defines the custom `ROOT::TTree` branches to be dumped in the n-tuple.
They get filled by either accessing primitive attributes of the objects (e.g. `pt`, `eta`, ...) or by accessing previously applied decorations of the objects themselves (e.g., `isTight`, ... ).
N.B: this class is **not** an `EL::Algorithm`!

<a name="supportalgorithms"/>
# Support Algorithms

<a name="htopmultilepminintupmaker"/>
## HTopMultilepMiniNTupMaker.cxx

An EventLoop algorithm to skim/slim/augment the HTop group ntuples to get manageable inputs for plotting (group ntuples can be of order ~hundreds of GBs, even just for nominal trees!).
The algorithm can be run in multiple ways by executing the appropriate steering scripts, depending on the user's needs. They are described in the following.

<a name="minintupjoboptions"/>
### jobOptions_HTopMultilepMiniNTupMaker.py

This script allows configuration of the `HTopMultilepMiniNTupMaker` algorithm.

Here the user can set the input branches that will be copied over to the output Mini NTuple, or that simply need to be activated for the algorithm usage.
Any new branches needed to augment the output tree information must be defined in the `HTopMultilepMiniNTupMaker.h` header file, and set in `EL::initialize()`.
If `m_useAlgSelect=true` is set, the user can define skimming cuts directly here using the `AlgSelect` algorithm utility, similarly as one would do with a `TTreeFormula`. Alternatively, any skimming cut can be defined internally to the algorithm in `EL::execute()`.

<a name="minintupjobsubscripts"/>
## MiniNTup Job Submission Scripts

NB: the output of any MiniNTup job will be a mini tree with the cross-section weight applied (rerievable later on via `tree->GetWeight()`). The metadata on the cross-section, k-factor etc. are read from `.xml` files that need to be stored in the following location:

```
HTopMultilepAnalysis/PlotUtils/Files/
```

It's up to the user to maintain those files (I copy the values from the Group NTuple xml files:[1](https://svnweb.cern.ch/trac/atlasphys-hsg8/browser/Physics/Higgs/HSG8/AnalysisCode/multileptons/xAOD/ttHMultiAna/trunk/util/Xsection13TeV_tth_bkg_v1.txt), [2](https://svnweb.cern.ch/trac/atlasphys-hsg8/browser/Physics/Higgs/HSG8/AnalysisCode/multileptons/xAOD/ttHMultiAna/trunk/util/Xsection13TeV_tth_sig_v1.txt)).

### submit-local-HTopMultilepMiniNTupMaker.py

Execute this script to run the mini ntuple maker interactively on each sample at a time. This is mainly useful for testing purposes.

### submit-multiCore-HTopMultilepMiniNTupMaker.py

Execute this script to run the mini ntuple maker interactively, but spawning multiple jobs on N cores of your machine using the `Pool` class of the python `multiprocessing` package (see [docs](https://docs.python.org/2/library/multiprocessing.html)). This can considerably speed up the process. At the moment, the configuration of the jobs must be done by directly modifying the script (will be made fully configurable from command line soon).

### submit-PBS-HTopMultilepMiniNTupMaker.py

Execute this script to run the mini ntuple maker on the PBS batch system nodes.
Each sample to be skimmed (identified by its DSID number) will correspond to one job sent to a PBS node.
At the moment, part of the configuration of the jobs must be done by directly modifying the script (will be made configurable by command line soon).
Some other options are available instead as command-line arguments (use the `--help` option to see what's currently available).

By executing the script:

```
python scripts/submit-PBS-HTopMultilepMiniNTupMaker.py
```

, the output mini ntuples will be automatically moved to the final directory of interest, and will be reweighted by the X-sec weight (this will be taken care by the helper script `weightTrees-PBS.py`). There's no need to setup an ASG release first.

### submit-grid-HTopMultilepMiniNTupMaker.py

Execute this script to run the mini ntuple maker on the grid, using the group framework output grid datasets as input to the job. This way of making mini ntuples is currently **not** recommended.

<a name="plotutils"/>
# Plotting Utilities
