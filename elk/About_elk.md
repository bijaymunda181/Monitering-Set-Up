## Elk
ELK Stack is a centralized log management and analysis tool used to collect, store, search, and visualize logs from multiple servers in one place.</br>

ELK stands for:
- E – Elasticsearch
- L – Logstash
- K – Kibana
It is commonly used by Linux administrators, DevOps engineers, and Cloud Support Engineers to monitor and troubleshoot servers and applications.</br>
## 1. Three components of ELK Stack

1. **Elasticsearch**</br>
Stores, indexes, and searches log data.</br>
Example: Search all SSH login failures across 100 Linux servers.</br>


2. **Logstash**</br>
Collects, processes, and transforms log data before sending it to Elasticsearch.</br>
Example: Read /var/log/secure, filter failed login messages, and forward them.</br>

3. **Kibana**</br>
Provides a web-based dashboard to visualize and analyze logs.</br>
Example: View SSH failures, HTTP errors, and application errors through graphs and dashboards.</br>

**Real-time example:**</br>
A user tries to SSH into a Linux server but gets permission denied.
1. The Linux server generates an authentication failure log.
2. Logstash collects the log.
3. Elasticsearch stores and indexes it.
4. You open Kibana and search for SSH authentication failures.
5. You identify which server is having login issues.

## 1. What is filebeat ?
Filebeat collect logs from multiple servers and forward it to the logstash server. It can collect Application logs, ssh failure logs, Authentication failure logs.

## 2. why do we use Filebeat if logstash can collect logs?
Logstash can read files directly, but installing filebeat on  multiple application is often more practical.</br>
Filebeat is lightweight and designed to monitor log files and forward new events.

## 3. Tell me the ELK data flow ?
1. Linux servers generate logs.
2. Filebeat read log files.
3. Filebeat forward logs to logstash.
4. Logstash process and filter the logs.
5. Elasticsearch stores and indexes the logs.
6. Kibana displays the logs through dashboards and visualization.

## 4.What is the difference between Elasticsearch and Logstash?
Elasticsearch stores, indexes, and searches data. Logstash collects, processes, transforms, and forwards data.

## 5.Why do we use Filebeat?
Filebeat is a lightweight agent that monitors log files and forwards events to Logstash or Elasticsearch.

## 6.What are the three stages of Logstash?
Input, Filter, and Output.

## 7.What is Grok?
Grok is a Logstash filter plugin used to extract structured fields from unstructured log messages.

## 8.What is an Elasticsearch shard?
A shard is a copy of an Elasticsearch index that allows data be distributed across nodes.

## 9.What is a replica?
A replica is a copy of a primary shard used for redundancy and search availability.

## 10.What are Elasticsearch Green, Yellow, and Red statuses?
Green means all shards are allocated, yellow means primary shards are allocated but some replicas are not, and Red means at least one primary shard is unallocated . 

## 11.Which port does Logstash Beats input commonly use?
5044

## 12.Which port does Kibana commonly use?
5610

## 13.How would you troubleshoot Kibana showing no data?
I will check the status of filebeat service, logstash input and output, Elasticsearch indices, kibana data view, timestamp, and selected time range.

## 14.What is ILM?Index Lifecycle Management automates index retention, rollover, and lifecycle transitions.
Index lifecycle management automate index retention, rollover, and lifecycle transitions.