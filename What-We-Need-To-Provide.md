In order to execute an evaluation process, RRE requires three different inputs. This section details what they are and what is their role within the execution. 

## Corpus
We already described in the [Domain Model](Domain%20Model) section what is a corpus: it is the dataset/test collection which consists of representative data belonging to a given domain. One of the most important concern about each corpus we configure in RRE is the representativity of the dataset itself. This usually has a direct impact on the size, which should be not so small, and not so big.  

In some functional scenarios, where the system manages different entity kinds (e.g. cars and smartphones), RRE allows to provide more than one dataset.   

Although formally a dataset is provided in JSON files, the actual content depends on the target search platform.
Apache Solr datasets are provided using a plain JSON format (no JSON Update Commands!) while Elasticsearch uses the pseudo-json bulk format.   

![corpus](https://user-images.githubusercontent.com/7569632/42094841-48b69662-7bb1-11e8-9b49-943d2f9bd3a1.png)
