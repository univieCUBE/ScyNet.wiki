### Layout and Styling ###
ScyNet offers several options for changing the network layout, all of which can be found under `Apps -> ScyNet`. To run them, a network created by ScyNet needs to be selected first.
 - [Contextualize with Flux Data](https://github.com/univieCUBE/ScyNet/wiki/styling#contextualize-with-flux-data)
 - [Apply ScyNet Layout](https://github.com/univieCUBE/ScyNet/wiki/styling#Apply-ScyNet-Layout)
 - [Toggle Non-Cross-Fed Metabolite Visibility](https://github.com/univieCUBE/ScyNet/wiki/styling#Toggle-Non-Cross-Fed-Metabolite-Visibility)
 - [Toggle Edge Width Relative to Flux](https://github.com/univieCUBE/ScyNet/wiki/styling#Toggle-Edge-Width-Relative-to-Flux) Sets edge widths relative to the corresponding flux values. Running this again will set all edge widths to the default width. Only works if flux data is available.
 - [Toggle Zero Flux Edge Visibility](https://github.com/univieCUBE/ScyNet/wiki/styling#Toggle-Zero-Flux-Edge-Visibility) Hides all edges with a flux value of 0. If all edges with 0 flux are hidden, it reveals them instead. Only works if flux data is available.

## Contextualize with Flux Data ##


## Apply ScyNet Layout ##
Places all nodes into concentric circles based on node type and connection to community member nodes. This layout is automatically applied when creating a simplified community network.
## Toggle Non-Cross-Fed Metabolite Visibility ## 
Hides all metabolite nodes that are not cross-fed. If all non-cross-fed metabolite nodes are hidden, it reveals them instead. Only works if flux data is available.
## Toggle Edge Width Relative to Flux ## 
Sets edge widths relative to the corresponding flux values. Running this again will set all edge widths to the default width. Only works if flux data is available.
## Toggle Zero Flux Edge Visibility ##
Hides all edges with a flux value of 0. If all edges with 0 flux are hidden, it reveals them instead. Only works if flux data is available.