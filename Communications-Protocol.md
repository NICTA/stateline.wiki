# Communications Protocol

This is the specification for all messages sent in Stateline.

## Message Structure

All messages in Stateline has the following structure:

* Zero or more frames containing the ADDRESS, followed by
* An empty frame that acts as a SEPARATOR, followed by
* A single frame containing the MESSAGE TYPE, followed by
* One of more frames containing the DATA.

All frames contain ASCII strings unless otherwise stated.

## Message Types

There are five different types of messages in Stateline:

### HELLO Message

A HELLO message MUST be sent from a Stateline minion to the worker before it can receive work. It MUST have the following format:

* There is no ADDRESS.
* The MESSAGE TYPE is the character "0".
* The DATA consists of a single frame containing either:
   * The empty string. This indicates that the worker can do all job types.
   * A string containing two colon separated numbers. The first number indicates the lowest job type number that it can do (i.e. the include lower bound). The second number indicates one more than the highest job type number that it can do (i.e. the exclusive upper bound).

The minion MUST be able to perform all the job types that it indicated in the DATA.

**Example 1**:
```
+-+---+-+
| | 0 | |
+-+---+-+
```

This represents a HELLO message from a minion who can do any job type.

**Example 2**:
```
+-+---+-----+
| | 0 | 1:3 |
+-+---+-----+
```

This represents a HELLO message from a minion who can do job types 1 and 2.

### HEARTBEAT Message

A HEARTBEAT message SHOULD be sent periodically from both worker to the delegator and delegator to the worker. It MUST have the following format:

* The ADDRESS contains the worker or the delegator socket identity.
* The MESSAGE TYPE is the character "1".
* There is no DATA.

**Example**:
```
+------+-+---+
| 6BA1 | | 1 |
+------+-+---+
```

This is a HEARTBEAT message from a worker or delegator.

### REQUEST Message

A REQUEST message MUST be sent from a requester to a delegator when the requester wants a job done. It MUST have the following format:

* The ADDRESS contains two frames. The first frame is the requester socket identity. The second frame contains the ID of the batch.
* The MESSAGE TYPE is the character "2".
* The DATA contains two frames:
   * The first frame is a colon-separated list of strings representing the job types that are used for this job.
   * The second frame contains any job related data that needs to be passed to the worker.

**Example**:
```
+------+---+-+---+-------+-----------+
| 5AEF | 6 | | 2 | 1:2:3 | 12.5,11.5 |
+------+---+-+---+-------+-----------+
```

This represents a REQUEST message from a requester called "5AEF". The batch ID is 6. The job types that the requester wants done are 1, 2 and 3. The data that will be sent to every minion doing these jobs will be "12.5,11.5".

### JOB Message

When the requester sends a REQUEST message to the delegator, a JOB message MUST be sent from a delegator to the worker for every job type in the REQUEST message. It MUST have the following format:

* There is no ADDRESS.
* The MESSAGE TYPE is the character "3".
* The DATA contains three frames:
   * The first frame is the job type.
   * The second frame is a unique ID for the job.
   * The last frame contains the same job related data as in the last frame of the REQUEST message.

TODO: something about load balancing?
TODO: something about the unique ID being unique?

**Example**:
```
+-+---+---+----+-----------+
| | 3 | 1 | 12 | 12.5,11.5 |
+-+---+---+----+-----------+
```

This represents one JOB message that would be sent from a delegator receives the example REQUEST message in the previous section. This job is for job type 1 and has a unique ID of 12. The data is "12.5,11.5", which is the same as the REQUEST message.

### RESULT Message

A RESULT message SHOULD be sent from the minion once it has finished its work for a particular JOB message. It MUST have the following format:

* There is no ADDRESS.
* The MESSAGE TYPE is the character "4".
* The DATA contains two frames:
   * The first frame is the same unique ID as the second frame of the JOB message.
   * The second frame contains the result of the work which will passed back to the requester.

**Example**:
```
+-+---+----+------+
| | 4 | 12 | 46.0 |
+-+---+----+------+
```

This represents a possible RESULT message that may be sent from a minion after it receives the example JOB message from the previous section. The unique ID is 12 and the result is "46.0".