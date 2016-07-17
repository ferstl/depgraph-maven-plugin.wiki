<img src="https://raw.githubusercontent.com/ferstl/depgraph-maven-plugin/master/src/doc/aggregated-styled.png" alt="Dependency graph with custom styles"/>

Starting with version 2.0.0, the depgraph-maven-plugin offers a variety of styling options. Custom styles are defined in a JSON configuration file, which can be used in each goal of the depgraph-maven-plugin with the `customStyleConfiguration` property. Each goal does also provide a `printStyleConfiguration` option which outputs the actually used configuration in the build log.

# Integrating a Custom Style Configuration
A custom style configuration can be integrated by pointing the `customStyleConfiguration` attribute to the location of the custom style configuration file. The custom configuration can either be located somewhere on the file system or on the classpath. For the latter case, you need to add a plugin dependency containing the style configuration and you need to prefix the style configuration location with `classpath:`:

    <plugin>
      <groupId>com.github.ferstl</groupId>
      <artifactId>depgraph-maven-plugin</artifactId>
      <configuration>
        <customStyleConfiguration>classpath:custom-styles.json</customStyleConfiguration>
      </configuration>
      <dependencies>
        <dependency>
          <groupId>com.example</groupId>
          <artifactId>style-artifact</artifactId>
          <version>1.0</version>
        </dependency>
      <dependencies>
    </plugin>

# The Style Configuration File
The style configuration file defines 5 styling elements:
- Default style for nodes
- Default style for edges
- Styles for different combinations of node properties
- Styles for different edge resolutions
- Styles for edges depending on the scope of the target dependency

Each of these elements is optional. If they a not defined a default will be used. The built-in defaults are defined [here](https://github.com/ferstl/depgraph-maven-plugin/blob/master/src/main/resources/default-style.json).

## Building Blocks
The building blocks of the style configuration are attributes describing **fonts**, **nodes** and **edges** in the dependency graph.

### Fonts

| Attribute | Value |
|:--------- |:----- |
| `name` | Name of the font: See http://www.graphviz.org/doc/info/attrs.html#d:fontname |
| `size` | Font size in points: http://www.graphviz.org/doc/info/attrs.html#a:fontsize |
| `color` | Font color: See http://www.graphviz.org/doc/info/attrs.html#d:color |


### Nodes

| Attribute | Value |
|:--------- |:----- |
| `type` | Either `box` , `ellipse` or `polygon`. |
| `sides` | Only relevant for type `polygon`. Defines the number of the polygon's sides. |
| `color` | Text color: See http://www.graphviz.org/doc/info/attrs.html#d:color |
| `fill_color` | Fill color: See http://www.graphviz.org/doc/info/attrs.html#d:fillcolor |
| `style` | Style of the node: See http://www.graphviz.org/doc/info/attrs.html#d:style |
| `default_font` | Default font used for text in the node. |
| `group_id_font` | Font to be used for the dependency's group ID. |
| `artifact_id_font` | Font to be used for the dependency's artifact ID. |
| `version_font` | Font to be used for the dependency's version. |
| `scope_font` | Font to be used for the dependency's scope. |

### Edges

| Attribute | Value |
|:--------- |:----- |
| `style` | Style of the edge: See http://www.graphviz.org/doc/info/attrs.html#d:style . |
| `color` | Color of the edge: See See http://www.graphviz.org/doc/info/attrs.html#d:color . |
| `font` | Font to be used for labels on the edge. |

## The Styling Elements
### *`default_node`*: Default style for nodes
The `default_node` element defines how a node in the dependency graph should generally look like.

    "default_node" : { /* Attributes as described in the "Nodes" chapter */ }

### *`default_edge`*: Default Style for Edges
The `default_edge` element defines how an edge in the dependency graph should generally look like.

"default_node" : { /* Attributes as described in the "Edges" chapter */ }

### *`node_styles`*: Styles for Different Combinations of Node Properties

The `node_styles` element allows styling a node based on these attributes:
- groupId
- artifactId
- scope
- type
- version

The element contains a list of "style keys" followed by a node description in case a dependency node matches the key:

    "node_styles" : {
      <style-key-1> : { /* Attributes as described in the "Nodes" chapter */ },
      <style-key-2> : { /* Attributes as described in the "Nodes" chapter */ },
      ...
    }

The Style key is a comma-separated string in the form of `<groupId>,<artifactId>,<scope>,<type>,<version>`, where commas at the end can be omitted. For example, the style key `com.github.ferstl,,test` will match all `test` scope dependencies with groupId `com.github.ferstl`.

To find a matching style for a dependency, the list of node styles will be traversed from top to bottom and the first matching style will be used. So it is recommended to start the configuration with the most specific styles.

For `groupId`, `artifactId` and `version` there is a very simple wildcard support, e.g. `com.github.ferstl*` will match all dependencies with a groupId starting with `com.github.ferstl`. A wildcard can only occur at the end of a style key element.

### *`edge_resolution_styles`*: Styles for Different Edge Resolutions
The `edge_resolution_styles` element allows styling a dependency edge based on the edge's resolution. An edge can have one of these four resolutions:
- `included`: A regular dependency edge. The target dependency will be included.
- `omitted_for_duplicate`: The target dependency is omitted since it is `included` by another dependency edge
- `ommitted_for_conflict`: The target dependency is omitted since its version is conflicting with another version of the same dependency.
- `omitted_for_cycle`: The target dependency is omitted since adding the edge would introduce a cycle.

    "edge_resolution_styles" : {
       <resolution> : { /* Attributes as described in the "Edges" chapter */ },
       ...
    }

### *`edge_scope_styles`*: Edge styles depending target dependency's scope
The `edge_resolution_styles` element allows styling a dependency edge based on its target dependency's scope. This element has only an effect for `included` edges (see above).

    "edge_scope_styles" : {
      <scope> : { /* Attributes as described in the "Edges" chapter */ },
      ...
    }

In an aggregated graph, a dependency may occur in different scopes (in case the `mergeScopes` option is set to `true`). In this case, the most significant scope wins. This is the order of scopes from most to least significant:
`compile` > `provided` > `runtime` > `test` > `system` . The `import` scope is not in the list because it is only used in `dependencyManagement` and will never occur on a dependency.
