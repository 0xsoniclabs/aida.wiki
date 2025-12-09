When a specific sequence of database operations causes a panic or an error, that sequence (the trace) is often massive and contains thousands of irrelevant operations. The Delta Debugger applies reduction strategies to strip away unnecessary operations while ensuring the resulting smaller trace still reproduces the original failure.

## Use Cases

The first step in delta debugging is to obtain a Delta Log. This is a text file containing every operations performed on StateDB. If a crash happened when you are running `aida-vm`, `aida-vm-sdb`, or `aida-stochastic-sdb`, you can add the `--delta-log` flag to the respective tool to generate a delta log. 

```
./build/aida-vm 
    --delta-log /path/to/delta.log \
    --vm-impl lfvm \
    --aida-db <db> \
    --chainid 250 \
    <blockNumFirst> <blockNumLast>
```

```
./build/aida-vm-sdb substate \
    --delta-log /path/to/delta.log \
    --db-impl carmen \
    --db-variant go-file \ 
    --aida-db <db> \
    <blockNumFirst> <blockNumLast>
```

```
./build/aida-stochastic-sdb replay \
    --delta-log /path/to/delta.log \
    --db-impl geth \
    --db-variant pebble \ 
    <simulation-length> <stats.json>
```

![capturing-the-trace](https://github.com/user-attachments/assets/b51050b3-0f9d-410e-8679-449b41c8c9b7)

## Running the Delta Debugger

Once you have the trace file, you can use the `aida-delta-debugger` tool to minimise it. The debugger reads the trace and attempts to remove operations while checking if the failure persists. More details can be found in the Reduction Strategies below.

**Example:**
```
./build/aida-delta-debugger \
    --trace-file ./trace.log \
    --output ./minimized.log \
    --db-impl carmen \
    --carmen-schema 5
```

- `--trace-file`: Path to the delta log generated
- `--output`: Path where the minimised trace will be saved
- `--db-impl`: Must match the DB implementation used when the error was recorded

![minimising-the-trace](https://github.com/user-attachments/assets/b804be9c-5ebf-477e-8100-75f88c6a18a9)

## Reduction Strategies 

**1. Binary Search**

This strategy assumes that the state necessary to trigger the bug might only be established by operations appearing later in the trace, so it attempts to cut off the beginning. It performs a binary search to find the latest possible start index `N` such that the trace `ops[N:]` still reproduces the failure. The system defines a start and end index and tests the trace starting from the midpoint. If the trace from mid fails (reproduces the bug), the window moves forward to discard more of the prefix. Conversely, if it passes (the bug is lost), the window moves backward to recover the necessary context.

**2. AddressReduction**

This strategy assumes that many contracts touched in the trace are unrelated to the specific interaction causing the bug. It attempts to remove all operations associated with specific contract addresses by first identifying all unique contracts in the current trace. The minimizer iterates through various "sampling factors" (starting at 1/2 of addresses, then 1/3, etc.) and randomly selects a sample of addresses to exclude. It then constructs a candidate trace containing only operations not belonging to the excluded addresses, repeating this process multiple times to find a reducible set.

**Note:**  To maintain the structural validity of the trace during reduction, certain operations are marked as "Mandatory" and are never removed, regardless of the reduction strategy. These essential operations include `BeginBlock`, `EndBlock`, `BeginTransaction`, `EndTransaction`, `Snapshot`, and `RevertToSnapshot`.

## The Replay Engine

The validity of a reduction is determined by `replay_engine.go`, which iterates through the provided `TraceOp` list and translates string arguments from the trace (such as hex addresses and byte slices) into Go types. It then invokes the corresponding method on the `state.StateDB` backend, such as `SetState` or `GetBalance`. The tester wraps this execution in a panic recovery block. If the backend panics, the event is caught and interpreted as `outcomeFail`, indicating a success for the minimizer.