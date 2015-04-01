Generating APIvis Documentation
-------------------------------

The Maven build process attempts to generate an API visualization using the [APIvis](https://code.google.com/p/apiviz/) library. The primary prerequisite to generating this locally is [Graphviz](http://www.graphviz.org/). Once Graphviz is installed, the build process will attempt to find it first in the system path, then via the graphviz.home Java property, then via the GRAPHVIZ_HOME environment variable. Refer to the [Prerequisites section](https://code.google.com/p/apiviz/#Prerequisites) of the APIviz documentation for details.