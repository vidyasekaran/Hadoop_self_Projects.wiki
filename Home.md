Welcome to the Hadoop_self_Projects wiki!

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







------------------------------------------------------

Data Lake Development with Big Data by Pradeep Pasupuleti; 
Beulah Salome Purra Published by Packt Publishing, 2015 
https://www.safaribooksonline.com/library/view/data-lake-development/9781785888083/ch01.html
-------------------------------------------------------
The Enterprise Big Data Lake by Alex Gorelik Published by O'Reilly Media, Inc., 2017 
https://www.safaribooksonline.com/library/view/the-enterprise-big/9781491931547/ch03.html
