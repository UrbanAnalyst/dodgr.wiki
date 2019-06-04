As of v0.1.4, [`dodgr`](https://atfutures.github.io/dodgr) executes a number of steps as background processes and caches the results. This is intended to provide an easier and more intuitive user interface. This page documents the caching process, and can be used to determine how to access the results of any of these intermediate processes, in case these are needed. Caching is primarily designed to be applied to street networks, and is triggered by the [`weight_streetnet`](https://atfutures.github.io/dodgr/reference/weight_streetnet.html) function. Other (non-street network) graphs will also trigger caching upon calling [`dodgr_contract_graph()`](https://atfutures.github.io/dodgr/reference/dodgr_contract_graph.html) or [`dodgr_vertices()`](https://atfutures.github.io/dodgr/reference/dodgr_vertices.html).

## Caching on calling `weight_streetnet`

The [`weight_streetnet()`](https://atfutures.github.io/dodgr/reference/weight_streetnet.html) function converts spatial data in either [`sf`](https://cran.r-project.org/package=sf) or [`sc`](https://github.com/hypertidy/sc) format (generally extracted via the corresponding `dodgr` functions [`dodgr_streetnet`](https://atfutures.github.io/dodgr/reference/dodgr_streetnet.html) and [`dodgr_streetnet_sc`](https://atfutures.github.io/dodgr/reference/dodgr_streetnet_sc.html)) into an equivalent [`dodgr`](https://atfutures.github.io/dodgr) representation. Prior to finishing and returning the object, `graph`, this function delegates the following pre-processing steps to a background task (as specified in the [`R/utils.R`](https://github.com/ATFutures/dodgr/blob/master/R/utils.R) function `cache_graph`), with results cached to enable near-instant recall when desired. All objects are stored in the `tempdir()` of the active session, and named with unique [hashes](https://cran.r-project.org/package=digest) generated from the columns of edge IDs of the full or contracted graphs.

These hashes are constructed to enable any call using the contracted version of a full graph to retrieve the cached version, rather than re-contracting the graph; and analogously to enable any call to "uncontract" a contracted graph (via [`dodgr_uncontract_graph`](https://atfutures.github.io/dodgr/reference/dodgr_uncontract_graph.html)) to simply recall the original, full graph rather than re-calculate the uncontraction. A full (non-contracted) graph has a single hash generated directly from the column of edge IDs, and stored as `attr (graph, "hash")`. Any row-wise modifications to the graph will therefore change this hash, and prompt re-calculation of any derived and cached graph properties such as vertices or contracted versions. (See below for how to clear the cache and force re-calculation of cached versions.)

Calls to [`weight_streetnet`](https://atfutures.github.io/dodgr/reference/weight_streetnet.html) prompt calculation and caching of several derived objects, named with one of three hash values:

1. The primary graph hash, `"hash"`, derived from the column of edge IDs (referred to as `graph$edge_id`, although any other equivalent and unambiguous name may also be used);
2. The hash corresponding to the call to [`dodgr_contract_graph`](https://atfutures.github.io/dodgr/reference/dodgr_contract_graph.html), which takes the two primary arguments of the graph itself, and any extra vertices (`verts`) to be included in the contraction version. This hash is therefore calculated from `list (graph$edge_id, verts)`, where the default is `verts = NULL`; and
3. A third hash calculated directly from the column of edge IDs of the contracted graph, and referred to as `"hashe"`.

These three hashes are stored as correspondingly named attributes of a contracted graph, and are used to name the objects which are pre-calculated and cached during calls to [`weight_streetnet`](https://atfutures.github.io/dodgr/reference/weight_streetnet.html), according to the following scheme:

1. The graph itself, named `dodgr_graph_<hash>.Rds`;
2. The result of `dodgr_vertices(graph)`, named `dodgr_verts_<hash>.Rds`;
3. The result of `dodgr_contract_graph(graph)`, named `dodgr_graphc_<hashc>.Rds`);
4. The result of `dodgr_vertices(graphc)`, named `dodgr_verts_<hashe>.Rds`; and
5. The "edge_map" needed to map the contracted edges back on to the original edges of the full graph, named `dodgr_edge_map_<hashc>.Rds`.
6. Any compound junctions of a contracted graph used to calculate effects of turning angles on journey *times* (not distances), stored as `dodgr_junctions_<hashc>.Rds` (these junctions should never need to be explicitly accessed).

These objects are all calculated via a background process, with a corresponding handle returned as `attr(graph, "px")`. This handle provides immediate information on whether or not the background process has finished or not.

## Caching on calling `dodgr_contract_graph`

As described above, [`dodgr_contract_graph`](https://atfutures.github.io/dodgr/reference/dodgr_contract_graph.html) accepts the two arguments of the graph to be contracted (`graph`), and an optional list of additional vertices to be retained in the contracted graph (`verts = NULL` by default). Calls to `dodgr_contract_graph` first generate a hash (called `"hashc"`) from `list (graph$edge_id, verts)` and use that to determine the name of an equivalent version cached in `tempdir()` of `dodgr_graphc_<hashc>.Rds`. If this file exists, it is read into memory and returned as the desired contracted graph; otherwise the contracted is calculated and the corresponding result cached with the above name.

## Calling `dodgr_vertices`

Calls to [`dodgr_vertices`](https://atfutures.github.io/dodgr/reference/dodgr_vertices.html) are cached with the direct hash of the edge IDs of the graph. Calls to [`dodgr_vertices`](https://atfutures.github.io/dodgr/reference/dodgr_vertices.html) do not use any of the pre-calculated hash values, rather simply re-generate the hash from the edge IDs of the graph. If a file named `dodgr_verts_<hash>.Rds` exists, that is returned as the desired value, otherwise the vertices are re-extracted.

## Calling `dodgr_uncontract_graph`

The primary reason that this rather complicated caching scheme has been implemented is to speed up contraction and uncontraction of graphs, because these can be rather time consuming processes for large graphs (taking perhaps up to a minute or so for graphs of the order of a million edges). Uncontracting a graph is not as simple as recalling the original cached version, because the contracted version may have had additional columns appended, particularly through calling functions like [`dodgr_flows_aggregate`](https://atfutures.github.io/dodgr/reference/dodgr_flows_aggregate.html). Uncontraction in these cases is calculated from an "edge map" which maps each single contracted edge back on to its equivalent multiple edges in the original graph. As described above, this "edge_map" is stored with `"hashc"`, generated from the original call to [`dodgr_contract_graph`](https://atfutures.github.io/dodgr/reference/dodgr_contract_graph.html) from `list(graph$edge_id, verts)`, and stored as an attribute of the contracted graph. The `"hashe"` value is also used to check the integrity of the graph - if the hash of the edge IDs of the contracted graph does not equal this value, then the rows of the graph have been modified and it can no longer be uncontracted. If it matches, then uncontraction proceeds by extracting the edge map, and using it to reconstruct the edges of the original graph, keeping any additional columns such as flows intact through expanding values across all uncontracted edges.

## clearing the dodgr cache

All cached versions of `dodgr` objects are stored in the `tempdir()` of the current **R** session, named as described above with the prefix `"dodgr_"` in all cases. These cached versions have been designed and implemented in a way that users should never really have to even notice their existence, and the only effect should be a (very) notable increase in calculation speed. It may nevertheless sometimes be useful to force re-calculation of some object such as a contracted graph, rather than use a cached version. The primary case will be when a graph is modified without actually modifying the overall row structure, for example through modifying values in distance or time columns. The following code illustrates:

``` r
graph <- weight_streetnet (hampi) # will prompt calculation and caching of contracted version and associated objects
graph$d [12] <- 10 # or any other manual modification
graphc <- dodgr_contract_graph (graph)
d <- dodgr_dists (graphc, from = <set of from vertices>, to = <set of to vertices>)
```
Because the modification on the second line does not modify the row structure of the graph, the call to `dodgr_contract_graph` will load the pre-cached version of the contracted graph which was calculated from the original graph, and so will not include the effects of the manual modification. In cases such as this, the [`clear_dodgr_cache`](https://atfutures.github.io/dodgr/reference/clear_dodgr_cache.html) function provides an easy solution:
``` r
graph <- weight_streetnet (hampi) # will prompt calculation and caching of contracted version and associated objects
graph$d [12] <- 10 # or any other manual modification
dodgr_clear_cache()
graphc <- dodgr_contract_graph (graph) # graph will be re-contracted, yielding a version which includes the modification
d <- dodgr_dists (graphc, from = <set of from vertices>, to = <set of to vertices>)
```
