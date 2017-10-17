## includes/excludes
The include/exclude filters are quite simple. To be displayed in the graph a dependency **must match** the include filter **and must not match** the exclude filter. An empty include filter does always match, an empty exclude filter does never match. So, not defining any filters will match any dependency in the graph.

## transitiveIncludes/transitiveExcludes
The transitive include/exclude filters work in a similar manner. The only difference is that the root module and its directly declared dependencies will always be displayed in the graph. Directly declared dependencies are:
- Dependencies in the `<dependencies>` section
- Dependencies inherited from *all* `<parent>`'s `<dependencies>` declarations.

## targetIncludes

## Combining filters