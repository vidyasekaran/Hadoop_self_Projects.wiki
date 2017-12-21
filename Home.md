Welcome to the Hadoop_self_Projects wiki!

Dec 21 2017
downloaded code from below site
https://github.com/knoldus/Lambda-Arch-Spark

setup sbt using below site
http://www.scala-sbt.org/1.0/docs/Installing-sbt-on-Linux.html

Created below directory and working inlocal
/home/guru/lambda/Lambda-Arch-Spark-master#
===================================================================================
https://blog.knoldus.com/2017/01/31/twitters-tweets-analysis-using-lambda-architecture/


=================

for Lambda architecture we need use below (Dec 21 2017)
Oryx 2 is a realization of the lambda architecture built on Apache Spark and Apache Kafka, but with specialization for real-time large scale machine learning. It is a framework for building applications, but also includes packaged, end-to-end applications for collaborative filtering, classification, regression and clustering

https://github.com/OryxProject/oryx

Tweet Analysis Using Lambda Architecture
Lambda architecture can help you process massive quantities of data — even on websites with tons of it, such as Twitter.

https://dzone.com/articles/twitters-tweets-analysis-using-lambda-architecture

-----------------------------------------------------
**# Starting the 1st project "DataLake" - Lambda architecture driven datalake**
Data Lake for Enterprises by Pankaj Misra; Tomcy John Published by Packt Publishing, 2017 

Books refered in https://www.safaribooksonline.com/library/view/data-lake-development/9781785888083/
Data Lake for Enterprises by Pankaj Misra; Tomcy John Published by Packt Publishing, 2017 


Comprehensive Concepts of a Data Lake                                        

The concept of a Data Lake in an enterprise was driven by certain challenges that enterprises were facing with the way the data was handled, processed and stored. Initially, all the individual applications in the enterprise, via a natural evolution cycle, started maintaining huge amounts of data themselves with almost no reuse in other applications in the same enterprise. These created information silos across various applications. As the next step of evolution, these individual applications started exposing this data across the organization as a data mart access layer over the central data warehouse. While Data Mart solved one part of the problem, other problems still persisted. These problems were more about data governance, data ownership and data accessibility, which were required to be resolved so as to have better availability of enterprise relevant data. This is where a need was felt to have Data Lakes which could not only make such data available but also store any form of data and process it so that data can be analyzed and kept ready for consumption by consumer applications. In this chapter, we will look at some of the critical aspects of a Data Lake and understand how it matters for an enterprise.

What is a Data Lake?                                        If we need to define the term Data Lake, it can be defined as a vast repository of a variety of enterprise-wide, raw information that can be acquired, processed, analyzed and delivered.A Data Lake acquires data from multiple sources in an enterprise in its native form and may also have internal, modeled forms of this same data for various purposes. The information thus handled could be any type of information, ranging from structured or semi-structured data to completely unstructured data. A Data Lake is expected to be able to derive enterprise-relevant meanings and insights from this information using various analysis and machine learning algorithms.

Relevance to enterprises                                        A Data Lake brings a variety of capabilities to the enterprise by centralizing the data. With data being centralized, the enterprise can tap into capabilities that have not yet been explored. This data can help enterprises with a lot more meaningful business insights when compared to any single system in the enterprise. Additionally, with a lot more advancements in Data Science and Machine Learning, a Data Lake can help with many more optimized operating models for the enterprise as well as specialized capabilities like predictive analysis, recommendations and so on for future growth. These are hidden capabilities and have never seen the light of day until this point as the so-called important data is out of reach from people who can see relevant insights to make or transform the business in a better way.

Once organisations have this clear definition of data and systems, they can leverage a lot of information with such mechanisms. Nowadays, one of the common ways to envisage this entire model of enterprise data is by building an enterprise-wide Data Lake responsible for capturing, processing, analyzing and serving this data to the consuming systems. Consistent knowledge of this central model can help the organisations with the following:Data Governance and LineageApplying machine learning and artificial intelligence to derive business intelligencePredictive Analysis, such as a domain-specific recommendation engineInformation traceability and consistencyHistorical Analysis to derive dimensional dataA centralized data source for all enterprise data results in data services primarily optimized for data deliveryHelping organizations take more informed decisions for future growth

--------------------------------------------------------------------------|
              -->| Data Acqusition Layer   |Batch Layer |                 |
Source system -->| Messaging Layer         |Speed Layer | Serving Layer   |
              -->| Data Ingestion Layer    |---------------------------   |
                 |                         |               Lambda Layer   |
                 | ------------------------------------------------------ |
                 |                         |   Data Storage Layer         |
                 |                         |                              |
---------------- |--------------------------------------------------------|
Data ingestion layer - ingest for processing and storage


Data Acquisition Layer - (apache nifi, apache flume)
Data Acquisition of Batch data using Apache Sqoop.
Messaging Layer  (Kafka) 
Data Ingestion Layer (Apache Flume, Apache Kafka, Apache Flink)
Batch Layer (MapReduce job)
Speed Layer (Spark streaming )
Serving Layer 

The serving layer could support various protocols for data delivery. All of these protocols could be classified as a push or a pull from a data consumer perspective.A serving layer must be able to consume the required data from the data lake’s data storage layer and deliver that data to the consuming application in adherence to the interface agreed.
-----------------------------------------------------------------------------------------------------------------------

Data Storage Layer (HDFS)
A fast ingestion layer is one of the key layers in the Lambda Architecture pattern. This layer needs to control how fast data can be delivered into the working models of the Lambda Architecture. Some of the key specifications of this layer are:It must be highly scalable with on-demand scalability to be able to scale based on varying load conditionsIt must be fault tolerant with both fail-safety (recovery) as well as fail-over (resiliency)This layer must be able to support multi-thread and multi-event executionThis layer must be able to quickly transform the acquired data structure into the target data formats as needed by the processing layers of the Lambda ArchitectureThis layer must ensure that all of the data delivered is in its purest form for further processing.

