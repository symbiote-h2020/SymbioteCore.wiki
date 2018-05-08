## Test integrated resource

After our resource have been shared with Core we can test if we can find and access it properly.

### Search for resource

#### Searching by configurable query

To search for resource we need to create a query to the symbIoTe Core. In our example we use [https://core.symbiote.eu:8100/coreInterface/v1/query](http://core.symbiote.eu:8100/coreInterface/v1/) endpoint and provide parameters for querying. Requests need properly generated security headers. More on topic of secure access to symbIoTe component can be read on [SymbIoTeSecurity](https://github.com/symbiote-h2020/SymbIoTeSecurity) project page.

All possible query parameters can be seen below:

```
Query parameters {
         platform_id:           String
         platform_name:         String
         owner:                 String
         name:                  String
         id:                    String
         description:           String
         location_name:         String
         location_lat:          Double
         location_long:         Double
         max_distance:          Integer
         observed_property:     List<String>
         resource_type:         String
}
```

**_NOTE 1:_**   To query using geospatial properties, all 3 properties need to be set: _location\_lat_ (latitude), _location\_long_ (longitude) and _max\_distance_ (distance from specified point in meters).

**_NOTE 2:_**   Text parameters allow substring searches using &#39;\*&#39; character which can be placed at the beginning and/or end of the word to search for. For example querying for name "_Sensor\*"_ finds all resources with name starting with _Sensor,_ and search for name "\*12\*" will find all resources containing string "12" in its name. Using substring search can be done for the following fields:

- name
- platform_name
- owner
- description
- location_name
- observed_property

For our example lets search for resources with name _Stationary 1_. We do it by sending a  _HTTP GET_ request on symbIoTe Core Interface ( [https://core.symbiote.eu:8100/coreInterface/v1/query?name=Stationary 1](http://core.symbiote.eu:8100/coreInterface/v1/query)). Response contains a list of resources fulfilling the criteria:

```
{
  "resources": [
    {
      "platformId": "test1Plat",
      "platformName": "Test 1 Plat",
      "owner": null,
      "name": "Stationary 1",
      "id": "591ae23eb80b283c012fdf26",
      "description": "This is stationary 1",
      "locationName": "SomeLocation",
      "locationLatitude": 25.864716,
      "locationLongitude": 5.349014,
      "locationAltitude": 35,
      "observedProperties": [
        "temperature",
        "humidity"
      ],
      "resourceType": [
        "http://www.symbiote-h2020.eu/ontology/core#StationarySensor"
      ],
         "ranking": 0.5
         }
  ]
}
```

#### SPARQL query endpoint

Starting with Release 0.2.1, an additional endpoint was created to allow sending SPARQL queries to symbIoTe Core. To send SPARQL requests we need to send request by using _HTTP POST_ to the url: [https://core.symbiote.eu:8100/coreInterface/v1/sparqlQuery](http://core.symbiote.eu:8100/coreInterface/v1/)

The endpoint accepts the following payload:

```
{
  "sparqlQuery" : "<sparql>",
  "outputFormat" : "<format>"
}
```
Possible output formats include: SRX, **XML** , **JSON** , SRJ, SRT, THRIFT, SSE, **CSV** , TSV, SRB, **TEXT** , **COUNT, TUPLES, NONE, RDF, RDF\_N3, RDF\_XML, N3,** TTL **,** TURTLE ****,** GRAPH, NT, N\_TRIPLES, TRIG

SPARQL allows for powerful access to all the meta information stored within symbIoTe Core. Below you can find few example queries

- Query all resources of the core

```
{
  "sparqlQuery" : "PREFIX cim: <http://www.symbiote-h2020.eu/ontology/core#> PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> SELECT ?res ?resourceName WHERE { ?res a cim:Resource. ?res rdfs:label ?resourceName . }",
  "outputFormat" : "TEXT"
}
```

returns the following output:
```
------------------------------------------------------------------------------------------------------
| res                                                                        | resourceName          |
======================================================================================================
| <http://www.symbiote-h2020.eu/ontology/resources/591ae23eb80b283c012fdf26> | "Stationary 1"        |
| <http://www.symbiote-h2020.eu/ontology/resources/591ae5edb80b283c012fdf29> | "Actuating Service 1" |
------------------------------------------------------------------------------------------------------
```

- Query for Services and display information about input they are requiring: name and datatype

```
{
  "sparqlQuery" : "PREFIX cim: <http://www.symbiote-h2020.eu/ontology/core#> PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> SELECT ?res ?resourceName ?inputName ?inputDatatype WHERE { ?res a cim:Service. ?res rdfs:label ?resourceName . ?res cim:hasInputParameter ?input . ?input cim:name ?inputName . ?input cim:datatype ?inputDatatype }",
  "outputFormat" : "TEXT"
}
```
returns the following output:

```
--------------------------------------------------------------------------------------------------------------------------------------
| res                                                                        | resourceName          | inputName     | inputDatatype |
======================================================================================================================================
| <http://www.symbiote-h2020.eu/ontology/resources/591af131b80b2847be1d62eb> | "Actuating Service 1" | "inputParam1" | "xsd:string"  |
--------------------------------------------------------------------------------------------------------------------------------------
```

### Obtaining resource access URL

To access the resource we need to ask symbIoTe Core for the access link. To do so we need to send _HTTP GET_ request on *https://core.symbiote.eu/coreInterface/v1/resourceUrls*, with ids of the resources as parameters. For our example, we want urls of 2 resources, so request looks like: *https://core.symbiote.eu/coreInterface/v1/resourceUrls?id=589dc62a9bdddb2d2a7ggab8,589dc62a9bdddb2d2a7ggab9*. To access the endpoint we need to specify security headers, as described in [SymbIoTeSecurity](https://github.com/symbiote-h2020/SymbIoTeSecurity)

#### Get the resource urls

If we provide correct ids of the resources along with a valid security credentials in the header, we will get a response containing URLs to access the resources:
```
{
  "589dc62a9bdddb2d2a7ggab8": "https://myplatform.eu:8102/rap/Sensor(&#39;589dc62a9bdddb2d2a7ggab8&#39;)",
  "589dc62a9bdddb2d2a7ggab9": "https://myplatform.eu:8102/rap/Sensor(&#39;589dc62a9bdddb2d2a7ggab9&#39;)"
}
```

### Accessing the resource and triggering fetching of our example data

In order to access the resources, you need to create a valid Security Request. For that, you can either integrate the Security Handler offered by the symbIoTe framework (implemented in Java) or develop a custom implementation for creating the Security Request. More information can be found in [SymbIoTeSecurity](https://github.com/symbiote-h2020/SymbIoTeSecurity) repository.

As stated previously, RAP can be configured to support different interfaces for accessing the data:

- OData
- REST

The applications can:

1. Read current value from resource
2. Read history values from resource
3. Write value into resource

#### OData access

1. _GET https://myplatform.eu:8102/rap/{Model}s('symbioteId')/Observations?$top=1_
2. _GET https://myplatform.eu:8102/rap/{Model}s('symbioteId')/Observations_
   Historical readings can be filtered, using the option _$filter._
   Operators supported:
   1. Equals
   2. Not Equals
   3. Less Than
   4. Greater Than
   5. And
   6. Or
3. _PUT_ _https://myplatform.eu:8102/__rap/{Model}s('serviceId')_   
    ***Request body:***   

    ```
    {
      "capability":
      [ 
        {
          "restriction1": “value1",
        },
        {
          "restriction2": “value2",
        },
        …
      ]
    }
    ```

The keyword _{Model}_ depends on the Information Model used to register devices: can be _Sensor_, _Actuator_, _Light_, _Curtain_, etc..
The same reasoning applies for _capability, restriction_ and _value._

#### REST access

1. _GET https://myplatform.eu:8102/rap/Sensor/{symbioteId}_
2. _GET https://myplatform.eu:8102/rap/Sensor/{symbioteId}/history_
3. _POST https://myplatform.eu:8102/rap/Service('symbioteId')_   
    ***Request body:***   
    
    ```
    {
      "capability":
      [ 
        {
          "restriction1": “value1",
        },
        {
          "restriction2": “value2",
        },
        …
      ]
    }
    ```
#### Push feature

Applications can receive notifications from resources, through SymbIoTe RAP WebSocket.
``
Client shall open a WebSocket connection towards a Server at

```
ws://IP:PORT/notification
```

, where IP and PORT are the Interworking Interface parameters.

To subscribe (or unsubscribe) to resources you have to send a message to the WebSocket specifying:
```
{
  "action": "SUBSCRIBE" / "UNSUBSCRIBE"
  "ids": ["id1", "id2", "id3", ...]
}
```
Afterwards notifications will be automatically received by the application from the WebSocket.
