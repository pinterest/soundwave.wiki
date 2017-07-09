ElasticSearch stores each instance as a document. The schema of the document can be extended by creating your own instance class inheriting from _EsInstance_ and factory class inheriting from _AbstractEsInstanceFactory_ . The factory class needs to implement the following method that returns your own EsInstance subclass

```
 public abstract EsInstance createFromEC2(Instance awsInstance) throws Exception;
```


In the properties file of the worker, set the factory class to be your own instance factory

```
instance_factory = com.pinterest.soundwave.aws.BasicEsInstanceFactory
```