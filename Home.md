# OrpheusDB: Bolt-On Versioning for Relational Databases
<img src= "http://orpheus-db.github.io/images/OrpheusDB101cropped.png" width=50% height= 50% />


[OrpheusDB][orpheus] is a hosted system that supports _relational dataset version management_. OrpheusDB is built on top of standard relational databases (currently [PostgreSQL][postgressite]), thus it inherits much of the same benefits of relational databases, while also compactly storing, tracking, and recreating versions on demand, all very efficiently.

Our current version supports advanced querying capabilities, using both the git-style version control commands, as well as SQL queries on one or more dataset versions. The paper describing the design, functionality, optimization, and performance evaluation can be found [at this link][papersite].

OrpheusDB is a multi-year project, supported by the National Science Foundation via award number 1513407. It shares the vision of the [DataHub][datahub] project in supporting collaborative data analytics.

### Key Design Innovations
* OrpheusDB is built on top of a traditional relational database, thus it inherits all of the standard benefits of relational database systems "for free"
* OrpheusDB supports advanced querying and versioning capabilities, via both SQL queries and git-style version control commands.
* OrpheusDB uses a sophisticated data model, coupled with partition optimization algorithms<sup>1</sup>, to provide efficient version control performance over large-scale datasets.

### Dataset Version Control in OrpheusDB
The fundamental unit of storage within OrpheusDB is a _collaborative versioned dataset (CVD)_ to which one or more users can contribute,
representing a collection of versions of a single relational dataset, with a fixed schema. There is a many-to-many relationship between records in the relation and versions that are captured within the CVD: each record can belong to many versions, and each version can contain many records. <!--Each version of the CVDhas a unique version id integer, namely vid.-->
<!-- Collaborative Version Dataset is the unit of operation in OrpheusDB. Each CVD stores dataset and its version information. Each version is represented with an unique version vid, _vid_. -->

Users can operate on CVDs much like they would with source code version control. The _checkout_ command allows users to materialize one or more specific versions of a CVD as a newly created regular table within a relational database or as a csv file; the _commit_ command allows users to add a new version to a CVD by making the local changes made by the user on their materialized table or on their exported csv file visible to others. Other git-style commands we support include _init_, _create\_user_, _config_, _whoami_, _ls_, _drop_, and _optimize_.

Users can also execute SQL queries on one or more relational dataset versions within a CVD via the command line using the _run_ command, without requiring the corresponding dataset versions to be materialized. Beyond executing queries on a small number of versions, users can also apply aggregation grouped by version ids, or identify versions that satisfy some property. <!-- TODO: UPDATE/INSERT/REMOVE -->



### Data Model
Each CVD in OrpheusDB corresponds to three underlying relational tables: the _data_ table, the _index_ table, and the _version_ table. To capture dataset versions, we represent the records of a dataset in the _data_ table and mapping between versions and records in the _index_ table. Finally, we store version-level provenance information in the _version_ table, including attributes such as `author`, `num_records`,  `parent`, `children`, `create_time`, `commit_time`, and `commit_msg`.

Our experimental evaluation demonstrates that, compared to other alternative data models, our data model, coupled with the partition optimizer results in **10x** less storage consumption, **1000x** less time for _commit_ and comparable query performance for the _checkout_ command. In other words, OrpheusDB achieves an efficient balance between storage consumption and query latencies.

   [clicksite]: http://click.pocoo.org/5/
   [orpheus]: http://orpheus-db.github.io/
   [datahub]: https://arxiv.org/abs/1409.0798
   [postgressite]: https://www.postgresql.org/
   [papersite]:http://data-people.cs.illinois.edu/papers/orpheus.pdf