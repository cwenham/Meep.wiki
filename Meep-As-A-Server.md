Meep can act as a fully functional HTTP or TCP server, and operates on the fundamental assumption that **every inbound connection attempt is itself a Message**. I.E.: it's not just that a client connection can request pages or Messages or send us Messages, but the fact of the attempt to connect is also a Message that goes into a pipeline, and that's how every client-server interaction begins in Meep.

So a Meep Message can be things like:

1. "It's now 12:05:25 UTC!"
2. "Motion was detected in your Main Hallway"
3. "David Byrne just posted 'How do I work this?' to the technical support forum"
4. **"Someone just tried to connect on port 7769"**

That means every HTTP or TCP service begins with &lt;Listen&gt; or &lt;TcpListen&gt; as a fountainhead, and the Messages they send downstream contain live connections that you can use to respond to the client.

This also means that the connections themselves can be filtered, batched and modified by any standard, custom or third-party Meep module as it moves through the pipeline (E.G.: route by the client's IP address or time of day, batch them into chunks within the timeout period so you can respond in bursts for efficiency, spread many requests or connections across multiple threads, and so-on). 

You can then prepare the responses to those connections using any standard, custom or third-party module. That might be a template processor, or a database lookup, or reading a file from disk, or fetching a resource from the network, or all of those things on multiple pipeline branches that are consolidated together for a single response.

The only thing you can't do with the live socket part of a connection Message is serialise it and send it to another Meep instance, because the open socket is tied to the host machine and instance that the client opened the socket to. At the very least, though, you can still send a connection Message over the wire anyway, it'll just deserialise with a dead socket. But all other contextual facts about the connection will be preserved, such as the client and host IP, connection time, etc., which can be useful if you want to offload end-of-cycle tasks like logging, metering, billing, and analytics.

## Message oriented load balancing

Since the live socket itself can't be routed to a different machine, you would instead use it to invoke a corresponding request to another server (which could run anything, from a standard server to another instance of Meep) and just relay the results back to the client. This is not the same as what a hardware load balancer can do, however, so the slave machines would see the connection coming from Meep. If the slave machine is running Meep, then it can serialise all the details of the request that are relevant and solve any issues with metadata about the connection, such as the HTTP referrer.