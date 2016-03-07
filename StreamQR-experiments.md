StreamQR executes continuous SPARQL queries over RDF streams, using Query Rewriting over an ontology, to expand the original query.

The current implementation uses CQELS as RSP Query Processor, and kyrie as Query Rewriter.

## Running StreamQR

In order to execute StreamQR queries, you may first instantiate `StreamQR` as follows:

```
    val reasoner = new StreamQR(ontology)
```

Before running StreamQR queries, you will need to have an RDF stream running. We have a customizable stream of SSN observations, but you can also create your own stream, implementing the `rsp.engine.cqels.RspStream` class.

```
    val system=ActorSystem.create("rspSystem")    
    val ssw=system.actorOf(Props(new SsnStream(reasoner,streamURI,inputConfig)))
```

To register a query (the last parameter is true if rewriting is enabled):
```  
    reasoner.registerQuery(queryString, listener, enableRewriting)
    ssw ! StartStream
```

Finally to stop the stream:

``` 
    ssw ! StopStream
```

The listener, if used with Cqels, can be constructed as follows:

```
    val listener=new RspListener(new ConstructListener(reasoner.engine ){  
      def update(triples:TripleList):Unit=
        // code here
    })
```

## Experiments

The prepared experiments can be found and can be run in `rsp.engine.rewriting.Experiments`.
The experiments configuration can be modified in the `application.conf` file, under the `experiments.rsp`.
The main configuration parameters are the following:
* engine: either cqels or trowl.
* input.rate: the rate of the input streams, in ms.
* input.items: configures the type of elements in the stream, for every type there is an id (e.g. `tempObs` is a temperature observation), and a size, which indicates how many of these elements should be produced. 
* timeSpan: total time before stopping the input stream (in ms)
* registerQuery: true if queries shall be registered.
* queryIds: a list of query identifiers to be registered
* enableRewriting: true if rewriting will be performed
* ontology: path to the OWL ontology to use for rewriting.

The output of the experiments is simply: the total time span, the number of registered queries, the number of input data items, and the number of output data items.