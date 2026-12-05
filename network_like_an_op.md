# Network Trace - Storage Account Connectivity Investigation

## The Ticket

> The application can reach the storage account even though public network access is disabled. How is the connection working, and why does the firewall appliance never see the traffic?

---

## The Trace

### 1. The VNet

I began by identifying the workload location in the virtual network. The application originates from the `snet-workload` subnet within `vnet-lab-chap5`. This establishes the starting point of the packet trace and identifies the address space from which storage traffic is generated. 

**Evidence**

![Figure 1](images/lab5/HOP%201.png)
- Screenshot: HOP 1.png showing `snet-workload` within `vnet-lab-chap5`.
---
![Figure 2](images/lab5/HOP%202.png)
- Screenshot: HOP 2.png showing the subnet configuration.

---

### 2. The NSG

I reviewed the network security group associated with the workload subnet. The NSG contains a custom rule named `allow-vpn-https` which allows HTTPS traffic from the trusted public IP `203.0.113.50`. A second custom rule, `deny-inbound-default`, blocks inbound traffic originating from the Internet. Outbound rules do not prevent the workload from reaching Azure resources. Therefore, the NSG is not the cause of the storage connectivity issue. 

**Evidence**

![Figure 2.1](images/lab5/HOP%202.1.png)
- Screenshot: HOP 2.1.png showing inbound rules.
---
![Figure 2](images/lab5/HOP%202.2.png)
- Screenshot: HOP 2.2.png showing outbound rules.

---

### 3. The Route

I reviewed the route table attached to the workload subnet. The table contains a user-defined route named `force-egress` with destination prefix `0.0.0.0/0` configured to forward traffic to a virtual appliance. This creates a forced-tunnel design where outbound traffic is expected to pass through the appliance for inspection. At this stage, it appears that all outbound traffic should traverse the firewall. 

**Evidence**

![Figure 3](images/lab5/HOP%203.png)
- Screenshot: HOP 3.png showing the `force-egress` route and virtual appliance next hop. 

---

### 4. The Private Endpoint

I reviewed the storage account networking configuration and found that public network access is disabled. Connectivity is instead provided through the private endpoint `pe-lab-storage`, which exposes the storage account through a private IP address inside the workload subnet. The private endpoint injects a highly specific `/32` route into Azure's routing system. Because Azure uses longest-prefix matching, this `/32` route is preferred over the `0.0.0.0/0` forced-tunnel route. As a result, storage-bound packets bypass the virtual appliance entirely. 

**Evidence**

![Figure 4](images/lab5/HOP%204.png)
- Screenshot: HOP 4.png showing public access disabled.
---
![Figure 4.1](images/lab5/HOP%204.1.png)
- Screenshot: HOP 4.1.png showing the private endpoint connection.
---
![Figure 4.2](images/lab5/HOP%204.2.png)
- Screenshot: HOP 4.2.png showing the private endpoint DNS configuration and private IP. 

---

### 5. The Name

The application does not connect to the storage account using an IP address. Instead, it performs a DNS lookup. The private DNS zone `privatelink.blob.core.windows.net` contains an A record that resolves the storage account name to the private endpoint's IP address. DNS therefore directs the application to the private endpoint rather than to a public storage endpoint. 

**Evidence**

![Figure 5](images/lab5/HOP%205.png)
- Screenshot: HOP 5.png showing the DNS zone and A record.
---
![Figure 5.1](images/lab5/HOP%205.1.png)
- Screenshot: HOP 5.1.png showing the DNS configuration associated with the private endpoint.
---

## The Answer

The application reaches the storage account by name rather than by IP address. The private DNS zone resolves the storage account name to the private IP address assigned to the private endpoint. Because that destination is represented by a highly specific `/32` system route, Azure selects it over the workload subnet's `0.0.0.0/0` forced-tunnel route using longest-prefix matching. The traffic therefore remains inside the virtual network, bypasses the firewall appliance, and reaches the storage account through the private endpoint. 

---

## What I Would Flag

The workload subnet uses a forced-tunnel design intended to send outbound traffic through a virtual appliance. However, Private Endpoint traffic bypasses that inspection path because Azure prefers the more specific `/32` route. I would verify with the network team that this behavior is expected and that storage traffic is intentionally excluded from appliance inspection. 

---

## Key Technical Finding

Azure routing decisions are based on destination IP addresses. When multiple routes match, Azure selects the most specific route using longest-prefix matching. In this case, the Private Endpoint's `/32` route overrides the subnet's `0.0.0.0/0` user-defined route, causing storage traffic to bypass the forced tunnel and communicate directly with the private endpoint. 
