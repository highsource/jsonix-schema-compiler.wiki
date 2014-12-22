# Introduction

In the real world, schemas often depend on other schemas. For instance the [`OWS 2.0`](http://schemas.opengis.net/ows/2.0/owsAll.xsd) schema depends on the [`XLink 1.0`](http://www.w3.org/1999/xlink.xsd) schema.

Jsonix Schema Compiler supports a number of use cases where it needs to analyze the dependencies between the resulting Jsonix mappings. For instance:

* [[Generating Mapping Dependencies Property]]
* [[Including Dependencies of Other Mappings]]

In these use cases Jsonix Schema Compiler has to answer question like:

* What other mappings does the given mapping depend on?
* Which items in this mapping are required by some other mapping?

This document describes how mapping dependencies are calculated.

TODO