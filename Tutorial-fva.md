This tutorial will go through the visualization of a nine species biogas community. 
## Model preparation ##
The metabolic models for the individual organisms were developed by [Koch et al.](https://doi.org/10.1371/journal.pcbi.1006759) The community metabolic model was generated with [PyCoMo](https://github.com/univieCUBE/PyCoMo), resulting in the SBML file [koch_com_model_9sp.xml](https://github.com/univieCUBE/ScyNet/blob/main/data/toy/koch_com_model_9sp.xml) found in the toy data folder.

Download the community metabolic model file [koch_com_model.xml](https://github.com/univieCUBE/ScyNet/blob/main/data/toy/koch_com_model.xml). Next import the model via the menu points `File -> Import -> Network from file`, and select the SBML file. Depending on your hardware, this process can take a minute or two. After the import is finished, there should be a new network collection called `koch_community_model`, containing three networks with prefix `All:`, `Base:`, and `Kinetic:`.

## Model Simplification ##
The next step is reducing the model to community members and exchange metabolites. To do so, select either the `All:` or `Kinetic:` network in the `koch_community_model` network collection and run the network simplification via `Apps -> ScyNet -> Create Simplified Community Network`. This will produce a new network collection and network, both named `ScyNet: koch_community_model`.

The resulting network is already greatly reduced, having only 16 nodes and 23 reactions.

## Contextualization with FVA results ##

