**Assume I have one laptop and one pc both have ubuntu os installed. there are two vm installed in pc . give me step by step guide to configure docker swarm . **

Setting up Docker Swarm on your Ubuntu machines involves a series of steps to configure the manager node and join worker nodes to the swarm. Here's a step-by-step guide to configure Docker Swarm with one laptop as the manager node and one PC with two VMs as worker nodes:

**Manager Node (Laptop):**

Step 1: Install Docker on the Laptop (manager node):
1. Update the package index: 
   ```
   sudo apt update
   ```

2. Install necessary packages to allow apt to use a repository over HTTPS:
   ```
   sudo apt install apt-transport-https ca-certificates curl software-properties-common
   ```

3. Add the Docker GPG key:
   ```
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
   ```

4. Add the Docker repository:
   ```
   echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   ```

5. Update the package index again:
   ```
   sudo apt update
   ```

6. Install Docker:
   ```
   sudo apt install docker-ce docker-ce-cli containerd.io
   ```

7. Start and enable Docker to run at boot:
   ```
   sudo systemctl start docker
   sudo systemctl enable docker
   ```

Step 2: Initialize Docker Swarm on the Laptop:
1. Open a terminal and run the following command to initialize Docker Swarm on the manager node (Laptop):
   ```
   sudo docker swarm init --advertise-addr <MANAGER_NODE_IP>
   ```

   Replace `<MANAGER_NODE_IP>` with the IP address of your laptop.

2. After successful initialization, the command will display a join token. Copy this token as you'll need it to join worker nodes to the swarm.

**Worker Nodes (VMs on the PC):**

Step 3: Install Docker on the VMs (worker nodes):
Follow the same steps as mentioned in the "Install Docker on the Laptop" section to install Docker on both VMs.

Step 4: Join the Worker Nodes to the Swarm:
1. On each VM, open a terminal and run the "docker swarm join" command with the token obtained from the manager node:
   ```
   sudo docker swarm join --token <TOKEN> <MANAGER_NODE_IP>:<PORT>
   ```

   Replace `<TOKEN>` with the token copied from the manager node, and `<MANAGER_NODE_IP>:<PORT>` with the IP address and port of the manager node (Laptop).

Step 5: Verify Swarm Status:
1. On the manager node (Laptop), run the following command to check the status of the swarm and the nodes:
   ```
   sudo docker node ls
   ```

   This should display the manager node and the two worker nodes in the swarm.

2. To deploy services on the swarm, you can use Docker Compose or the Docker CLI. For example, you can create a service using the following command on the manager node:
   ```
   sudo docker service create --replicas 3 --name my_service nginx
   ```

   This will create a service named "my_service" with three replicas of the Nginx web server running across the swarm nodes.

That's it! You now have a Docker Swarm set up with one laptop as the manager node and one PC with two VMs as worker nodes. You can deploy and manage services across the swarm for your applications.