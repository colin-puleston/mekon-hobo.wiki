# The MEKON-HOBO Project #

This project provides Java-based software frameworks for building **ontology-driven applications**.

The project includes the following frameworks, with the latter being an extension of the former:

  * **MEKON:** <b>M</b>odels <b>E</b>mbodying <b>K</b>nowledge from <b>ON</b>tologies
  * **HOBO:** <b>H</b>ybrid models integrating <b>OB</b>jects and <b>O</b>ntologies

It also includes the following plug-ins for MEKON (and hence also for HOBO):

  * **MEKON-OWL:** Collection of OWL-based plug-ins for MEKON
  * **MEKON-JENA:** Jena/RDF-based instance storage/querying plug-in for MEKON
  * **MEKON-STARDOG:** Stardog/RDF-based instance storage/querying plug-in for MEKON
  * **MEKON-BASEX:** BaseX graph-DB-based instance storage/querying plug-in for MEKON

Plus the following GUI-based tools for MEKON/HOBO model developers:

  * **MEKON Model Explorer:**
  * **HOBO Model Explorer:**

The software has been developed by **Colin Puleston** at the School of Computer Science in the **University of Manchester**.


---

# Sub-Projects #

The MEKON/HOBO software is divided into the following individual sub-projects:

## MEKON ##

MEKON is a framework for the creation of ontology-driven applications, within which a set of **external knowledge sources (EKS)**, typically ontologies of some kind, together with associated **reasoning mechanisms**, are accessed via a generic in-memory **frames model (FM)**, and automatically mutating instantiations of that model. See [MEKON](MEKON.md) for details.

## MEKON Model Explorer ##

The MEKON Model Explorer GUI enables model developers to **browse MEKON FMs**, and to **explore the dynamic behaviour** of specific instantiations of those FMs.

## MEKON-OWL ##

MEKON-OWL provides **OWL-specific plug-ins** for MEKON (and hence for HOBO) enabling sections of the FM to be derived from **OWL ontologies**, and model-instantiations to be updated via **Description Logic (DL)** based reasoning. See [MEKON-OWL](MEKONOWL.md) for details. Also provides OWL/DL-based instance storage/querying plug-ins. 

## MEKON-JENA, MEKON-STARDOG, MEKON-BASEX ##

Sub-projects providing the instance storage/querying plug-ins for MEKON, based on the respective technologies.

## HOBO ##

HOBO is an extension of MEKON that enables the creation of **hybrid models**, wherein entities from a domain-specific Java **object model (OM)** are bound to corresponding entities from a MEKON **frames model (FM)**, enabling seamless integration between the OM and a set of **external knowledge sources (EKS)**, with updates to the model-instantiations being determined via both external **reasoning mechanisms** and internal **procedural processing** provided by the OM. See [HOBO](HOBO.md) for details.

## HOBO Model Explorer ##

The HOBO Model Explorer is a very thin layer that loads a specified **HOBO model** and invokes the MEKON Model Explorer for the resulting **frames model (FM)**. This enables the full exploration of both the composition and the dynamic behaviour of the **hybrid model**, both of which are fully manifested via the FM, whatever the original source.


---

# Documentation #

The following documentation exists for the Mekon-Hobo project:

  * [MEKON](MEKON.md), [MEKON-OWL](MEKONOWL.md) and [HOBO](HOBO.md) overview wiki pages
  * [MEKON/HOBO Introductory Tutorial](IntroductoryTutorial.md)
  * [Publications](Publications.md) on HOBO and hybrid modelling
  * [Javadoc](Javadoc.md) for MEKON, MEKON-OWL and HOBO


---

# What's in the Repository? #

This repository contains the following:

  * [Source code](SourceCode.md) for all sub-projects (including unit-tests)
  * [Demo](Demo.md) for MEKON and HOBO (OWL ontology + OM source code + configuration file)
  * [Libraries](Libraries.md) folder
  * [Javadoc](Javadoc.md)-generation folder
  * [Ant](Ant.md) build-script, for all sub-project + test code

