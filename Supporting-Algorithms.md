<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Supporting Algorithms (Fake Backgrounds)](#supportingalgorithms)
  - [HTopMultilepMiniNTupMaker.cxx](#htopmultilepminintupmaker)
    + [Job options](#minintupjoboptions)
    + [MiniNTup Job Submission Scripts](#minintupjobsubscripts)
  - [HTopMultilepNTupReprocesser.cxx](#htopmultilepntupreprocesser)
    + [Job options](#ntupreprocesserjoboptions)
    + [NTup Reprocesser Job Submission Scripts](#ntupreprocesserjobsubscripts)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<a name="supportingalgorithms"/>
# Supporting Algorithms (Fake Backgrounds)

A set of algorithms mostly devoted to speeding up the fake background estimation.

<a name="htopmultilepminintupmaker"/>
## HTopMultilepMiniNTupMaker.cxx

An EventLoop algorithm to skim/slim/augment the HTop group ntuples to get manageable inputs for plotting (group ntuples can be of order ~hundreds of GBs, even just for nominal trees!).

For example, the tag and probe selection for the Matrix Method efficiency measurement is performed in this algorithm, and accessory branches for *tag* and *probe* leptons are saved for later usage (plotting).

The algorithm can be run in multiple ways by executing the appropriate steering scripts, depending on the user needs. They are described in the following.

<a name="minintupjoboptions"/>
### Job options

#### jobOptions_HTopMultilepMiniNTupMaker.py

This script allows configuration of the `HTopMultilepMiniNTupMaker` algorithm.

Here the user can set the input branches that will be copied over to the output Mini NTuple, or that simply need to be activated for the algorithm usage.
Any new branches needed to augment the output tree information must be defined in the `HTopMultilepMiniNTupMaker.h` header file, and set in `EL::initialize()`.
If `m_useAlgSelect=true` is set, the user can define skimming cuts directly here using the `AlgSelect` algorithm utility, similarly as one would do with a `TTreeFormula`. Alternatively, any skimming cut can be defined internally to the algorithm in `EL::execute()`.

<a name="minintupjobsubscripts"/>
### MiniNTup Job Submission Scripts

NB: the output of any MiniNTup job will be a mini tree with the cross-section weight applied (rerievable later on via `tree->GetWeight()`). The metadata on the cross-section, k-factor etc. are read from `.xml` files that need to be stored in the following location:

```
HTopMultilepAnalysis/PlotUtils/Files/
```

It's up to the user to maintain those files (I copy the values from the Group NTuple xml files:[1](https://svnweb.cern.ch/trac/atlasphys-hsg8/browser/Physics/Higgs/HSG8/AnalysisCode/multileptons/xAOD/ttHMultiAna/trunk/util/Xsection13TeV_tth_bkg_v1.txt), [2](https://svnweb.cern.ch/trac/atlasphys-hsg8/browser/Physics/Higgs/HSG8/AnalysisCode/multileptons/xAOD/ttHMultiAna/trunk/util/Xsection13TeV_tth_sig_v1.txt)).

#### submit-local-HTopMultilepMiniNTupMaker.py

Execute this script to run the mini ntuple maker interactively on each sample at a time. This is mainly useful for testing purposes.

#### submit-multiCore-HTopMultilepMiniNTupMaker.py

Execute this script to run the mini ntuple maker interactively, but spawning multiple jobs on N cores of your machine using the `Pool` class of the python `multiprocessing` package (see [docs](https://docs.python.org/2/library/multiprocessing.html)). This can considerably speed up the process. At the moment, the configuration of the jobs must be done by directly modifying the script (will be made fully configurable from command line soon).
Command-line options are available through `--help`.

#### submit-PBS-HTopMultilepMiniNTupMaker.py

Execute this script to run the mini ntuple maker on the PBS batch system nodes.
Each sample to be skimmed (identified by its DSID number) will correspond to one job sent to a PBS node.
At the moment, part of the configuration of the jobs must be done by directly modifying the script (will be made configurable by command line soon).
Some other options are available instead as command-line arguments (use the `--help` option to see what's currently available).

By executing the script:

```
python scripts/submit-PBS-HTopMultilepMiniNTupMaker.py
```

, the output mini ntuples will be automatically moved to the final directory of interest, and will be reweighted by the X-sec weight (this will be taken care by the helper script `weightTrees-PBS.py`). There's no need to setup an ASG release first.

#### submit-grid-HTopMultilepMiniNTupMaker.py

Execute this script to run the mini ntuple maker on the grid, using the group framework output grid datasets as input to the job. This way of making mini ntuples is currently **not** recommended.

<a name="htopmultilepntupreprocesser"/>
## HTopMultilepNTupReprocesser.cxx

An EventLoop algorithm to *augment* existing trees with weights for fake background estimation, starting from various inputs:

 - Charge flip 2-dim rates (measured at the Z peak from a likelihood fit)
 - Real/fake lepton efficiencies (measured via tag-and-probe or likelihood fit)

Alternatively, the same algorithm can be used to *update* an existing weight branch with new values (from new inputs).

The output trees can be eventually used to create final plots with the main plotting script `MakePlots_HTopMultilep.py`.

Such algorithm is particularly handy as it can quickly re-create single trees on the fly if the inputs have changed, without having to reproduce ntuples from scratch. In fact, it is meant to be
used taking the mini ntuples created with `HTopMultilepMiniNTupMaker` as input.

### QMisID weight

The 2-dim charge flip rates are read from input ROOT files, and the input (data) tree is then augmented/updated with the per-event QMisID weight, with systematics.
The weight is saved in the ntuple as a 3 `float` branhces:

  - `QMisIDWeight` : nominal weight
  - `QMisIDWeight_up` : weight with all-leptons-UP variations of the rates (normalised to the nominal)
  - `QMisIDWeight_dn` : weight with all-leptons-DOWN variation of the rates normalised to the nominal)

Default values for the weights are `{1.0,1.0,1.0}` so that non-relevant events get unaffected by the weight, if applied.

This weight can be eventually used in the plotting utilities to reweight OS data events and get the final charge flip background estimate.

The weight should be applied as follows:

```
physics->Draw("myVar","QMisIDWeight * (mySelection)")
```

for the nominal case, and

```
physics->Draw("myVar","QMisIDWeight * QMisIDWeight_up * (mySelection)")
...

```

for the various systematics.

### Matrix-Method weight

The 1-dim real/fake lepton efficiencies (can use different parametrisations depending on configuration) are read from 
input ROOT files, and the input (data) tree is then augmented/updated with the per-event Matrix Method weight for all the dilepton sidebands (TT,...), for both OS and SS events.

The weight is saved in the ntuple as 5 `float` branches, where:

  - `MMWeight` : nominal weight
  - `MMWeight_r_up` : weight with all-leptons-UP variation of the REAL efficiencies (normalised to the nominal)
  - `MMWeight_r_dn` : weight with all-leptons-DOWN variation of the REAL efficiencies (normalised to the nominal)
  - `MMWeight_f_up` : weight with all-leptons-UP variation of the FAKE efficiencies (normalised to the nominal)
  - `MMWeight_f_dn` : weight with all-leptons-DOWN variation of the FAKE efficiencies (normalised to the nominal)

Default values for the weights are `{1.0,1.0,1.0,1.0,1.0}` so that non-relevant events get unaffected by the weight, if applied.

The weight should be applied as follows:

```
physics->Draw("myVar","MMWeight * (mySelection)")
```

for the nominal case, and

```
physics->Draw("myVar","MMWeight * MMWeight_r_up * (mySelection)")
...

```

for the various systematics.

<a name="ntupreprocesserjoboptions"/>
### Job options

#### jobOptions_HTopMultilepNTupReprocesser.py

This script allows configuration of the `HTopMultilepNTupReprocesser` algorithm.

Here the user can set which weight should be added/updated (`{QMisID,MM}`), and set the path and filenames for the inputs.
Other job options that can be set are:

   - `m_useTAntiTRates` : set this to `True` if the input QMisID rates for anti-tight electrons have been measured in a mixed tight-anti-tight region.
   - `m_doMMClosure` : set this to `True` if running the closure test.
   - `m_m_useTrigMatchingInfo` : set this to `True` if different rates need to be read depending on whether a lepton is trigger matched or not. **NB**: this options requires to have the `m_RRFR_YES_TM_dir`, `m_RRFR_NO_TM_dir` paths to the exclusive rates set.
   - `m_useEtaParametrisation` : set this to `True` if r/f efficiencies have been binned also in eta.Default is pT-only.
   
<a name="ntupreprocesserjobsubscripts"/>
### NTupReprocesser Job Submission Scripts

#### submit-local-HTopMultilepNTupReprocesser.py

Execute this script to run the ntuple reprocesser interactively. Since no more than one or few trees at a time (data, ttbar) will ever need reprocessing, launching the job interactively is ok.
Command-line options are available through `--help`.
The script will recreate a new base directory with the same subdirectory structure as the input.
