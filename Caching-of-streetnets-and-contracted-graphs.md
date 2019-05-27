As of v0.1.4, [`dodgr`](https://atfutures.github.io/dodgr) executes a number of steps as background processes and caches the results. This is intended to provide an easier and more intuitive user interface. This page documents the caching process, and can be used to determine how to access the results of any of these intermediate processes, in case these are needed. Caching is primarily designed to be applied to street networks, and is triggered by the [`weight_streetnet`](https://atfutures.github.io/dodgr/reference/weight_streetnet.html) function. Other (non-street network) graphs will also trigger caching upon calling [`dodgr_contract_graph()`](https://atfutures.github.io/dodgr/reference/dodgr_contract_graph.html).

## Caching on calling `weight_streetnet`

The [`weight_streetnet()`](https://atfutures.github.io/dodgr/reference/weight_streetnet.html) function converts spatial data in either [`sf`](https://cran.r-project.org/package=sf) or [`sc`](https://github.com/hypertidy/sc) format (generally extracted via the corresponding `dodgr` functions [`dodgr_streetnet`](https://atfutures.github.io/dodgr/reference/dodgr_streetnet.html) and [`dodgr_streetnet_sc`](https://atfutures.github.io/dodgr/reference/dodgr_streetnet_sc.html)) into an equivalent [`dodgr`](https://atfutures.github.io/dodgr) representation. Prior to finishing and returning the object, `graph`, this function delegates the following pre-processing steps to a background task (as specified in the [`R/utils.R`](https://github.com/ATFutures/dodgr/blob/master/R/utils.R) function `cache_graph`), with results cached to enable near-instant recall when desired. All objects are stored in the `tempdir()` of the active session, and named with a unique [hash](https://cran.r-project.org/package=digest) generated from the original graph.

1. The graph itself, names `graph_<hash>.Rds`;
2. Result of `dodgr_vertices(graph)`, named `verts_<hash>.Rds`;
3. Result of `dodgr_contract_graph(graph)`, named `graphc_<hash>.Rds`);
4. Result of `dodgr_vertices(graphc)`, named `vertsc_<hash>.Rds`; and
5. The "edge_map" needed to map the contracted edges back on to the original edges of the full graph, named `edge_map_<hash>.Rds`.

The hash itself is returned as an attribute of the graph, and can be accessed with `attr(graph, "hash")`. A handle to the background process is also returned as `attr(graph, "px")`. This handle provides immediate information on whether or not the background process has finished or not.

## Caching on calling `dodgr_contract_graph`

Graphs **not** constructed via [`weight_streetnet()`](https://atfutures.github.io/dodgr/reference/weight_streetnet.html) will not necessarily have any intermediate aspects pre-calculated or cached. In these cases, calling [`dodgr_contract_graph`](https://atfutures.github.io/dodgr/reference/dodgr_contract_graph.html) will cache numbers 1-3 and 5 of the above processes (that is, all except the result of `dodgr_vertices(graphc)`). Contracted graphs have two hashes: `attr(graph, "hash")` for the main graph, and `attr(graph, "hashc")` for the contracted version. The two will be equal if the contracted version was called with the default parameters of 
```
graphc <- dodgr_contract_graph(graph, verts = NULL)
```
but will have a different hash if the `verts` argument was not `NULL`. In the latter case, the `hashc` value is used to access the associated vertices and edge map, while the `hash` value is used to access the original, uncontracted graph.