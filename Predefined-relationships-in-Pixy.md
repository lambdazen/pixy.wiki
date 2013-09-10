This page lists the predefined relationships in Pixy. 

### property/3

This corresponds to property(X, K, V) where X is either bound to a vertex or an edge. The key K must be bound to a String. The property value of the key K on element X will be looked up and unified with the V. 

The match will fail if the property with key K is not defined. 

### property/4

This corresponds to property(X, K, V, D) where D is the default value and the remaining parameters follow the semantics of property/3. The default value must be bound to a number, string or boolean. 

### label/2

This corresponds to label(E, L) where E is bound to an edge. The label of the edge E will be looked up and unified with L. 

### out/2

This corresponds to out(V1, V2) where there is an edge from V1 to V2. At least one of the vertices must be bound. 

### out/3

This corresponds to out(V1, L, V2) where there is an edge from V1 to V2 with a label matching L. At least one of the vertices must be bound. The label L must be bound as well to either a String or a List of Strings. 

### in/2, in/3, both/2, both3

Similar to out/2 and out/3

### outE/2

This corresponds to outE(V, E) where there is an edge E from V to another vertex. At least one of the vertex and the edge must be bound. 

### outE/3

This corresponds to outE(V, L, E) where there is an edge E from V to another vertex with label matching L. At least one of the vertex and the edge must be bound. The label L must be bound as well to either a String or a List of Strings. 

### inE/2, inE/3, bothE/2, bothE/3

Similar to outE/2 and outE/3. 

### outV/2

This corresponds to outV(E, V) where there the "out" end-point of the edge E is the vertex V. At least one of the vertex and the edge must be bound. 

### inV/2, bothV/2

Similar to outV/2

### outLoop/2

This corresponds to outLoop(V1, V2) where there is a path of outgoing edges from V1 to V2. At least one of the vertex and the edge must be bound. 

### outLoop/4

This corresponds to outLoop(V1, L, V2, M) where there is a path of outgoing edges from V1 to V2. At least one of the vertex and the edge must be bound. 

The label of the edges will match L which must be bound to either a String or a list of Strings. 

The loop limits M must be bound to either number indicating the maximum length of the path (inclusive) or a list of 2 numbers indicating the minimum and maximum length (both inclusive). 

### outLoop/3

This corresponds to outLoop(V1, L, V2) or outLoop(V1, V2, M) where the semantics of V1, V2, L and M are the same as outLoop/4.

### inLoop/2, inLoop/3, inLoop/4, bothLoop/2, bothLoop/3, bothLoop/4

Similar to outLoop/2, outLoop/3 and outLoop/4

### (is)/2, (=)/2, (bool)/1

These are internally used relationships to evaluate is, = and boolean expressions. 
