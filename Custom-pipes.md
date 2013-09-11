Where possible, Pixy uses Pipes available in the Tinkerpop stack. Most of the classes in Pixy are responsible for generating the Pipes required to execute a Pixy query. The only classes in Pixy that are executed in runtime engine are *custom pipes* in the package com.lambdazen.pixy.gremlin. All these pipes are executed within the [Pipes Data Flow framework](https://github.com/tinkerpop/pipes/wiki). 

The custom pipes perform functions that are typically performed by the Prolog runtime engine. All the graph querying is done by existing Pipes. The reason for documenting the custom pipes is to ensure that Pixy users have full visibility into the responsibilities of all runtime components, and can directly use these pipes to test their functionality. 

### List of custom pipes

All classes mentioned in this section can be found in the com.lambdazen.pixy.gremlin package. 

1. CoalescePipe: This pipe takes one or more steps and a list of AsPipe objects to look up the first non-null object emitted by the named steps. To directly create this pipe you can use GremlinPipelineExt.coalesce(). The coalesce step is different from the back step in that it can access any 'as' step that occurs prior it, including steps in parent pipelines. 

1. PixyCutPipe: This pipe acts like a RangeFilterPipe corresponding to [0..0]. It also keeps track of whether/not an object was emitted and exposes a wasCut() method. Use GremlinPipelineExt.pixyCut() to directly add this pipe to a pipeline. 

1. PixyEvalPipe: This pipe takes a list of operations and a list of AsPipe objects. Every start into this pipe causes all the operations to be evaluate. You can think of the operations as a sequence of instructions in a stack-oriented programming language like Factor. The output of the pipe is the result of executing the operations. Some operations can access existing named steps, which is why the AsPipe objects are passed in. You can look at the toString() of a PixyPipe object corresponding to a Prolog rule with arithmetic/boolean expressions to better understand this class. Use GremlinPipelineExt.pixyEval() to directly add this pipe to a pipeline. 

1. PixySplitMergePipe: This is the most complex of the custom Pixy pipes and operates on a list of pipelines where each pipeline corresponds to a Horn clause. It works as follows. Every start into this pipe is fed into each child pipeline starting with the first one. Each child pipeline is exhausted for every start. Before feeding the start to the next child pipeline, the PixySplitMergePipe makes sure that not cut has been triggered. If a cut is triggered or all pipelines have fully processed the start, the PixySplitMergePipe processes its next start. You can use GremlinPipelineExt.pixySplitMerge() to directly add this pipe to a pipeline. 

One way to understand the PixySplitMergePipe is to think of it as a game-show host that reads out the same question to each participant, who can give 0 or more answers, and writes down all the answer to a "log". If anyone gets it right, i.e., a cut is triggered, the game show host moves to the next question. The list of questions corresponds to the inputs to the pipe and the answers written down in the log corresponds to the outputs. 
