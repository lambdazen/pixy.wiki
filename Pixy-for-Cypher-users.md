This page introduces Pixy and Gremlin for Cypher users. The purpose of the section is to show that thinking in Cypher isn't much different from thinking in Gremlin+Pixy. To demonstrate this, we take queries from the Cypher documentation and translate them to Gremlin+Pixy. 

Every language has its strengths. Pixy's strength lies in its domain model and expressiveness. Gremlin's strength lies in the simplicity and power of the "step" abstraction. Cypher's strength lies in its readability and access to the database metadata. There are queries such as aunt and survivor in the [Pixy Tutorial](https://github.com/lambdazen/pixy/wiki/Pixy-Tutorial) that can not be converted to Cypher queries. Similarly, there are Cypher queries in this page that can not be translated to Gremlin. However, we will see that the overall approach to both Cypher and Gremlin+Pixy is the same. 

The queries in this chapter have not been tested for accuracy. So there may be mistakes. Please report any errors to pixy (at) lambdazen.com. 

The queries in this section are taken from the Cypher documentation on [Reading Clauses](http://docs.neo4j.org/chunked/milestone/query-read.html). 

### Getting all nodes

In Cypher:
```
START n=node(*)
RETURN n
```

In Gremlin (assuming the graph is g):
```groovy
g.V()
```

### Getting node by index

```
START n=node:nodes(name = 'A')
RETURN n
```

can be written as

```groovy
g.V('name', 'A')
```

### Getting edge by index

```
START r=relationship:rels(name = 'Andrés')
RETURN r
```

can be written as

```groovy
g.E('name', 'Andrés')
```

### Multiple start points

```
START a=node(1), b=node(2)
RETURN a,b
```

can be written as

```groovy
g.V('id', 1).as('a').transform({ g.V('id', 2) }).scatter().as('b').select(['a', 'b'])
```

The Gremlin query works by storing node(1) as 'a'. The next transform and scatter step essential performs a cross join on 'a' and 'b'. 

### Traversing an edge (both)

```
START n=node(3)
MATCH (n)--(x)
RETURN x
```

can be written as

```
g.V('id', 3).both()
```

We will not be using Pixy unless the pattern is complex. Also, we will not be naming nodes unless the RETURN clause includes more than one node. 

### Traversing an edge (out)

```
START n=node(3)
MATCH (n)-->(x)
RETURN x
```

can be written as 

```
g.V('id', 3).out()
```

### Accessing an edge

```
START n=node(3)
MATCH (n)-[r]->()
RETURN r
```

can be written as

```
g.V('id', 3).outE()
```

The outE step emits the edge, whereas the out step emits the other endpoint of the edge. 

### Traversing an edge by label

```
START n=node(3)
MATCH (n)-[:BLOCKS]->(x)
RETURN x
```

can be written as

```
g.V('id', 3).out('BLOCKS')
```

### Traversing an edge by one or more labels

```
START n=node(3)
MATCH (n)-[:BLOCKS|KNOWS]->(x)
RETURN x
```

can be written as

```
g.V('id', 3).out('BLOCKS', 'KNOWS')
```

### Knows someone who knows someone

```
START a=node(3)
MATCH (a)-[:KNOWS]->(b)-[:KNOWS]->(c)
RETURN a,b,c
```

We will finally start using Pixy for pattern matching. 

```
pt = new PixyTheory('''knows_knows(A, B, C) :- out(A, 'KNOWS', B), out(B, 'KNOWS', C). ''')

g.V('id', 3).as('a').pixy(pt, 'knows_knows($a, &b, &c)').select(['a', 'b', 'c']
```

The second line is the Gremlin query that invokes the Pixy rule defined in the first line. The Pixy rule is a PROLOG-style Horn clause corresponding to the MATCH clause. 

The Gremlin expression captures the start, and marks it using the *as step* as 'a'. The vertex is then fed into a Pixy query of knows_knows, where the first parameter $a is bound to 'a'. The second and third parameters are &b and &c, which represent outputs to named steps 'b' and 'c'. Note that all inputs are represented by $[step] or just $ for the input to the pixy step. Outputs are represented by &[step] or just & for the output of the pixy step. At the end of the pixy step, you will have matched b and c from a. The last step simply selects a, b, and c to be output. 

### Knows in 3 steps

```
START a=node(3), x=node(2, 4)
MATCH a-[:KNOWS*1..3]->x
RETURN a,x
```

can be written using Pixy and Gremlin as follows:

```
pt = new PixyTheory('''knows_in_three(A, B) :- outLoop(A, 'KNOWS', B, 3). ''')

g.V('id', 3).as('a').pixy(pt, 'knows_in_three($, &)').filter({it.id in [2, 4]}).as('x').select(['a', 'x'])
```

The MATCH clause is first set up in the Pixy rule knows_in_three. Here the outLoop relation ensures that there is a path of length less than or equal to 3 from A to B, given any A and B. 

The Gremlin expression then loads node 3, marks it as 'a', and passes it through Pixy to find matches for the second parameter (marked using &) based on the value of the input (marked using $). The output is then filtered by the ID for 2 and 4. This logic can also be moved into Pixy. Finally, the output is marked as 'x' and both 'a' and 'x' are selected as per the RETURN clause. 

### Optional match

```
START a=node(2)
MATCH a-[?]->x
RETURN a,x
```

This is a little tricky when we are returning nodes. Since there is no concept of null in Pixy, it handles optional joins to look up attributes more cleanly than optional joins to lookup vertex objects. However, we can model and optional_match relationship to return a if it has no outgoing edge. 

```
pt = new PixyTheory('''optional_match(A, B) :- out(A, B). \
                       optional_match(A, B) :- not(out(A, B)), B = A. ''')

g.V('id', 2).as('a').pixy(pt, 'optional_match($a, &x)').select(['a', 'x'])
```

The output of this will have x = a if the join failed. In the future, Pixy may introduce something like null to capture missing matches. 

## Optional match on label

```
START a=node(3)
MATCH a-[r?:LOVES]->()
RETURN a,r
```

This query is similar. 

```
pt = new PixyTheory('''optional_match(V, E) :- outE(V, 'LOVES', E). \
                       optional_match(V, E) :- not(outE(V, 'LOVES', E)), E = A. ''')

g.V('id', 2).as('a').pixy(pt, 'optional_match($a, &x)').select(['a', 'x'])
```

The output of this will have x = a if the join failed. 

## Diamond pattern

```
START a=node(3)
MATCH (a)-[:KNOWS]->(b)-[:KNOWS]->(c), (a)-[:BLOCKS]-(d)-[:KNOWS]-(c)
RETURN a,b,c,d
```

can be written as

```groovy
pt = new PixyTheory('''diamond(A, B, C, D) :- out(A, 'KNOWS', B), out(B, 'KNOWS', C), both(A, 'BLOCKS', D), both(D, 'KNOWS', C). ''')

g.V('id', 3).as('a').pixy(pt, 'diamond($a, &b, &c, &d)').select(['a', 'b', 'c', 'd'])
```

### Shortest path

```
START d=node(1), e=node(2)
MATCH p = shortestPath( d-[*..15]->e )
RETURN p
```

This is not supported in Pixy/Gremlin. However, the functionality of graph algorithms belongs in [Furnace](https://github.com/tinkerpop/furnace/wiki), and can be imported into Gremlin and Pixy in the future. 

### Expressions

```
START n=node(3, 1)
WHERE (n.age < 30 and n.name = "Tobias") or not(n.name = "Tobias")
RETURN n
```

can be written as

```
g.V('id', 1).filter({ (it.age < 30 && it.name.equals('Tobias')) || (!it.name.equals('Tobias')) })
```

Since Gremlin is based on Groovy/Java, it can pretty much do any type of filtering on the nodes. Index lookups however should directly be coded in the E() and V() steps. 

Note that the above query only picks up the node with ID 1. This is because Gremlin doesn't naturally support UNIONs. You can use something like this to work around this: [1, 3]._().scatter().transform({ g.V('id', it)}).scatter(). The previous Gremlin expression sends 1 and 3 in a pipe and transforms it to the vertices with ID 1 and 3. The two scatter() steps convert lists to objects in the pipe. 

As noted in the Cypher manual, it is generally not a good practice to address nodes by their ID. Nodes should be accessed by their properties. For this reason, we will use the expression g.V(...) to represent the start of an expression that matches multiple nodes some property value. 

### No edge to a vertex

```
START persons=node(*), peter=node(2)
WHERE not(persons-->peter)
RETURN persons
```

can be written as

```
pt = new PixyTheory('''doesntKnow(A, B) :- not(out(A, B)). ''')

g.V('id', 2).as('peter').transform({ g.V() }).scatter().as('person').pixy(pt, 'doesntKnow($, $peter)').select(['person'])
```

Here the first transform step outputs all the vertices to get combinations of person and peter, which then go through the doesntKnow relationship. 

### Counting friends and friend-of-friends

```
START me=node(1)
MATCH me-->friend-->friend_of_friend
RETURN count(distinct friend_of_friend), count(friend_of_friend)
```

can be written as

```
pt = new PixyTheory('''fof(A, C) :- out(A, 'friend', B), out(B, 'friend', C). ''')

fofMap = [:] // will have size() == count(distinct friend_of_friend)
total = 0; // will be count(friend_of_friend)

g.V('id', 1).as('a').pixy(pt, 'fof($, &)').groupCount(fofMap).sideEffect({total++})
```

The groupCount() step creates a map of available friend-of-friends and the number of paths to that person. The sideEffect() step does a dumb increment on each hit. 

The grouping, ordering and counting steps are procedural by nature. These are better fits for Gremlin than Pixy. Furthermore, Gremlin's step abstraction lets you do any number of groupCounts, like say maintaining the number of friend_of_friends per friend in a map. This is possible in Cypher as well, but requires multiple queries. 

## Number of outgoing edges

```
START n=node(2)
MATCH (n)-->(x)
RETURN n, count(*)
```

can be written as

```groovy
m = [:]
g.V('id', 2).as('n').transform({ it.out().size() }).as('count').select(['n', 'count'])
```

This query works by executing the out() inside a transform and finding out the size() of the list. 

## Sum of a property

```
START n=node(2,3,4)
RETURN sum(n.property)
```

can be written as

```groovy
total = 0;
g.V(...).sideEffect({total += it.property})
```

## Distinct counts of properties

```
START a=node(2)
MATCH a-->b
RETURN count(distinct b.eyes)
```

can be written as

```
m = [:] // the size() is count(distinct b.eyes)

g.V('id', 2).out().groupCount(m, {it.eyes})
```

## Order by descending

```
START n=node(3,1,2)
RETURN n
ORDER BY n.name DESC
```

can be written as

```
g.V(...).order({ it.b.name <=> it.a.name })
```

## Skip and limit

```
START n=node(3, 4, 5, 1, 2)
RETURN n
ORDER BY n.name
SKIP 1
LIMIT 2
```

can be written as

```
g.V(...).order({ it.a.name <=> it.b.name })[1..2]
```

# Wrap up

The overall approach to translate Cypher queries to Gremlin/Pixy can be summarized as follows:

- Write the START clause as g.V(...)
- Do simple MATCH-es using in/out/both steps and complex matches using Pixy queries and rules
- Perform WHERE checks either inside Pixy's rules or in Gremlin's filter closures
- Access properties and labels using Gremlin's key steps (such as it.name) and transform closures
- Use select() to capture the RETURN values
- Use order() to handle ORDER BY
- Use sideEffect() and groupCount() to perform counts, sums, totals, etc
- Use ranges [min..max] to handle SKIP and LIMIT

For a proper introduction to Pixy, you should go over [Gremlin documentation](https://github.com/tinkerpop/gremlin/wiki) and then the [Pixy Tutorial](https://github.com/lambdazen/pixy/wiki/Pixy-Tutorial). 