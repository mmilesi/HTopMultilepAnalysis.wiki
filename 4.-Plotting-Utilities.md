<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Plotting Utilities](#plotting-utilities)
  - [Base infrastructure](#base-infrastructure)
  - [Processes definition](#processes-definition)
  - [Main Plotting Script](#main-plotting-script)
  - [Efficiency calculator (*tag-and-probe*)](#efficiency-calculator-tp)
  - [Efficiency calculator (*likelihood*)](#efficiency-calculator-lh)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<a name="plotting-utilities"/>
# Plotting Utilities

```
HTopMultilepAnalysis/PlotUtils/
```

A set of python/C++ classes and scripts to define processes (data, signal, MC and data-driven backgrounds) and to create high quality ATLAS-style plots.

Dedicated utilites have been developed to derive real/fake efficiencies for fake background estimation directly from the histograms produced by the plotting tools.

The plotting tools heavily inherit from the pre-existing Run 1 Melbourne Framework plotting tools (developed by KG Tan), which were successfully exploited in the H &#8594; &#x3C4;&#x3C4; analysis.

To best profit from these tools, it is recommended to use **small** ntuples as input (size should be no more than few tenths of GB in total), and make sure all the relevant branches are already included in the input trees, since these tools cannot augment trees on the fly.
If you are using the HTop group ntuples, please check the following [section](Supporting-Algorithms.md) to see how to create custom mini ntuples with the HTopMultilepAnalysis framework.
It is also preferable (but not mandatory) to use **flat** branches in the input ntuples.

<a name="base-infrastructure"/>
## Base infrastructure

### BackgroundTools.py

This module defines all the classes needed to handle:

 - input datasets
 - variables to plot
 - selection cuts to be applied
 - categories (defined by a set of cuts)
 - a generic process, with operator definitions to sum, multiply etc. different process. Each process can be built from a cut and a weight.
 - a set of processes, with methods to retrieve event yields, make histograms and systematic variations.

This set of classes is not specific to any analysis, and can be used as base for other analysis-specific modules, such as the one described in the following.
Cuts can be combined using logical operators.

<a name="processes-definition"/>
## Processes definition

### Backgrounds_HTopMultilep.py

This analysis-specific module is where the user redefines some of the classes of `BackgroundTools.py`. In particular,

```python
class TTHBackgrounds(Background)
```

embeds as data-members all the relevant processes of the analysis:

```python
class Observed(Process)
class TTBarH(Process)
class TTBarZ(Process)
class FakesMM(Process)
...
```

Each of these subclasses can re-define or add cuts and event weights specific to the corresponding process, and even perform operations between subprocesses.

For instance, in:

```
class FakesTHETA(Process)
```

prompt and charge flip background processes get subtracted by retrieving the corresponding objects from the process database, providing great modularity and reducing code duplication.

**NB**: cuts already recorded in the cut database in the main script `MakePlots_HTopMultilep.py` (see next section) can be simply retrieved via name from the database itself.
Alternatively, new cuts can be defined on the fly.

<a name="main-plotting-script"/>
## Main plotting script

### MakePlots_HTopMultilep.py

This is the main script in which the user can configure:

 - input samples and metadata (sample ID, sample name...)
 - analysis selection cuts
 - weights and corrections
 - variables to be plotted

Based on the input samples, the user can set the processes to be taken into account among the ones defined in `Backgrounds_HTopMultilep.py`.
Systematics plots can also be obtained if needed.

All the cuts are defined via `ROOT::TTreeFormula` strings, and are registered to a cut database. Variables to be plotted are also defined by the input tree branch names, and registered into a database. Variable-specific cuts and weights can also be defined.

Then, analysis categories get defined by a name and a set of cuts read from the database. Finally, plots and yields are obtained for all the registered variables, for each category, and saved in various output formats.

There is a very rich set of options available to run the script. They are fully documented in the python file itself, and can be retrieved via the `--help` command.

<a name="efficiency-calculator-tp"/>
## Efficiency calculator (*tag-and-probe*)

### RateEstimator_TagAndProbeRFRateMeas.py

A simple macro which reads the output of `MakePlots_HTopMultilep.py` - namely, the histograms of the tag-and-probe selection - and calculates rates/efficiencies.
Rebinning can be done if needed.
A full set of options is available via `--help` command.

<a name="efficiency-calculator-lh"/>
## Efficiency calculator (*likelihood*)

### RealFakeEffFitter.cc

This C++ class allows real/fake efficiency measurement by building a multi-dimensional likelihood function and minimising it. It wraps the [`ROOT::TMinuit`](https://root.cern.ch/doc/master/classTMinuit.html) class to perform likelihood minimisation.

The inputs are 2-dim histograms of the pT distribution for the leading and sub-leading lepton, generated by the `MakePlots_HTopMultilep.py` script.

It is compiled in stand-alone `ROOT` using the provided `Makefile`, and then executed specifying the flavour composition of the two leptons as input parameter

```
make RealFakeEffFitter
./RealFakeEffFitter {ELEL,MUMU,OF,INCLUSIVE}
```
