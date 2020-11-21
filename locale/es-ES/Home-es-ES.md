- [Overview](#overview)
  * [Credits](#credits)
  * [Contributions](#contributions)
- [DHIS2 Requirements](#dhis2-requirements)

Español
## Overview

Welcome to the *MetaData Synchronization* (MDSync) user manual

If you work within the DHIS2 ecosystem, you are already aware that each instance of DHIS2 is a self-contained environment, and sharing data and metadata across multiple implementations can be a challenging and laborious process. 

MetaData Sync is a DHIS2 application that has been conceived and designed to simplify and automate the process of sending data and metadata from one DHIS2 instance to one or several other DHIS2 implementations, however different they might be. 

This tool will save you a lot of time and effort syncing data and metadata between diverse DHIS2 instances.

![Intro/eng.png](Intro/eng.png)

*MD Sync* can synchronize:

- Metadata
- Events
- Aggregated data

***
<img align="left" width="32" height="32" src="icons/warning.png">

*An instance running MD Sync can send data towards other instances (push) or retrieve data from other instances (pull). In this document we assume that we are configuring a the local instance to push data toward other instances*

***

Through this guide you will learn how to install and use it in your processes. 

First, a quick overview of this guide:

- [Instance Configuration](Instance-configuration-Basics) you will learn how to setup the destination instance
- [Mapping](Mapping-DHIS2-instances) is a great feature that allows you to synchronize data between instances with different metadata.
- The synching chapter is a comprehensive guide to learn how to create synchronization processes for aggregated data, events and metadata.
- Finally the [rules section](Synchronization-Rules) explains how to save and schedule synchronizations.
- [History](History) is about keeping track of the synching operations you have made.

    The typical setup and use workflow with Metadata Sync involves these steps, and requieres different roles: Sysadmin, DHIS admin, MDSync configurator and MDSync *run-only user*

  
<img src="Intro/workflow.png" width="auto" height="480">

With this diagram in mind now this main panel will make sense for you

![Intro/Untitled.png](Intro/Untitled.png)

### Credits

This work has been funded by the [Global Malaria Programme of WHO](https://www.who.int/malaria/en/). If you like it, please contact them to say thanks ;)

### Contributions

Like every other EyeSeeTea software, this is open source (GNU General Public License v3.0) Use it at your own responsibility as much as you want.

The source code is [available at github](https://github.com/EyeSeeTea/metadata-synchronization) We are very happy to receive any contribution, so please if you have yours, don't hesitate to send us your code. 

## DHIS2 Requirements

MetaData Synchronization is compatible with DHIS2 V2.30 to 2.34