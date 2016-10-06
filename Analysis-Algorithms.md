<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Analysis Configuration](#jobconfig)
  - [Basic setup](#setup)
  - [Compiling code](#compile)
  - [Configure and run the analysis](#runanalysis)
- [Analysis Algorithms](#analysisalgorithms)
  - [HTopMultilepEventSelection.cxx](#htopmultilepeventselection)
  - [HTopMultiepAnalysis.cxx](#htopmultilepanalysis)
  - [TruthMatchAlgo.cxx](#truthmatchalgo)
  - [HTopMultilepTreeAlgo.cxx](#htopmultileptreealgo)
  - [HTopMultilepTree.cxx](#htopmultileptree)
  - [HTopMultilepMiniNTupMaker.cxx](#htopmultilepminintupmaker)
  - [HTopMultilepNTupReprocesser.cxx](#htopmultilepntupreprocesser)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<a name="jobconfig"/>
# Analysis Configuration

<a name="setup"/>
## Basic setup

* For convenience, create a soft link to the `HTopMultilepAnalysis/scripts/` directory first:

```
ln -s HTopMultilepAnalysis/scripts .
```

   * If you wish to run on the Grid, or using FAX, remember to source the following scripts first:

```
source scripts/setupForFAX.sh
source scripts/setupForGrid.sh
```

* Setup the release:

```
rcSetup Base(Top),X.Y.Z
```

   * Checkout requested special tags of ASG packages (**una tantum**):

Sometimes in order to get `xAODAnaHelpers` working you need to manually checkout some ASG packages (and/or apply some svn patches to the packages in the ASG release).
By executing a handy python helper (remembering to give as command argument also the number identifier of the ASG release of your choice), and you'll automatically have all the recommended package tags:

```
python xAODAnaHelpers/scripts/checkoutASGtags.py X.Y.Z
```

This has to be done only for the first time you set up a given ASG release! Remember to execute it every time you update the release though.

<a name="compile"/>
## Compile code

* (After any special setup), set the environment for the ASG packages (NB: this needs to be done every time you log into a new session after setting up the release):

```
rc find packages
```

* Then compile:

```
rc compile
```

   * If you have changed ASG release, or added new algorithms to your package, cleanup RootCore before executing the two commands above:

```
rc clean
rc clean_dep
```

<a name="runanalysis"/>
## Configure and run the analysis

Let's look more in detail at the content of the `scripts/` folder.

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

<a name="htopmultilepminintupmaker"/>
## HTopMultilepMiniNTupMaker.cxx

See [section](Supporting-Algorithms.md).

<a name="htopmultilepntupreprocesser"/>
## HTopMultilepNTupReprocesser.cxx

See [section](Supporting-Algorithms.md).
