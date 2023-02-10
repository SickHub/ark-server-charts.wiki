# Network Configurations
If you are utilizing a full cluster on multiple machines there are some items to consider depending on your network stacks available settings. 
You can opt for a single IP to be announced or allow for Multiple IP addresses. The difference may be impacted based on where your cluster is and what your overall desires are. If this is just for a private group and on premise in your garage. Then you will likely want to check out the Metallb section below.  
If you are running this in a cloud such as AWS or GKE... **todo**

## MetalLB Routing methods
### Layer 2
In Layer 2 mode every worker node will announce the IP Address you need to connect to. From there MetalLB can bridge the node port to the Pod ports via the Network CNI of your choice. There is some latency issue with this but the benefit is if a node goes down you will be rerouted automatically. Though there is no guarantee that you will not be disconnected in this case. Layer 2 is very easy to setup and is often a go to option for the at home lab and should work fine for most small deployments.

### BGP/FRR
In BGP mode the nodes will contact your router and your router will broadcast the Node to connect to. Effectively your router will act as a load balancer and sends each connection accordingly. If you intend to do port forwarding to allow others outside your network to join, then BGP is a good choice over Layer 2 as it mitigates the latency and discovery times.   
MetalLB in BGP mode has two distinct modes to consider via `externalTrafficPolicy`. `Local` will report only the node that is hosting the pod which reduces latency. Alternatively it can report all nodes in the cluster as a potential route via `Cluster`, which will induce latency but improves overall network efficiency in the case of a Node failure. Since we are only scaling a single instance per map the Multi routing options doesn't gain us anything and likely if the node we are connecting to fails we would still be disconnected until the route can be reestablished. 
In My case I went with the Single Node reporting. Both will work fine in any case.  
MlbMapandBGPpeer.yaml
```
apiVersion: metallb.io/v1beta2
kind: BGPPeer
metadata:
  name: sample
  namespace: metallb-system
spec:
  myASN: 64512 #Local network
  peerASN: 64512 #Target Network in cluster In this case we say they are in the same neighborhood.
  peerAddress: 192.168.0.1 #router
---
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: first-pool
  namespace: metallb-system
spec:
  addresses:
    - 192.168.3.10-192.168.3.100 #Target IP range for Ingress addresses
---
apiVersion: metallb.io/v1beta1
kind: BGPAdvertisement
metadata:
  name: bgpadver
  namespace: metallb-system

```

ARKSvc.yaml
```
---
apiVersion: v1
kind: Service
metadata:
  name: ark-extinction-svc
  namespace: ark
  annotations:
    metallb.universe.tf/allow-shared-ip: "<<Targeted IP>>" # This assumes you are sharing the IP with all ARK Deployments
spec:
  type: LoadBalancer
  loadBalancerIP: <Targeted IP>
   externalTrafficPolicy: <Local|Cluster> #Local will narrow the announcement to a single Node. Cluster will advertise all Nodes. 
  selector:
     app.kubernetes.io/component: extinction #replace Extinction with the deployment name of choice. See the labels in "Kubectl describe deploy/<arkclusterDeploymentname>"
  ports:
  - name: rcon
    protocol: TCP
    port: 3230 
    targetPort: 3230  #Notice the ports match. MetalLB will remap as neededunder the hood. Watch the port ranges as SVC ports tent to overlap in the 30k range.
  - name: gclient
    protocol: UDP
    port: 7770
    targetPort: 7770
  - name: gclient-p
    protocol: UDP
    port: 7771
    targetPort: 7771
  - name: server-list
    protocol: UDP
    port: 27010
    targetPort: 27010
---
```
#### Your Router
In order to get BGP working you will need to configure your router to listen for BGP reporting. Consult your Routers documentation. Likely you can search for howtos if you have a popular router that has the performance capacity to implement BGP.  

## MultiHome
A common issue is that when you want to switch maps the Obelisk will report the internal IP address of the other associated pods. This will likely fail unless your network topology is set up to forward those addresses. This may be ok, but is messy and hard to manage. The work around is to enable Multihome. MultiHomes purpose is to report a single unified address that you can reach all maps on. There are two ways this can be done using the values.yaml file.   
### Option 1: Use the Arkmanager # Global extraEnvVars for all servers  
The `ark_MultiHome` flag will be called by arkmanager at the startup of the server. This is case sensitive so copy accordingly.
```
extraEnvVars:
   - name: ark_MultiHome
     value: "your-URL"
   - name: arkflag_NoTransferFromFiltering
     value: "true"
```
You will notice I suggest a URL. If you go to the arkmanager github, you will note that they tell you to use an IP address. The problem is that in order to use an IP address it must be bound to each and every pod needing it. Which is just not the way kubernetes was designed to run and would cause massive IP conflicts inside the cluster. Yes, Layer 2 mode for outside the cluster is doable but there are fundamentals that this page is just not going to delve into. Since we cannot bind the target IP address the pod will never fully start and begin a crash loop.  
If you ever dig into the running logfile on the cluster, Likely `/arkserver/ShooterGame/Saved/Logs/ShooterGame.log` or any of the backups you will see it call out that the URL is not a valid IP address. This is completely fine and the URL will still be used by the server, it just breaks some minor things in ArkManager that doesn't really affect it's overall operation. 


### Option 2: Use the GameUserSettings.ini settings. 
```
[SessionSettings]
MultiHome=194.xxx.xxx.xxx 
```
In the GameUserSettings.ini file you might be able to specify the IP. _I haven't tried it. _ You can also specify the URL here instead which will keep ArkManager happy since it will default to checking the default `0.0.0.0:<gamePort+1>`

## Enabling Upload/Download
The `arkflag_NoTransferFromFiltering` tells the Ark server how to handle character transfers. If this is not given the server defaults to no transfers allowed which is inconvenient. If it's set to true then you cannot transfer your character from another cluster official or not. If you set it to False then you can upload to your hearts content.
```
extraEnvVars:
   - name: ark_MultiHome
     value: "your-URL"
   - name: arkflag_NoTransferFromFiltering
     value: "true"
```

#### Todo: More flags?