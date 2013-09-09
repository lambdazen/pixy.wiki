# Introduction

Pixy is a declarative graph query language that works on any [Blueprints-compatible graph database](https://github.com/tinkerpop/blueprints/wiki). The Blueprints API provides a common interface to over a dozen graph databases, including Neo4J, Titan, Infinite Graph, OrientDB, DEX and Bitsy. By leveraging the Tinkerpop software stack (Blueprints, Gremlin, Pipes), Pixy offers a portable, high-performance alternative to proprietary query languages like Cypher (Neo4J). 

Pixy enables complex pattern matching and logic programming on graph databases by translating PROLOG-style rules and goals to [Gremlin pipelines](https://github.com/tinkerpop/gremlin/wiki) that represent graph traversal operations. Queries in Pixy can also be seemlessly integrated into Gremlin expressions. The combination of Pixy and Gremlin gives the programmer the full power of two graph querying paradigms: graph pattern matching and graph traversal. 

Pixy is an open-source contribution from [LambdaZen](http://lambdazen.com), the maker of the [Bitsy Graph Database](https://bitbucket.org/lambdazen/bitsy/wiki/Home), licensed under the Apache 2.0. The project was motivated from the need for a portable graph query language based on pattern matching (rather than graph traversal) that allowed Bitsy apps to be ported to other databases, and vice-versa. Although all testing is done with Bitsy, the goal of this project is to be portable and vendor-neutral. You can report bugs using Pixy on any Blueprints-compatible graph database. Contributions (pull requests) from vendors or enthusiasts are welcome as well. 

# Features

- Support for domain models: You can create a "domain model" for your graph database consisting of PROLOG rules. Pixy provides a basic set of rules corresponding to Gremlin steps such as in, out, both, property, label and so on. The domain model can capture higher-level relationships specific to your database. The best way to understand the idea of a domain model is to go through the [Pixy Tutorial]. 

- Translation to Pipes: Pipes is the data flow framework 


## Advantages over pure Gremlin

The combination of Pixy and Gremlin offers the following advantages over "pure" Gremlin:

- Supports a sub-set of 

# Quick Start

## Embedding into a Maven

If you are using Maven, you can add the following dependency to your project:

```
<dependency>
  <groupId>com.lambdazen.bitsy</groupId>
  <artifactId>pixy</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
```

The project artifacts are hosted in the Sonatype OSS Maven Repository at https://oss.sonatype.org/content/groups/public/. You can configure this repository by following [these instructions](http://maven.apache.org/guides/mini/guide-multiple-repositories.html).

## Downloads

Coming soon...

