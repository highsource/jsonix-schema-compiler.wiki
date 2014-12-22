# Introduction

The model structures schema components (namespaces, elements, attributes, types) in form of model components which can then be compiled as Jsonix mappings.

This document describes the elements of the schema model.

# Packages

The *package* is roughly equivalent to the schema namespace.

The package groups schema components which belong to the certain namespace. These components are typically:

* Global elements.
* Global types (complex and simple, for instance enumerations).

Each package has a name which is normally derived from the namespace URI. For instance `http://www.w3.org/1999/xlink` will result in `org.w3._1999.xlink`.

Since one logical schema may be defined in several files (via `xs:include` mechanism), the package is typically not associated with a certain file but with the target namespace.

# Types

TBD

## Classes

TBD

## Enums

TBD

## Built-in types

TBD

## List types

TBD

## Id and id reference types

TBD

## Wildcard types

TBD