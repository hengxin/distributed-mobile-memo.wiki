## Overview
The description of the atomic register simulation algorithm is mainly based on two seminal papers: [Sharing Memory Robustly in Message-Passing Systems (ABD for short)](http://www.cse.huji.ac.il/course/2004/dist/p124-attiya.pdf) and [Dynamic Atomic Storage without Consensus (AKMS for short)](http://research.microsoft.com/pubs/80619/dynastore-podc09.pdf).
***
## Procedure _communicate_
The following statements are all excerpted from the paper _Sharing Memroy Robustly in Message-Passing Systems_. 
> "Procedure _communicate" is the basic primitive for communication in the atomic register simulation algorithm. 

> A processor use the "communicate" primitive to broadcast a message to all the processors and then to collect a corresponding ACK message from a majority of them.

> Procedure _communicate_ uses a simple _ping-pong_ mechanism. This mechanism ensures FIFO communication on each directd link in the network, and guarantee that at any time only on message is in transit on each link. Informally, this is achieved by the following rule: _i_ sends the first message on (i,j) and then _i_ and _j_ alternate turns in sending further messages and acknowledgments on (i,j).

***
## Atomic Register Simulation Algorithm
### Messages
This section is based on the paper AKMS. The algorithm uses four types of messages, arranged in two pairs, each consisting of a message and a corresponding acknowledgment. In the following, the type of the message is indicated by the first part of the message tuple: (Type, Key, VersionValue).

1. **(READ_PHASE, Key, null):** sent by both _writer_ and _reader_ to request the recent version of the Key; **(READ_PHASE_ACK, Key, VersionValue):** the corresponding acknowledgment, contains the sender's most updated version of the Key.

2. **(WRITE_PHASE, Key, VersionValue):** sent by the reader/writer to write VersionValue for the Key; **(WRITE_PHASE_ACK, null, null):** the corresponding acknowledgment.