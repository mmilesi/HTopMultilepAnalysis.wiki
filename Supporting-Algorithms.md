<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Supporting Algorithms](#supportingalgorithms)
  - [HTopMultilepMiniNTupMaker.cxx](#htopmultilepminintupmaker)
    + [Job options](#minintupjoboptions)
  - [MiniNTup Job Submission Scripts](#minintupjobsubscripts)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<a name="supportingalgorithms"/>
# Supporting Algorithms

<a name="htopmultilepminintupmaker"/>
## HTopMultilepMiniNTupMaker.cxx

An EventLoop algorithm to skim/slim/augment the HTop group ntuples to get manageable inputs for plotting (group ntuples can be of order ~hundreds of GBs, even just for nominal trees!).

For example, the tag and probe selection for the Matrix Method efficiency measurement is performed in this algorithm, and accessory branches for *tag* and *probe* leptons are saved for later usage (plotting).

The algorithm can be run in multiple ways by executing the appropriate steering scripts, depending on the user's needs. They are described in the following.

<a name="minintupjoboptions"/>
### Job options

#### jobOptions_HTopMultilepMiniNTupMaker.py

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
