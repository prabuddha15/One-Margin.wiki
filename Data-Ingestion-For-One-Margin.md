# Data Ingestion For One-Margin

## Designer & Developer : Prabuddha Basu 

Data ingestion for **One-Margin** is centered around **Apache Kafka**. Kafka topic(s) would be used to publish all incoming data from external systems like Credit Risk. Market Risk, Firm wide Forecasting Platform. Kafka Connect API are leveraged to consume data from Kafka and ingest into HDFS. Below are some key decisions made in ingestion design: 

1. The data from external systems should be staged as it is into HDFS during ingestion. This gives flexibility for reruns where source data need not to be ingested again. It also brings in more agility in lower environments when it comes to testing. 
1. The data would be transformed to a country risk model as part of business processing. 
1. It would support data feeds in the form of files or database tables. 
1. Data feeds ingested would be tracked by versions. New versions of a particular data feed would be created during re runs . 
1. There would be meta data driven approach to on board existing and future feeds 
1. Hbase would be used to store meta data and other configuration data 
1. For now there is no difference between position and reference data - both will follow the same ingestion strategy.
1. Database feeds would be consumed at composite context level as they are consumed today. However there would be a mechanism to switch to supply level if required. 

### Ingestion Process High Level Diagram:

![](file:///C:/A_Prabuddha_Study/Green_Card_MPhasis/2340929PrabuddhaBasuGreenCard/RFE_Document/2019_RFE/MISC/Untitled.png)

### Kafka Connect High Level Diagram (HDFS Sink Connector)
