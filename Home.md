# Common
To automate the partition handling of an object you need to define the object to handle (table or index), the (sub)partition key as well as the partition desgin. The global idea of the tool is to define what is required, and the partition handler is doing everything that is required to reach this design.

Supported of Features are:
* Adding new Partitions
* Splitting existing Partitions
* Merging existing Partitions
* Removing Partitions
* Move Partitions
* Rename Partitions
* Online redefinition of tables
* Dynamic and static Partition names
* Dynamic and static Tablespace names
* Free definable high value's (as supported by Oracle)
* Auto Adjust Definitions
* Moving Window Partition Definitions

The complete definition of objects, (sub)partition keys and partition definitions will be done with the package partition_config.

## Supported partitition techniques
During the definition of the (sub)partition key the partition technique must be defined too. The following techniques are currently implemented and supported:
* RANGE Partitioning
* LIST Partitioning
* REFERENCE Partitioning

## Not yet supported partition techniques
* HASH Partitioning
* INTERVAL Partitioning

For each partition technique the package partition_constants has constants defined which should be used during the definition.

`
c_par_tech_list_id      CONSTANT PLS_INTEGER := 1;
c_par_tech_range_id     CONSTANT PLS_INTEGER := 2;
c_par_tech_hash_id      CONSTANT PLS_INTEGER := 3;
c_par_tech_interval_id  CONSTANT PLS_INTEGER := 4;
c_par_tech_reference_id CONSTANT PLS_INTEGER := 5;
`

# Supported data types for (sub)partition keys
The following data types are supported for a (sub)partition key:
* CHAR
* DATE
* NUMBER
* TIMESTAMP(0)
* TIMESTAMP(0) WITH LOCAL TIME ZONE
* TIMESTAMP(6)
* TIMESTAMP(6) WITH LOCAL TIME ZONE
* TIMESTAMP(9)
* TIMESTAMP(9) WITH LOCAL TIME ZONE
* VARCHAR2
# Logging
All actions done will be logged by the PL/SQL Module log_admin. So it's possible to query the table LOG_ENTRY at every given time to see what the Partition Handler is doing. Additional the information will be set in the Oracle session which runs the Handler. If V$SESSION is queried it can be seen in CLIENT_INFORMATION which objects is currently handled.