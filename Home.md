# What is The Silent Net?

A very good question.

The Silent Net is a decentralized, distributed network (and unrestricted) network for the transferring of webpages, sites and documents. 

# The Silent Net Names
There are a few names for The Silent Net. The following list shows the acceptable names for the network:

1. The Silent Net
2. The Silent Network
3. The sNet
4. The sNetwork
5. TSN

The following names are due to the variation in version of The Silent Network.

1. The sNet 3 (or three)
2. The Silent Network Three
3. TSN3

# The Network's Structure

(See `terminology` below for definitions)

The first thing you need to know about The Silent Network's structure is that it is layered.
There is a trust hierarchy in place to allow simple validity checks to be made on domains as they're registered and when a domain's cIP is requested.

The structure is as follows:

## Top Level Nodes (TLNs)
### What are they?
Top Level Nodes are the most trusted nodes in the trust-hierarchy on The Silent Network.
### How many are there?
There are 1,024 (one-thousand-and-twenty-four) TLNs in The Silent Network Three.
### What does it do? / How does it work?
Each TLN is responsible for 1,024 SNs. The TLN's job is to validate the domain requests sent to it for the SNs it is responsible for. You can think of each TLN as an individual network in itself, it keeps a database of every cIP (and connected domains) on its network of SNs. If it can't find a requested domain in its database (known as a cIPc) then it asks another TLN to check its own network and so-on until it finds the domain information. Requests inside - an internal request - of a TLN's network (the AN and the BN are both located inside the same TLN) are responded to far quicker than an external request (the AN and the BN are located in different TLN networks) due to the simplicity of the request (and not having to find the domain information out from another TLN). If the external request is successful, the TLN stores the domain information inside it's domain cache with frequently requested external requests eventually being moved from the domain cache to the cIPc and subsequently creating a shared BN (or SN). 

Each TLN submits newly added domain information to the other TLNs to add to their domain cache (the cache speeds up external requests significantly) once every 24 hours (however each TLN submits at different intervals to prevent mass stress on the network during this process). 

Again, only frequent external requests authorise a domain's move from the domain cache to the TLN's cIPc. The domain information expires inside the domain cache after 12 hours of inactivity inside the TLN's network.

## Sub-nodes (SNs)
### What are sub-nodes?
A sub-node is actually either an a-node or a b-node, it is an umbrella term for both.
### How many are there?
There are 1,024 sub-nodes on each TLN (currently only allowing 1,048,576 sub-nodes on the entire network, although the amount of sub-nodes on each TLN may expand or the amount of TLNs may expand).
### A-nodes (ANs)
**What are a-nodes?**

An a-node is a type of sub-node that has solely access to The Silent Network but is unable to broadcast onto it (it is only able to view the sites on the network, but not broadcast - or host - its own site). 

**Why can't it broadcast its own site?**

This is usually down to port-blocking on the user's router (or by their ISP).

Some people like to have their router very secure and therefore block ports.

**What does it do? / How does it work?**

The a-node is essentially the client. It submits requests from the user to the HLNs which will in-turn respond accordingly. 

Let's say you wish to visit the site `snet://home.snet` on The Silent Net.

This is what would happen:
* The a-node checks its cIPs to see if the domain is stored there.
* If so, it connects to the b-node via the cIP and requests the site.
* If not then;
* The a-node sends the domain request to its TLN.
* The TLN find the domain information and returns the cIP from its cIPs.
* If there is no such domain, a screen will show asking whether you want to register the domain (however, you need to have a b-node to host the website).
* Otherwise, the a-node requests the site from the b-node via the cIP.
* If the request is successful, then the a-node then adds the domain information to its cIPs.
* The page is shown.

### B-nodes (BNs)
**What are b-nodes?**

A b-node is a type of sub-node. It is different from an a-node because it means that it is able to broadcast a site onto the network. The b-node acts the same as an a-node and is able to request websites and be used as a client to the network.

**What does it do? / How does it work?**

The b-node works in terms of client-wise the same as the a-node, so see the above information on that type of sub-node if you wish to learn how it requests websites and what the process is.

Otherwise, the b-node also serves as a webserver for the sNet protocol.


# Terminology

`cIP` - A cloaked IP address designed specifically for The Silent Network.

`cIPc` - A database of `cIPs`

`TLNs` - Top Level Nodes.

`SNs` - Sub-nodes, this is an umbrella term for a-nodes and b-nodes.

`ANs` - a-nodes.

`BNs` - b-nodes.