#Version 2.1.0
### New Features
- [Issue #19](https://github.com/ferstl/depgraph-maven-plugin/issues/10)
  - Dependency graphs can alternatively created in GML by setting `-DgraphFormat=gml` or by configuring the format in the POM file.
  - The plugin has been refactored to integrate further graph formats more easily in the future.

### Bugfixes
\-

# Version 2.0.1
### New Features
- Add various styling options. See the [[Styling Wiki page|Styling]]
- Styling improvements:
 - Rendering of conflicting dependencies: Show only the conflicting version on the edge. Keep all other versions in the nodes.
 - [Issue #10](https://github.com/ferstl/depgraph-maven-plugin/issues/10): Add new option `mergeScopes` to show only one node that occurs in different scopes (this can happen only in the aggregated graphs).
- Add a new [depgraph:example](https://ferstl.github.io/depgraph-maven-plugin/example-mojo.html) goal that prints a static dependency graph. Useful for testing styles or filters.

### Bug Fixes
- [Issue #14](https://github.com/ferstl/depgraph-maven-plugin/issues/14) and [Issue #15](https://github.com/ferstl/depgraph-maven-plugin/issues/15): Handle edge rendering correctly for any combinations of `showDuplicates` and `showConflicts`

# Version 2.0.0
Broken, do not use!

# Version 1.0.4
### New Features
- [Issue #9](https://github.com/ferstl/depgraph-maven-plugin/issues/9): Introduce new `targetDependencies` option to show only modules that lead to a set of dependencies

### Bugfixes
\-

# Version 1.0.3
### New Features
- [Issue #6](https://github.com/ferstl/depgraph-maven-plugin/issues/6): Introduce new `showGroupIds` option to show the groupIds of dependencies

### Bugfixes
\-

# Version 1.0.2
### New Features
\-

### Bugfixes
[Issue #5](https://github.com/ferstl/depgraph-maven-plugin/issues/5): Put all labels in quotes to prevent errors when running graphviz


# Version 1.0.1
### New Features 
[Issue #1](https://github.com/ferstl/depgraph-maven-plugin/issues/1): Add a goal prefix to allow a more convenient plugin execution.

### Bugfixes
\-

# Version 1.0.0
First version
