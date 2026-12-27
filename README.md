# Log File Inspection Tool

A C program that reads a text log file and writes a report with the number of lines, words, characters and keyword occurrences (ERROR, WARN and INFO by default).

## Files

- `loginspect.c`: source code (a single file, no custom header files)
- `Zookeeper_2k.log`: test data from [LogHub](https://github.com/logpai/loghub/blob/master/Zookeeper/Zookeeper_2k.log)
- `report.txt`: report for the full log

## Compile and run

    gcc -std=c99 -Wall -Wextra loginspect.c -o loginspect
    ./loginspect

On Windows, run `loginspect.exe` instead of `./loginspect`.

Usage: `loginspect [input] [output] [keyword ...]`

With no arguments, it reads `Zookeeper_2k.log` and writes `report.txt`. Keywords are case-sensitive, matched as whole words, and may contain letters, digits or `_` (maximum 10).

## Sample input (`sample.log`)

```
2015-07-29 17:41:44,747 - INFO  [QuorumPeer[myid=1]/0:0:0:0:0:0:0:0:2181:FastLeaderElection@774] - Notification time out: 3200
2015-07-29 19:04:12,394 - INFO  [/10.10.34.11:3888:QuorumCnxManager$Listener@493] - Received connection request /10.10.34.11:45307
2015-07-29 19:04:29,071 - WARN  [SendWorker:188978561024:QuorumCnxManager$SendWorker@688] - Send worker leaving thread
```

## Sample output

Command: `./loginspect sample.log sample_report.txt`

```
===== LOG INSPECTION REPORT =====
Input file : sample.log

Lines      : 3
Words      : 30
Characters : 377

Keyword occurrences (case-sensitive, whole word)
  ERROR      : 0
  WARN       : 1
  INFO       : 2
```
