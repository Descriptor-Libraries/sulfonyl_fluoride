# Library Details

## Molecule Identification
Given the limited number of commercially available aryl sulfonyl fluorides, a list of aryl thiols was generated using Reaxys search and filtering tool. These commercially available aromatic thiols were curated to remove primary and secondary alcohols, anionic sulfur salts, and thiols with high molecular weight (>600 amu). The thiol functional group was then computationally converted to a sulfonyl fluoride group that was used for conformational analysis and property collection.

## Conformational Searching & Conformer Selection

To capture the conformational flexibility of the substrates at a reasonable a computational cost, each sulfonyl fluoride was subject to a gas phase molecular mechanics conformational search using CREST (v2.12) at the GFN2-xTB level. An ensemble of conformers within 5.0 kcal/mol (21 kJ/mol) of the minimum energy were collected. 

To identify distinct and energetically minimized conformations, CREST was used to cluster all the conformers to a maximum of 5 conformations. The clustering  was executed with CREST which applied principial component analysis and k-means clustering to identify up to 5 unique conformations and the lowest energy conformer.  

## DFT Computations

All frequency calculations and geometry optimizations (Gaussian 16, rev C.01) were performed at the M062X/Def2TZVP//B3LYP-D3(BJ)/Def2SVP level of theory. Individual conformers for each sulfonyl fluoride were calculated; then global, atomic, and bond-level properties were collected for the sulfur, fluorine, two carbonyl oxygen atoms, and the C(sp2) carbon attached to the sulfonyl fluoride (labelled 'C_SF' in molecular descriptors) [Get Properties](https://github.com/SigmanGroup/Get_Properties). 

The dynamic range of properties across the conformational ensemble of a single sulfonyl fluoride was summarized by using five condensed measures for each of the properties.

| Descriptor              | Definition                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------|
| Boltz                   | Boltzmann-weighted average of a property from all the conformers in an ensemble (T = 298.15 K)  |
| max                     | highest value of a property given by any conformer in an ensemble                               |
| min                     | lowest value of a property given by any conformer in an ensemble                                |
| low_E                   | value of a property from the lowest energy conformer in the ensemble                            |
| range                   | absolute value of the difference in max - min property within the ensemble                      |

An extended explanation of the computational workflow used to build the sulfonyl fluoride library, as well as details on the collected descriptors can be found in the original publication supporting information.

## QikProp Descriptors

In addition to DFT-level molecular descriptors, the Schrödinger QikProp suite (Maestro version 14.2.118) was used to acquire additional solubility and lipophilicity descirptors. The lowest energy conformer from the CREST conformer ensemble was used for qikprop descriptor generation. Detailed descriptions of each qikprop molecular descriptor can be found in the original publication supporting information and in the QikProp User Manual [Schrödinger Release 2025-1: QikProp, Schrödinger, LLC, New York, NY, 2025] 

## Citation