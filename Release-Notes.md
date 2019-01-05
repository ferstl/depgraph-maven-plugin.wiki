# Version 3.3.0 (Coming soon)
*Not yet released*

### New Features
- [Issue #93](https://github.com/ferstl/depgraph-maven-plugin/issues/93): Create dependency graphs from arbitrary artifacts from one of your local or remote repositories without having them checked out (no POM file required):

  ```
  mvn depgraph:for-artifact -DgroupId=com.example -DartifactId=some-artifact -Dversion=1.0.0
  ```

### Improvements
- [Issue #88](https://github.com/ferstl/depgraph-maven-plugin/issues/88): Add a flag to skip plugin execution. The execution can be skipped on the command line with `-Ddepgraph.skip` or in the POM file with `<skip>true</skip>` in the plugin configuration.

- Various dependency updates for security. This is just a precaution. The plugin is and was not affected by these vulnerabilities. The vulnerabilities are related to Jackson and Spring. Older Jackson versions were vulnerable to remote code execution when certain additional libraries are on the classpath. This plugin does not use any of these libraries. This plugin does also not have any dependencies to the Spring framework. However, some integration test projects (see `src/test/projects`) do.
  - [CVE-2018-7489](https://nvd.nist.gov/vuln/detail/CVE-2018-7489)
  - [CVE-2018-1258](https://nvd.nist.gov/vuln/detail/CVE-2018-1258)
  - [CVE-2018-1257](https://nvd.nist.gov/vuln/detail/CVE-2018-1257)
  - [CVE-2018-11040](https://nvd.nist.gov/vuln/detail/CVE-2018-11040)
  - [CVE-2018-11039](https://nvd.nist.gov/vuln/detail/CVE-2018-11039)
  - [CVE-2018-19360](https://nvd.nist.gov/vuln/detail/CVE-2018-19360)
  - [CVE-2018-19361](https://nvd.nist.gov/vuln/detail/CVE-2018-19361)
  - [CVE-2018-19362](https://nvd.nist.gov/vuln/detail/CVE-2018-19362)

- [Issue #92](https://github.com/ferstl/depgraph-maven-plugin/issues/92): Set prerequisites to Maven 3.1.0. Starting with version 3.2.0 of this plugin, the minimum required Maven version is 3.1.0. Setting the prerequisites correctly will lead to a more meaningful error message when the plugin is executed with older Maven versions.

# Version 3.2.2 (Bugfix)
*Released on 2018-09-26*

### Bugfixes
- [Issue #84](https://github.com/ferstl/depgraph-maven-plugin/issues/84): The `include`/`exclude` Filters were filtering too much because graph traversal was aborted for all children of a filtered dependency.

# Version 3.2.1 (Bugfix)
*Released on 2018-08-09*

### Bugfixes
- [Issue #82](https://github.com/ferstl/depgraph-maven-plugin/issues/82): The `reduceEdges` option in aggregated graphs did not work correctly in some constellations of non-transitive dependencies. In case of such constellations, the aggregated graph shows redundant edges that should have been reduced. This problem affects all versions since 3.0.0. The detailed description of this issue can be found in the bug report. This release solves this problem and produces more accurate aggregated graphs.

# Version 3.2.0
*Released on 2018-07-30*
### New Features
- Support for optional dependencies ([Issue #79](https://github.com/ferstl/depgraph-maven-plugin/issues/79))
  ![Optional Dependencies](https://raw.githubusercontent.com/ferstl/depgraph-maven-plugin/master/src/doc/aggregated-styled.png)
  - Indicate optional dependencies in all graphs (e.g. with `<optional>` in the DOT graph). Can be disabled with `-DshowOptional=false`.
  - Omit optional dependencies in the graph with `-DexcludeOptionalDependencies=true`
  - Support styling for optional dependencies. See the [Styling Documentation](https://github.com/ferstl/depgraph-maven-plugin/wiki/Styling) for further details.

### Improvements
- The plugin does not use the maven-dependency-tree library anymore for calculating the dependency graph. It uses Aether directly. This will lead to 100% accurate dependency graphs when the options `showDuplicates` or `showConflicts` are enabled ([Issue #7](https://github.com/ferstl/depgraph-maven-plugin/issues/7)).
- Edges from parent POMs to their modules in aggregated graphs can now be styled. Such edges are shown as dashed arrows by default. ([Issue #73](https://github.com/ferstl/depgraph-maven-plugin/issues/73)):
  ```
  "edge-resolution-styles": {
    ...
    "parent": {
      "style": "dashed"
    }
    ...
  }
  ```

### Bugfixes
- [Issue #76](https://github.com/ferstl/depgraph-maven-plugin/issues/76): The plugin handles wildcard exclusions correctly when `showDuplicates` or `showConflicts` are enabled.

# Version 3.1.0
*Released on 2018-04-30*
### New Feature
- Allow styling based on classifier in the DOT graph. The style key has been extended to contain a classifier at the end. For more information see https://github.com/ferstl/depgraph-maven-plugin/wiki/Styling#node-styles-styles-for-different-combinations-of-node-properties . Thanks to @void256 for the contribution!

# Version 3.0.1 (Bugfix)
*Released on 2017-11-23*
### Bugfixes
- [Issue #70](https://github.com/ferstl/depgraph-maven-plugin/issues/70): Fix an issue where the graph is not correctly displayed on a multi-module project where the modules have different `<parent>s`.


# Version 3.0.0
*Released on 2017-10-14*
### New Features
- New graph formats (`-DgraphFormat=<format>`)
  - `json` ([Issue #32](https://github.com/ferstl/depgraph-maven-plugin/issues/32)):<br/>Using this format will also enable the options `showGroupIds`, `showVersions`, `showTypes` and `showClassifiers`. The idea behind enabling these options is that the consumer of the JSON data, for example a Javascript library, should do its own filtering of the data. This behavior can be disabled by setting `-DshowAllAttributesForJson=false`.<br/>Thanks to [@ibirrer](https://github.com/ibirrer) for the initial contribution!

  - `text` ([Issue #50](https://github.com/ferstl/depgraph-maven-plugin/issues/50)):<br/>Writes the graph as text to a file and on the console. The text graph is a more powerful alternative to `mvn dependency:tree` as it supports all the filtering and analyzing options of this plugin.<br/>For the aggregated graphs the option `-DrepeatTransitiveDependenciesInTextGraph` will show transitive dependencies on each node. Without this option (which is the default) transitive dependencies will only be shown the first time they occur.

  - `puml` aka. PlantUML ([Issue #39](https://github.com/ferstl/depgraph-maven-plugin/issues/39)):<br/>This format allows rendering the dependency graph directly in various tools like IntelliJ with the [PlantUML plugin](https://plugins.jetbrains.com/plugin/7017-plantuml-integration) or online on https://www.planttext.com/.<br/>Thanks to [@gushakov](https://github.com/gushakov) for the initial contribution!

- Optimized algorithm for aggregated graphs ([Issue #34](https://github.com/ferstl/depgraph-maven-plugin/issues/34))<br/>The algorithm for creating aggregated graphs was optimized to omit redundant edges compared to the original version.<br/>**Example:**

  |Old algorithm|New Algorithm|
  |---|---|
  |[[/images/aggregated-styled-old.png]]|[[/images/aggregated-styled-optimized.png]]|

  The optimized algorithm considers the reactor build order of the Maven modules and omits all subsequent edges that are already reachable via a different path in the dependency graph. This removes a lot of clutter from the aggregated graphs and reveals the architecture of a multi-module project better than the old version. With `-DreduceEdges=false` the old algorithm can still be used.<br/>Note that test dependencies can not be optimized since they are not transitive.<br/>

- New options to include/exclude transitive dependencies ([Issue #22](https://github.com/ferstl/depgraph-maven-plugin/issues/22)):<br/>With the options `-DtransitiveIncludes` and `-DtransitiveExcludes` the dependency graph can be filtered based on transitive dependencies. This allows analyzing the dependency graph for wanted or unwanted dependencies.

### Improvements
- Support for dependency types and classifiers ([Issue #45](https://github.com/ferstl/depgraph-maven-plugin/issues/45)):<br/>Types and classifiers can now be shown in the graph with the options `-DshowTypes` and `-DshowClassifiers`.

- Merge dependency types and classifiers (Issues [#38](https://github.com/ferstl/depgraph-maven-plugin/issues/38), [#46](https://github.com/ferstl/depgraph-maven-plugin/issues/46)):<br/>The options `-DmergeTypes` and `-DmergeClassifiers` allow merging the same dependency into one graph node if the dependency appears in different types and/or classifiers.

- Bottum-up instead of top-down construction of the dependency graph ([Issue #35](https://github.com/ferstl/depgraph-maven-plugin/issues/35), internal improvement):<br/>Instead of building the dependency graph from the root node down to the child nodes, it is built from the child nodes up to the root node. The advantage of this approach is that the full path to the graph's root is known when a new edge in the graph is created. This simplifies the implementation of features like `targetIncludes`. From a user's perspective this improvement does not make any difference, except that the nodes and edges might appear in a different order in the graph files.

### Bugfixes
- Omitted siblings (fixed with [Issue #22](https://github.com/ferstl/depgraph-maven-plugin/issues/22)):<br/>
In case a dependency node was filtered using the `includes` or `excludes` options, all of its siblings were also excluded from the dependency graph. As of this version, siblings of filtered dependency nodes will not be omitted anymore.


# Version 2.2.1 (Bugfix)
*Released on 2017-07-05*
### Bugfixes
- [Issue #42](https://github.com/ferstl/depgraph-maven-plugin/issues/42): Fixes a problem where a custom style configuration was not applied in some cases, e.g. when `-DshowGroupIds=false`.

# Version 2.2.0
*Released on 2017-05-01*
### New Features
- [Issue #23](https://github.com/ferstl/depgraph-maven-plugin/issues/23): Add new [style configuration](https://github.com/ferstl/depgraph-maven-plugin/wiki/Styling) option define the graph orientation. E.g. for a left-to-right orientation the configuration will look like this:

  ```
    {
      "graph": {
        "rankdir": "LR"
      }
    }
  ```

- [Issue #27](https://github.com/ferstl/depgraph-maven-plugin/issues/27): Allow the projects artifact ID as file name for the generated graphs. Deprecate the `outputFile` parameter
  - Introduce a new option `useArtifactIdInFileName` to use the project's artifact ID for the file names of the generated graphs instead of `dependency-graph.dot` or `dependency-graph.gml`.
  - Deprecate the `outputFile` parameter and replace it with two new parameters `outputDirectory` and `outputFileName`. Handling the new option `useArtifactIdInFileName` in the `outputFile` parameter would feel a bit counterintuitive. The `outputFile` parameter does still work as in older versions of the plugin in case it is explicitly used.

### Improvements
- [Issue #26](https://github.com/ferstl/depgraph-maven-plugin/issues/26): Each dependency graph will show at least the root module instead of an empty graph.
- [Issue #30](https://github.com/ferstl/depgraph-maven-plugin/issues/30): Add styling for duplicate and conflicting dependencies in the GML format. In yEd such dependencies will be shown with red arrows.
  ![yEd](https://raw.githubusercontent.com/ferstl/depgraph-maven-plugin/master/src/doc/yed.png)

# Version 2.1.0
*Released on 2017-03-04*
### New Features
- [Issue #19](https://github.com/ferstl/depgraph-maven-plugin/issues/10)
  - Dependency graphs can alternatively created in GML by setting `-DgraphFormat=gml` or by configuring the format in the POM file.
  - The plugin has been refactored to integrate further graph formats more easily in the future.

### Bugfixes
\-

# Version 2.0.1
*Released on 2016-07-17*
### New Features
- Add various styling options. See the [[Styling Wiki page|Styling]]
- Styling improvements:
 - Rendering of conflicting dependencies: Show only the conflicting version on the edge. Keep all other versions in the nodes.
 - [Issue #10](https://github.com/ferstl/depgraph-maven-plugin/issues/10): Add new option `mergeScopes` to show only one node that occurs in different scopes (this can happen only in the aggregated graphs).
- Add a new [depgraph:example](https://ferstl.github.io/depgraph-maven-plugin/example-mojo.html) goal that prints a static dependency graph. Useful for testing styles or filters.

### Bug Fixes
- [Issue #14](https://github.com/ferstl/depgraph-maven-plugin/issues/14) and [Issue #15](https://github.com/ferstl/depgraph-maven-plugin/issues/15): Handle edge rendering correctly for any combinations of `showDuplicates` and `showConflicts`

# Version 2.0.0
*Released on 2016-07-17*
Broken, do not use!

# Version 1.0.4
*Released on 2016-05-29*
### New Features
- [Issue #9](https://github.com/ferstl/depgraph-maven-plugin/issues/9): Introduce new `targetDependencies` option to show only modules that lead to a set of dependencies

### Bugfixes
\-

# Version 1.0.3
*Released on 2016-02-19*
### New Features
- [Issue #6](https://github.com/ferstl/depgraph-maven-plugin/issues/6): Introduce new `showGroupIds` option to show the groupIds of dependencies

### Bugfixes
\-

# Version 1.0.2
*Released on 2015-06-24*
### New Features
\-

### Bugfixes
[Issue #5](https://github.com/ferstl/depgraph-maven-plugin/issues/5): Put all labels in quotes to prevent errors when running graphviz


# Version 1.0.1
*Released on 2014-10-02*
### New Features 
[Issue #1](https://github.com/ferstl/depgraph-maven-plugin/issues/1): Add a goal prefix to allow a more convenient plugin execution.

### Bugfixes
\-

# Version 1.0.0
*Released on 2014-10-02*
First version