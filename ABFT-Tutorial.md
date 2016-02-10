In this tutorial, we will explore the technical implementation of our consensus protocol [name]. For ease of understanding, we will make use of 1 client, 4 nodes (alpha, beta, gamma and delta) and 2 instances (1 master and 1 backup)

**Some of the key points to remember:**
* At most **f = ⌊(N-1)/3 ⌋**  nodes (physical machine) are faulty, i.e. lower bound of (N-1)/3  e.g If Nodes (N) = 4, then faulty node (f) = 1
* 	
* Each node runs **f+1 protocol instances**. If nodes are 4, then faulty node (f) =1 and protocol instances will be 2

> For ABFT to correctly work it is important that the f + 1 instances receive the same client requests.

Async Byzantine Fault Tolerant Protocol
ABFT makes extensive use of coroutines and the async/await keywords in Python, and as such, requires Python version 3.5.0 or later.
After cloning the repo, from the root directory of the repo, install it:

`pip install -e .`

From here, you can play with the command-line interface:

`python -m abft.cli`

Or you can run the tests:

`python -m abft.test`


