There are two main parts of developing network function using NFF-GO

1)  Packet processing graph construction

2)  Implementing user-defined functions inside processing graph

This chapter will cover first step: Packet processing graph construction

# System initialization and startup, error checking

Construction of packet processing graph (and also all side NFF-GO actions) should done between SystemInit and SystemStart function calls.

**SystemInit** - func SystemInit(args *Config) error - gets [configuration structure](https://godoc.org/github.com/intel-go/yanff/flow#Config) as a parameter. This structure can be nil or filled with required specification. Unset parameters will get default values. SystemInit initializes all NFF-GO internal structures as well as underline DPDK framework. SystemInit will return any errors at init stage. If an error happens inside DPDK initialization - first check that application is launched under sudo rights.

Following example will initialize NFF-GO system for using ten cores
```golang
config := flow.Config{
        CPUList: "0-9",
}
flow.SystemInit(&config)
```

**SystemStart** - func SystemStart() error - checks graph correctness and starts packet processing. SystemStart function uses infinite loop. This loop shouldn't be stopped other than using SystemStop or SystemReset functions, because otherwise all packet processing functions will continue working. SystemStart can be called inside new goroutine after graph construction.

Following example is the smallest possible example of application using NFF-GO
```golang
package main
import "github.com/intel-go/nff-go/flow"
func main() {
        flow.SystemInit(nil)
        flow.SystemStart()
}
```

All NFF-GO errors are returned silently as [NFError](https://godoc.org/github.com/intel-go/nff-go/common#NFError) type which contains message and error code. Developer can implement any error handler or use default one

**CheckFatal** - func CheckFatal(err error) - checks input error and if it exists prints error message and terminates whole network function.

Previous example can be extended to
```golang
package main
import "github.com/intel-go/nff-go/flow"
func main() {
        flow.CheckFatal(flow.SystemInit(nil))
        flow.CheckFatal(flow.SystemStart())
}
```

# Building packet processing graph

Packet processing graph is an oriented graph without cycles where vertexes are represented by Flow Functions (FF) and edges represent abstract packet flows. Packet flow is a path which connects two or more FFs. All meaningful NFF-GO applications should contain packet processing graph as a main processing engine. Construction of this graph is done between SystemInit and SystemStart functions.

FFs are added to packet processing graph by notation of "Set" functions. Note that graph construction is not thread safe, so "Set" functions should be called exactly sequential. Also note, that each flow function use at least one CPU core from the set of cores that was given to SystemInit. Exceptions are explicitly indicated.

## Input and output flow functions
Input flow functions don't have incoming packet flow. Instead they open outgoing new packet flow, get packets from external resources and place them in this packet flow. Vice versa output flow functions don't have outgoing packet flows. Instead they close incoming packet flow, get packets from it and send these packets outside network function. Will consider functions in pairs based on source of packets. (See below about specific capabilities - IP reassembly, statistic counters, jumbo frames).

### DPDK port
Using DPDK pool mode drivers is the fastest way for sending and receiving packets. Beforehand user should attach some NIC ports to DPDK drivers (TODO see Bare metal deployment). After this DPDK will sequentially number these ports and operating system and its tools will not see these ports anymore. Due to DPDK limitations only one application can use DPDK port simultaneously.

**SetReceiver** - func SetReceiver(portId uint16) (OUT *Flow, err error) - adds *receive* FF to building graph. It gets DPDK port as a parameter. SetReceiver adds several receive queues to the specified port based on NIC capabilities and scaling tasks, switches RSS (Receive Side Scaling) on. Also at least one send queue will be added to all receive ports to have an opportunity to answer ARP requests. Assigning multiple receives to one port is forbidden and will lead to an error.

**SetSender** - func SetSender(IN *Flow, portId uint16) error - adds *send* FF to building graph. It gets incoming flow and DPDK port number as parameters. SetSender adds several send queues to the specified port. It is allowed to assign several sends to one port. In this case they will be merged to one send and use one CPU core together.

Following example shows forwarding packets from zero DPDK port to first DPDK port
```golang
flow.SystemInit(nil)
inputFlow, _ := SetReceiver(0)
SetSender(inputFlow, 1)
flow.SystemStart()
```

### Operating system port
DPDK ports are fastest mean of receiving and sending packets, however in some situations it is impossible to use DPDK drivers (no DPDK at system, binding external drivers is forbidden, need to share ports for multiple applications). In these circumstances NFF-GO provides functions that will receive and send packets from standard OS interfaces.

**SetReceiverOS** - func SetReceiverOS(device string) (*Flow, error) - adds *receiveOS* FF to building graph. It gets OS device name as a parameter. SetReceiverOS tries to create raw socket connected with given interface. Assigning two receives to one device is undefined behavior.

**SetSenderOS** - func SetSenderOS(IN *Flow, device string) error - adds *sendOS* FF to building graph. It gets incoming flow and OS device name as parameters. SetSenderOS tries to create raw socket connected with given interface. Assigning two sends to one device is undefined behavior.

Following example shows forwarding packets from eth5 interface to eth7 interface
```golang
flow.SystemInit(nil)
inputFlow, _ := SetReceiverOS("eth5")
SetSenderOS(inputFlow, "eth7")
flow.SystemStart()
```
### AF_XDP
Currently this functionality is not supported. It will be supported after release of Linux 5.1.

### File
NFF-GO provides capabilities to dump packets to PCAP trace files and gets packets from PCAP files. These functions are not optimized for performance and should be used for debug purposes.

**SetReceiverFile** - func SetReceiverFile(filename string, repcount int32) (OUT *Flow) - adds *read* FF to building graph. It gets the filename of PCAP trace file and a number of reads from it as parameters. PCAP file will be read "number" times (or infinitely if number = -1). SetReceiverFile doesn't check for file existence at building stage. Instead there will be Fatal error after starting the system.

**SetSenderFile** - func SetSenderFile(IN *Flow, filename string) error - adds *write* FF to building graph. It gets incoming flow and filename of output PCAP trace file as parameters. Write will dump each packet from incoming flow to PCAP file.

"Second.pcap" file will contain four copies of "First.pcap" file after following example. (Note, that example will not finished after copying)
```golang
flow.SystemInit(nil)
inputFlow, _ := SetReceiverFile("First.pcap", 4)
SetSenderFile(inputFlow, "Second.pcap")
flow.SystemStart()
```
### Generating and stopping
Four functions are provided by NFF-GO for generating packets from nowhere and releasing them without sending or dumpling.

Family of generate functions: **SetGenerator**, **SetFastGenerator**, **SetVectorFastGenerator** will be described below in "User Defined Functions" section because they require user defined algorithm of generating packets.

**SetStopper** - func SetStopper(IN *Flow) error - adds *stop* FF to building graph. It gets incoming flow. Stop releases memory of each packet which arrives through incoming flow. Stop is internally implemented as merge with trash buffer. So any number of stops require only one CPU core for freeing trash buffer.

### KNI
TODO
**CreateKniDevice** -- gets virtual port, core not from YANFF set and name of device. Returns KNI device which can be used inside "*receive*" and "*send*" FFs.

## Graph manipulation functions
There are three functions for unconditional manipulating with packet flows:

**SetPartitioner** - func SetPartitioner(IN *Flow, N uint64, M uint64) (OUT *Flow, err error) - adds *partition* FF to building graph. It gets input flow and two integer numbers "N" and "N" as parameters. Partition opens new outgoing flow, incoming flow remains open. "N" packets which arrive through incoming flow are remained in this flow, following "M" packets are passed to the new opened flow, following "N" packets remain, etc. If exact numbers are not important it is better to use big values of "N" and "M" instead of small ones for performance reasons. For example it is better to use SetPartitioner(input, 300, 300) instead of SetPartitioner(input, 1, 1) to divide input flow to two parts with half number of packets each.

Following example shows dumping each 1000 packet to file instead of sending it further
```golang
flow.SystemInit(nil)
inputFlow, _ := flow.SetReceiver(0)
dumpFlow, _ := flow.SetPartitioner(inputFlow, 1000, 1)
flow.SetSenderFile(dumpFlow, "sample.pcap")
flow.SetSender(inputFlow, 1)
flow.SystemStart()
```

**SetCopier** - func SetCopier(IN *Flow) (OUT *Flow, err error) - adds *copy* FF to building graph. It gets incoming flow as a parameter. SetCopier opens new outgoing flow, incoming flow remains open. Each incoming packet is copied, original remains in incoming flow, copy is passed to new opened flow.

In the following example first DPDK port and eth7 OS devise sends equal packets outside
```golang
flow.SystemInit(nil)
inputFlow, _ := flow.SetReceiver(0)
OSFlow, _ := flow.SetCopier(inputFlow)
flow.SetSenderOS(OSFlow, "eth7")
flow.SetSender(inputFlow, 1)
flow.SystemStart()
```

**SetMerger** - func SetMerger(InArray ...*Flow) (OUT *Flow, err error) - adds *merge* FF to building graph. It gets variable number of incoming flows as a parameter. All incoming flows are closed, one new outgoing flow is opened. Each packet which arrives through one of the incoming flows is passed to output flow. Internally merge is implemented via changing output buffers of previous flow functions. It means that it doesn't require any computation - neither cores number nor performance penalties.

In the following example zero DPDK port will send any receiving packet twice
```golang
flow.SystemInit(nil)
inputFlow, _ := flow.SetReceiver(0)
copyFlow, _ := flow.SetCopier(inputFlow)
outputFlow := flow.SetMerger(inputFlow, copyFlow)
flow.SetSender(outputFlow, 0)
flow.SystemStart()
```
Note that the same effect will be with two sends and no merges because two sends to one DPDK port will be merged implicitly.

## Used defined functions
Instead of unconditionally receive, send and shuffle packets user can define its own algorithms for packet processing called User Defined Functions (UDF). UDFs are functions which deal with one packet or vector of packets in opposite to FFs which deal with packets flows. UDFs are defined by the developer and are inserted into packet processing graph with the help of special FFs. These FFs implicitly extract single packet or vector of packets from a flow and pass a pointer to it to the UDF as an argument. UDF type is strictly controlled by FF that adds it to a graph.

Developer can define any number of UDFs and pass them to corresponding FFs. UDF which is passed to FF will be applied to all packets which flow through this FF. Each piece of raw data will be automatically extracted from incoming flow, transformed to a packet and passed to UDF. After UDF this piece will be automatically passed next to specified flow, the developer should not worry about this. The developer can initialize, read and modify packet data inside UDF, but not delete them. SetStopper or HandleDrop should be used for these purposes.

All UDFs (except split) can proceed packets in vector mode. This means that UDF will receive a slice of packet pointers for SIMD processing as well as mask that controlled required packets.

All UDFs use additional context parameter (can be nil). This parameter is used for some global environment and is passed to UDF as well as packet data. Context is an interface defined by developer, which should have Copy and Delete methods. Copy method is called before any FF cloning to make sure that all clones will have separate copies of context. Delete method is called after stopping any clone at its context.

All UDFs (and also some functions described above) can be cloned. See this in TODO

### Partitioning flow

Besides unconditional *partition* FF, NFF-GO provides two conditional UDFs for partition a flow.

**SetSeparator** - func SetSeparator(IN *Flow, separateFunction SeparateFunction, context UserContext) (OUT *Flow, err error) -  adds *separate* FF to building graph. It gets input flow, UDF which returns Boolean value and context. SetSeparator opens new outgoing flow for rejected packets (incoming flow remains open). Each packet which arrives through incoming flow remains in it if it is accepted (UDF returns true) and is sent to new opened flow if it is rejected (UDF returns false)

TODO ...

-   **SetSplitter,** "*split*" FF gets input flow, UDF "SplitFunction", which returns an unsigned integer value which is treated as a number of next flow, and the number of output flows. FF creates requested a number of output flows. Each packet which arrives through input flow is sent to one of the created flows based on its UDF output value. Input flow is closed.

### Handling packets

-   **SetHandler,** "*handle*" FF gets input flow and UDF "HandleFunction". Each packet which arrives through input flow is
    handled inside UDF and then passed next through input flow. If the developer needs to drop some packets while processing he can pass  UDF "SeparateFunction" instead of "HandleFunction". In this case, all packets which have "reject" UDF return value will be automatically dropped and only accepted packets will be passed next through input flow.

### Generating packets

 "*generate*" FF gets UDF "GenerateFunction" which receives an empty packet at each iteration and fills it according to developer requirements, target speed measured in packets per second. If this speed is equal to zero function will issue a packet when UDF is ready otherwise it will be cloned to achieve requested speed. The function creates output flow, then each packet that is issued by UDF is passed to created flow.

-   HandleFunction: gets packet pointer and context. Returns nothing
    -   Can be used in "*handle*" FF, "*generate*" FF (packet is empty)
-   VectorHandleFunction: gets slice of packet pointers, number of packets in slice and context. Returns nothing
    -   Can be used in "*handle*" FF, "*generate*" FF (packets are empty)
-   SeparateFunction: gets packet pointer and context. Returns bool
    -   Can be used in "*separate*" FF, "*handle*" FF
-   VectorSeparateFunction: gets slice of packet pointers, slice of
    output bools, number of packets in slice and context. Returns
    nothing, fills output bool parameter
    -   Can be used in "*separate*" FF, "*handle*" FF
-   SplitFunction: gets packet pointer and context. Returns number of output flow
    -   Can be used in "*split*" FF

# Next
The next step is implementing chosen user-defined functions. It should be done according to particular tasks with the help of provided helper functions - see chapter [Helper API](https://github.com/intel-go/nff-go/wiki/Helper-API)