Batch layer - batch processing of ingested data

The batch processing layer of a Lambda Architecture is expected to process the ingested data in batches so as to ensure optimum utilization of system resources; at the same time, long-running operations may be applied to the data to ensure high quality of data output, which is also known as modeled data. The conversion of raw data to modeled data is the primary responsibility of this layer, wherein the modeled data is the data model that can be served by the serving layers of the Lambda Architecture. The primary specifications for this layer can be defined as follows:The batch layer must be able to apply data cleaning, data processing, and data modeling algorithms on the raw data ingestedIt must have mechanisms in place to replay/rerun the batches for recovery purposesThe batch layer must be able to support machine learning and data science based processing on the raw ingested data to produce high quality of modeled dataThis layer may also have to perform some other operations to improve the quality of the overall modeled data by de-duplication, detecting erroneous data, and providing a view of the data lineage

Speed layer - near real time data processing     
The speed layer needs to perform its operation in near real time on the received data message and hence it needs to access the storage that supports random access to be able to quickly look up the required information and write back the processed data.

---------------------------------------------------------------------------------------------------------------------- 

Data storage layer - store all data                                        The data storage layer is very eminent in the Lambda Architecture pattern as this layer defines the reactivity of the overall solution to the incoming event/data streams. As per the theory of connected systems, a system is only as fast as the slowest system in the chain. Hence, if the storage layer is not fast enough, the operations performed by the near-real-time processing layer would be slow, thus hampering the near-real-time nature of the architecture.In the overall Lambda Architecture, there are broadly two kinds of active operations on the ingested data: Batch processing and Near-Real-Time processing. The data needs for batch and Near-Real-Time processing are very different. For instance, a batch mode, in most cases, would need serial read and serial write operations, for which a Hadoop storage layer may suffice. However, if we consider Near-Real-Time Processing, which would need quick lookups and quick writes, Hadoop storage may not be the right fit. For supporting Near-Real-Time processing, it is required that the data layer supports some kind of indexed data storage.

Typical specifications for a storage layer in a Lambda Architecture can be summarized as given here:Must support both serial as well as random operations. Must be tiered based on the usage pattern with appropriate data solutionsMust be able to handle large volumes of data for both batch as well as near-real-time processingMust be flexible and scalable for multiple data structure storage.

Overall, high-level specifications for the data serving/delivery layer can be summarized as follows:It must support multiple mechanisms to serve data to the consuming applicationFor every mechanism supported for serving the data, there should be adherence to a contract in agreement with the consuming applicationIt must support merged views of both batch-processed and near real time processed dataIt must be scalable and responsive to the consuming applicationWith the serving layer having its key responsibility to serve the data out of the Data Lake, this layer may also optionally merge the data for enrichment. While these are primarily specifications of Lambda Architecture layers, there are other layers too such as data acquisition, messaging, and the data ingestion layer that feed the data into the Lambda Architecture for processing, which we will discuss later in this chapter.


Acquisition Layer

One of the key roles expected from the acquisition layer is to be able to convert the data into messages that can be further processed in a Data Lake; hence the acquisition layer is expected to be flexible to accommodate a variety of schema specifications. At the same time, it must have a fast connect mechanism to seamlessly push all the translated data messages into the data lake.

----------------------------------------------------------------------------------------------------------
Data --> connectors --> data parsing --> data transformation --> Message Publisher --> | ->Messaging Layer
                                                                 -----------------------------------------
                                                                         |
                                                                         |
                                                                     Local Buffer
----------------------------------------------------------------------------------------------------------
Messaging Layer using Apache Kafka

We have chosen Apache Kafka as the fitting technology to be used in messaging layer. This chapter delves deep into this technology and it's architecture in regards to Data Lake.

The messaging layer in Data Lake takes care of as mentioned in the bulleted list has a set of functions/capabilities:One of the core capabilities of this layer is it's ability to decouple both the source (producer) and destination (consumer).Ability to handle high-velocity messages of the order of hundreds of megabytes per second from each application server node.Ability to handle huge volumes of data of the order of terabytes to petabytes.Ability to deal with messages with very low latency under extreme throughput requirements.Ability to guarantee message delivery (durability) in an ordered fashion.Ability to supply the same message to multiple consumers with less hassle of doing so. In our context, supplying messages to Lambda Speed Layer (the speed layer within the Lambda Layer) and Data Storage Layer at the same time to do two different functions.Capability of data analysis to derive operational statistics. Ability to aggregate data coming from various sources and to do some analysis.Obviously, high performance with less hardware requirements (yes, indeed this is a requirement).Ability to perform bare minimum enrichment and transformation capabilities.

-----------------------------------------------------------------------------------------------------------
Data Ingestion Layer

Messaging Layer --> Message Consumer |                    |
                --> Message Consumer | Lambda Architecture|
                --> Message Consumer |                    |

--------------------------------------------------------------------------------------

Serving layer







------------------------------------------------------

Data Lake Development with Big Data by Pradeep Pasupuleti; 
Beulah Salome Purra Published by Packt Publishing, 2015 
https://www.safaribooksonline.com/library/view/data-lake-development/9781785888083/ch01.html
-------------------------------------------------------
The Enterprise Big Data Lake by Alex Gorelik Published by O'Reilly Media, Inc., 2017 
https://www.safaribooksonline.com/library/view/the-enterprise-big/9781491931547/ch03.html
