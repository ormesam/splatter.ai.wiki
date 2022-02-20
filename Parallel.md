## What is a Parallel?
The **Parallel** is a [composite](/ormesam/splatter.ai/wiki/Composite) node. It will execute each child in order and it's result depends on the children's results and the parallel mode.

## Parallel Modes

Parallels can have different modes, each mode produces a different result depending on the children's results. The node will return running unless the condition is met.

**ExitOnAnySuccess** - Returns success as soon as a child succeeds.

**ExitOnAnyFailure** - Returns failure as soon as a child fails.

**ExitOnAnyCompletion** - Returns the child's result if it is success or failure.

**WaitForAllToComplete** - Returns success when all children are no longer running.

**WaitForAllToSucceed** - Returns success when all children are successful.