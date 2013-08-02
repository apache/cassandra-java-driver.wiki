In order to ensure that the Java driver can connect to the Cassandra/DSE cluster please check the following requirements:

1.  the cluster is running Apache Cassandra 1.2+ or DSE 3.2+

2.  in `cassandra.yaml` you have set:

    ```
    start_native_transport: true
    rpc_address: IP or hostname reachable from the client
    ```

3.  port 9042 of machines in the cluster is accepting connections

    _Note_: the client port can be configured using the `native_transport_port` in `cassandra.yaml`.

You can find more details about these settings from `cassandra.yaml` in [Apache Cassandra - The cassandra.yaml configuration file docs](http://www.datastax.com/documentation/cassandra/1.2/webhelp/index.html?pagename=docs&version=1.2&file=configuration/node_configuration#cassandra/configuration/configCassandra_yaml_r.html)