Follow our discussion at [issue-151](https://github.com/coniks-sys/coniks-go/issues/151).

CONIKS requires an auditing protocol to detect server's equivocation. CONIKS servers broadcast STRs to auditors to validate the hash chain while clients ensure the STRs consistency by querying those auditors. To prevent a malicious server colluding with auditors, the client needs to query STRs from multiple auditors. Thus, we need to maintain a network of auditors who continuously validate every server's STRs and answer query from clients. 

We propose an alternative approach to auditing CONIKS's server by using [Ethereum](https://www.ethereum.org/).