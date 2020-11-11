A topology is an organization of nodes into a graph that determines the paths where the messages must travel. These nodes are of two types: 

- **Bolts.** The nodes in a topology that receives input data from other nodes and emits new data into the topology. Read more at [Component: Bolts](./Component:-Bolts).

- **Spouts.** The node in a topology that reads data from external sources and emits the data into the topology. Read more at [Component: Spouts](./Component:-Spouts).

This page describes the available topologies that are currently present in the project.

## Prerequisites

- Built project (see instructions in [Home](./Home#Install)).
- Running Apache Kafka via Docker (see instructions in [Home](./Home#Docker)).
- Install Elasticsearch (see [installation instructions](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html)).

**NOTE:** Before running the topologies, please address the [environment variables](./Environment-Variables) settings that are required for running the chosen topology.


## Running a Topology

The framework is designed for easy creation of document and text processing pipelines. 
The user can modify and/or create their own pipelines by defining the topology file in the
[/topologies](https://github.com/X5GON/processing-pipeline-api/tree/master/topologies) folder. 
Afterwards, the topology can be started with the following command:

```bash
# navigate into the built distribution folder
cd ./dist
# start the pipeline
node ./pipeline -tn {topology-name} -tp {topology-path}
```

Where the `topology-name` is user defined (can be anything), while the `topology-path` is the relative 
path to the topology file. 

This example

```bash
node ./pipeline -tn uuid.index-material-text -tp ../topologies/index-material-text
```

will run the topology which will receive text material metadata from the appropriate Kafka topic and process
the materials without translating them for simple indexing in Elasticsearch.


**NOTE:** To add new spouts and bolts, please look at the list of available components
in the `qtopology` documentation found [here](https://qminer.github.io/qtopology/std-nodes.html#rest-spout).

## Available Topologies

- [index-material-store-complete][index-material-store-complete]. Store the completely processed material in the indexing process into the database.
- [index-material-store-incomplete][index-material-store-incomplete]. Store the incompletely processed materials in the indexing process into the database.
- [index-material-text-translate][index-material-text-translate]. Process the text materials (includes translating the content).
- [index-material-text][index-material-text]. Process the text materials (without translating the content).
- [index-material-video-translate][index-material-video-translate]. Process the video and audio materials (including transcriptions and translations).
- [store-providers][store-providers]. Stores the OER providers in the database.
- [store-recsys-selections][store-recsys-selections]. Stores the recommender engine selections into the database.
- [store-ua-activity][store-ua-activity]. Stores the user activity data collected via the X5GON Connect Service into the database.
- [update-material-select][update-material-select]. Selects the materials to be sent through the updating pipeline.
- [update-material-store-complete][update-material-store-complete]. Stores the completely update materials into the database.
- [update-material-text-translate][update-material-text-translate]. Update the text materials (including translating the content).
- [update-material-video-translate][update-material-video-translate]. Updates the video and audio materials (including the transcriptions and translations).


[index-material-store-complete]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/index-material-store-complete.js
[index-material-store-incomplete]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/index-material-store-incomplete.js
[index-material-text-translate]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/index-material-text-translate.js
[index-material-text]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/index-material-text.js
[index-material-video-translate]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/index-material-video-translate.js
[store-providers]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/store-providers.js
[store-recsys-selections]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/store-recsys-selections.js
[store-ua-activity]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/store-ua-activity.js
[update-material-select]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/update-material-select.js
[update-material-store-complete]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/update-material-store-complete.js
[update-material-text-translate]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/update-material-text-translate.js
[update-material-video-translate]: https://github.com/X5GON/processing-pipeline-api/blob/master/topologies/update-material-video-translate.js
