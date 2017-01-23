Follow our discussion at [issue-151](https://github.com/coniks-sys/coniks-go/issues/151).

CONIKS requires an auditing protocol to detect server's equivocation. CONIKS servers broadcast STRs to auditors to validate the hash chain while clients ensure the STRs consistency by querying those auditors. To prevent a malicious server colluding with auditors, the client needs to query STRs from multiple auditors. Thus, we need to maintain a network of auditors who continuously validate every server's STRs and answer query from clients. 

We propose an alternative approach to auditing CONIKS's server by using [Ethereum](https://www.ethereum.org/).

#Architect

[EthIKS](http://fc16.ifca.ai/bitcoin/papers/Bon16a.pdf) proposed implementing CONIKS server as an Ethereum smart contract. If we consider Ethereum blockchain as an immutable log, there is no need for auditing protocol since the malicious server cannot equivocate transactions in the blockchain log.

However, we think that maintaining the whole CONIKS server inside the blockchain is very costly. It also makes the system depends too much on Ethereum (what if Ethereum collapses in the future).

Instead, we think publishing **only the STR** to the blockchain is enough for the auditing purpose. Thus, the CONIKS server now become ![](http://imgur.com/qRYA0LZ)