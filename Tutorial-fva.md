This tutorial will go through the visualization of a nine species biogas community. 
## Model preparation ##
The metabolic models for the individual organisms were developed by [Koch et al.](https://doi.org/10.1371/journal.pcbi.1006759) The community metabolic model was generated with [PyCoMo](https://github.com/univieCUBE/PyCoMo), resulting in the SBML file [koch_com_model_9sp.xml](https://github.com/univieCUBE/ScyNet/blob/main/data/toy/koch_com_model_9sp.xml) found in the toy data folder.

Download the community metabolic model file [koch_com_model_9sp.xml](https://github.com/univieCUBE/ScyNet/blob/main/data/toy/koch_com_model_9sp.xml). Next import the model via the menu points `File -> Import -> Network from file`, and select the SBML file. Depending on your hardware, this process can take a minute or two. After the import is finished, there should be a new network collection called `koch_community_model_9_species`, containing three networks with prefix `All:`, `Base:`, and `Kinetic:`.

![scynet_koch_import](https://github.com/univieCUBE/ScyNet/assets/83495351/8908f66d-9b1f-44a6-8b9f-071526800cfe)

## Model Simplification ##
The next step is reducing the model to community members and exchange metabolites. To do so, select either the `All:` or `Kinetic:` network in the `koch_community_model_9_species` network collection and run the network simplification via `Apps -> ScyNet -> Create Simplified Community Network`. This will produce a new network collection and network, both named `ScyNet: koch_community_model_9_species`.

The resulting network is already greatly reduced, having only 36 nodes and 90 reactions.

![scynet_koch_simpl](https://github.com/univieCUBE/ScyNet/assets/83495351/69c850e1-9d83-43a6-96e3-eea0c9560467)

## Contextualization with FVA results ##
Next, we investigate what cross-feeding interactions are possible within this community. To this end, flux variability analysis (FVA) was used on the SBML model with PyCoMo. The results are stored in a three column tab-separated file called [koch_com_model_fva_9sp.csv](https://github.com/univieCUBE/ScyNet/blob/main/data/toy/koch_com_model_fva_9sp.csv).

Download the file, then run the contextualization with `Apps -> ScyNet -> Contextualize with Flux Data`, selecting `koch_com_model_fva_9sp.csv`. The resulting network will show edges that can carry flux. Edges are styled relative to the community members, either consuming metabolites (green), secreting metabolites (orange), or both (purple).

![scynet_koch_context](https://github.com/univieCUBE/ScyNet/assets/83495351/ba6b381d-68ab-4b1b-b5f1-8798358a4771)

## Cross-feeding interactions ##

The network now shows a variety of metabolites and reactions. However, if we are interested in cross-feeding interactions, it would still be difficult to see which metabolites are part of such interactions. ScyNet allows to further reduce the network to only community members and cross-fed metabolites. To do so, select `Apps -> ScyNet -> Toggle Non-Cross-Fed Metabolite Visibility` in the menu.

Next, we can arrange the remaining nodes and edges in the more evenly by running the ScyNet layout algorithm. It can be run via `Apps -> ScyNet -> Apply ScyNet Layout`.

![scynet_koch_cf](https://github.com/univieCUBE/ScyNet/assets/83495351/71ee0382-df75-4c5a-ba6d-b94b483e34e9)

