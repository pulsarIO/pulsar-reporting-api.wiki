# Overview

Welcome to the Pulsar Reporting WiKi page!  Pulsar Reporting Framework is an open-source, extensible data visualization and reporting framework for Pulsar.  Designed for business intelligence on big data, Pulsar Reporting Framework provides the capability to create reports that give data experts and analysts real-time insights into their data.

Pulsar Reporting Framework provides a rich set of charting widgets and a visual reporting editor for user to easily create reports.  It has a robust data query engine which is open to many different types of data stores such as Druid.  With Pulsar Reporting Framework, user can quickly create multi-dimensional and interactive reports with drill-down and slice-and-dice capabilities.

# Features

* Real-time reports with automatic refresh
* Visual reporting editor
* Rich charting widgets: line, bar, histogram, pie, stack, geo maps, datatable, etc’
* Analytics API supporting both SQL and structured JSON queries
* Dynamic data source management
* Security and permission
* Druid Kafka extension
* AngularJS based UI framework, easy to integrate and extend
* Bootstrap based responsive design

# Why Pulsar Reporting Framework

Pulsar Reporting Framework complements Pulsar, an open-source, real-time analytics platform and stream processing framework. Pulsar generates huge amount of data and visualization is the best way to provide intuitive and meaningful insights into those data.  However, building dashboards and reports for big data from scratch is cumbersome and error-prone.  Pulsar Reporting Framework solves these problems by hiding the complex data processing and UI coding behind the scene, and allows user to create reports easily and quickly.

# Architecture
From bottom to top,
* Pulsar pipeline feeds real-time data into Kafka and the data is ingested into Druid.
* Pulsar Query Engine provides an abstract layer to access the data. Based on the time range of user query, it can be configured to retrieve data from Druid for real-time and near real-time query and from MOLAP for historical query.
* Pulsar Query Engine provides a RESTful interface which supports SQL and structured JSON queries.  
* Pulsar Data Visualization gets the data from the RESTful interface, builds different charts and displays them in the browser.

![](./wiki/images/pulsarreportingarch.jpg)

# Documentation

* [**Getting Started**](Getting Started) to get started and acquainted with Pulsar Reporting.
* [**Pulsar Reporting UI User Guide**](Pulsar Reporting UI User Guide) to get a deep understanding on the UI framework usage.
* [**Pulsar Reporting API User Guide**](Pulsar Reporting API User Guide) to get a deep understanding on the Pulsar Reporting API usage.

# Key Contributors

* Tony Ng
* Ken Wang
* Zhiyi Liu
* Rincon Miguel
* Qinhua Xing
* Xin Xu
* Julian Pan
* Xiaoming Zhang
* Rick Tao

# Acknowledgments
* Nemo Chen
* Sharad Murthy
* Xinglang Wang
* Grace Li
* Lisa Li
* Fiona Wang
* Dror Engel
* Victor Li
* Edward Jan
* Jiahong Han





 