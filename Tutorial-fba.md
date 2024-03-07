This tutorial will go through the visualization of a community of 3 gut microbes. 
## Model preparation ##
The metabolic models for the individual organisms are part of the [AGORA collection](https://doi.org/10.1038/nbt.3703). The community metabolic model was generated with [PyCoMo](https://github.com/univieCUBE/PyCoMo), resulting in the SBML file [agora_gut_com_model_3sp.xml](https://github.com/univieCUBE/ScyNet/blob/main/data/toy/agora_gut_com_model_3sp.xml) found in the toy data folder.

Download the community metabolic model file [agora_gut_com_model_3sp.xml](https://github.com/univieCUBE/ScyNet/blob/main/data/toy/agora_gut_com_model_3sp.xml). Next import the model via the menu points `File -> Import -> Network from file`, and select the SBML file. Depending on your hardware, this process can take a minute or two. After the import is finished, there should be a new network collection called `agora_gut_com_model_3sp`, containing three networks with prefix `All:`, `Base:`, and `Kinetic:`.

![scynet_agora_import](https://github.com/univieCUBE/ScyNet/assets/83495351/850011c4-e6d2-4f8e-8e42-beb8d36e99e5)

## Model Simplification ##
The next step is reducing the model to community members and exchange metabolites. To do so, select either the `All:` or `Kinetic:` network in the `agora_gut_com_model_3sp` network collection and run the network simplification via `Apps -> ScyNet -> Create Simplified Community Network`. This will produce a new network collection and network, both named `ScyNet: agora_gut_com_model_3sp`.

While the reduced network still has many nodes and connections, it is already less than 10% of the original models' size.

![scynet_agora_simpl](https://github.com/univieCUBE/ScyNet/assets/83495351/88290d21-b652-43fa-a5b8-531cddb8ede8)

## Contextualization with FBA results ##
Next, we investigate what cross-feeding interactions are realised within this community when maximizing growth-rate. To this end, flux balance analysis (FBA) was used on the SBML model with PyCoMo (at equal abundance of the three community members). The results are stored in a two column tab-separated file called [agora_gut_com_model_3sp_fba.csv](https://github.com/univieCUBE/ScyNet/blob/main/data/toy/agora_gut_com_model_3sp_fba.csv).

Download the file, then run the contextualization with `Apps -> ScyNet -> Contextualize with Flux Data`, selecting `agora_gut_com_model_3sp_fba.csv`. The resulting network will show edges that can carry flux. Edges are styled relative to the community members, either consuming metabolites (green), or secreting metabolites (orange).

![scynet_agora_context](https://github.com/univieCUBE/ScyNet/assets/83495351/f789baa6-8b19-48dd-be09-8832933c1ade)

## Visualize flux values ##
While all of the edges now show active reactions, it is not visible how much flux they carry. The flux can be visualized via the edge width, by running `Apps -> ScyNet -> Toggle Edge Width Relative to Flux`.

This reveals that the majority of reactions carry low flux. While high flux does not always mean high importance to the model or the community, it can be a good starting point for investigation.

![scynet_agora_context_edge_width](https://github.com/univieCUBE/ScyNet/assets/83495351/0d1e6d05-1424-41c0-a6bf-85a9348aeef4)

## Show inactive reactions ##
Next, we reveal the edges of inactive reactions again. That way, we can get a feel for the amount of active and inactive reactions in this FBA solution. This is done by running `Apps -> ScyNet -> Toggle Zero Flux Edge Visibility`.

Now the inactive reactions and metabolites are revealed, but placed all over the network. To tidy up the network, run the ScyNet layout algorithm via `Apps -> ScyNet -> Apply ScyNet Layout`.

![scynet_agora_context_0flux_edge_width](https://github.com/univieCUBE/ScyNet/assets/83495351/41ae63a3-79f3-4936-b3ee-e04f1898ff60)

## Cross-feeding interactions ##

Lastly, we want to have a look at cross-feeding interactions. ScyNet allows to reduce the network to only community members and cross-fed metabolites. To do so, select `Apps -> ScyNet -> Toggle Non-Cross-Fed Metabolite Visibility` in the menu.

Again, we can arrange the remaining nodes and edges more evenly by running the ScyNet layout algorithm (`Apps -> ScyNet -> Apply ScyNet Layout`).

Despite the size of the genome-scale metabolic model, this FBA solution includes only cross-feeding of H+ and butyrate.

![scynet_agora_context_cf_edge_width](https://github.com/univieCUBE/ScyNet/assets/83495351/ae4fdd1f-222a-4d7e-8084-0737218277c0)


