<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Fake background weight calculation](#fake-background-weight-calculation)
  * [QMisID](#qmisid)
  * [Fakes (Matrix Method)](#fakes--matrix-method-)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<a name="fake-background-weight-calculation"/>
# Fake background weight calculation

A set of C++ ROOT stand-alone macros to decorate existing trees with weights for fake background estimation, starting from various inputs:

 - Charge flip 2-dim rates (measured at the Z peak from a likelihood fit)
 - Real/fake lepton efficiencies (measured via tag-and-probe or likelihood fit)

The output trees can be eventually used to create final plots with the main plotting script `MakePlots_HtopMultilep.py`.

These macros are particularly handy as they can quickly re-create single trees on the fly if the inputs have changed, without having to reproduce ntuples from scratch.

They are stored in:

```
HTopMultilepAnalysis/PlotUtils/Scripts/
```

<a name="qmisid"/>
## QMisID

### modifyttree_QMisID.cxx

This macro reads in the 2-dim charge flip rates, and augment/update the input (data) tree with the event QMisID weight, with systematics.
The weight is saved in the ntuple as a 3-component `std::vector<float>`, where the different components are:

  - [0]-th : nominal weight
  - [1]-th : weight with all-leptons-UP variations of the rates
  - [2]-th : weight with all-leptons-DOWN variation of the rates

Default values for the vector are `{1.0,1.0,1.0}`.

This weight can be eventually used in the plotting utilities to reweight OS data events and get the final charge flip background estimate.

### run_modifytree_QMisID.py

A python script to compile and execute the macro. Here the user needs to set the inputs.
Several options are also available (will be made available at command line soon).

<a name="fakes--matrix-method-"/>
## Fakes (Matrix Method)

### modifyttree_MM.cxx

This macro reads in the real/fake lepton efficiencies (can use different parametrisations depending on configuration) and computes the Matrix Method event weight for all the 2-lep sidebands, for both OS and SS events.

The weight is saved in the ntuple as a 5-component `std::vector<double>`, where the different components are:

  - [0]-th : nominal weight
  - [1]-th : weight with all-leptons-UP variation of the REAL efficiencies
  - [2]-th : weight with all-leptons-DOWN variation of the REAL efficiencies
  - [3]-th : weight with all-leptons-UP variation of the FAKE efficiencies
  - [4]-th : weight with all-leptons-DOWN variation of the FAKE efficiencies

Default values for the vector are `{1.0,1.0,1.0,1.0,1.0}`.

### run_modifytree_MM.py

A python script to compile and execute the macro. Here the user needs to set the inputs.
Several options are also available (will be made available at command line soon).
