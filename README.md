Lab 2 — Logical Clocks and Replication Consistency

Student: Sanzhar Duisekeshev

This project implements a 3-node replicated key-value store using Lamport clocks and last-writer-wins (LWW) conflict resolution.

Nodes

Node A — port 8000

Node B — port 8001

Node C — port 8002

Each node maintains local state, updates its Lamport clock on events, and replicates changes to peers.

Setup Instructions
1. Launch EC2 Instances

Create three Ubuntu 22.04 EC2 instances using the same key pair.

Node A

Node B

Node C

Security group rules:

SSH (22) from your IP

Custom TCP ports for nodes: 8000, 8001, 8002 (allow from the security group)

2. Connect to Nodes

SSH into each node:

ssh -i "your-key.pem" ubuntu@<NODE-PUBLIC-IP>

3. Install Python 3
sudo apt update
sudo apt install -y python3

4. Upload Code

Upload node.py and client.py to each node (via scp, WinSCP, or git clone).

5. Start Nodes

Use private IPs to connect inside the VPC. Example commands:

Node A:

python3 node.py --id A --port 8000 --peers http://<Node-B-IP>:8001,http://<Node-C-IP>:8002


Node B:

python3 node.py --id B --port 8001 --peers http://<Node-A-IP>:8000,http://<Node-C-IP>:8002


Node C:

python3 node.py --id C --port 8002 --peers http://<Node-A-IP>:8000,http://<Node-B-IP>:8001

6. Verify Connectivity

From Node A, test Node B and Node C:

nc -vz <Node-B-IP> 8001
nc -vz <Node-C-IP> 8002

7. Use the Client

Perform PUT/GET operations:

python3 client.py --node http://<Node-A-IP>:8000 put x 1
python3 client.py --node http://<Node-B-IP>:8001 get x
python3 client.py --node http://<Node-C-IP>:8002 status


Scenario A: Node A delays replication to Node C by 2 seconds (DELAY_RULES in node.py).

Scenario B: Concurrent writes are resolved using Lamport timestamps and LWW.

Scenario C: Nodes coming back online eventually sync to consistent state.
