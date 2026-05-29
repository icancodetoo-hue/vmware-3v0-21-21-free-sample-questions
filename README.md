# Advanced Design VMware vSphere 7.x (3V0-21.21) Free Sample Questions

Prepare for the **Advanced Design VMware vSphere 7.x** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/vmware/3v0-2121/).*

## Sample Questions

### Question 1

Following a recent acquisition, an architect needs to merge IT assets into its current data center. The combined vSphere environment will need to run the newly acquired company's virtual machines.
Network integration work has already been completed and the current environment has capacity to host all virtual machines. The Operations team needs to identify which virtual machines belong to the acquired company and report on their usage.
How should the architect merge the company's assets and virtual machines?

- A) Leave the newly acquired company's assets in its current place
- B) Lift and shift the acquired assets into the data center
- C) Migrate the acquired company's virtual machines into the existing vSphere environment
- D) Migrate and apply vSphere tags to the acquired company's virtual machines

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Migrate and apply vSphere tags to the acquired company's virtual machines**
</details>

---

### Question 2

An architect is tasked with planning the design of a new vSphere environment. When commissioned, this environment will be used to migrate an existing set of virtual machines.
An inventory of the existing infrastructure, including configured vCPU, RAM and storage sizes has been provided.
In order for each virtual machine to be migrated, which two data sources with peak and average utilization data are required for sizing? (Choose two.)

- A) %Ready
- B) Disk Write latency
- C) CPU
- D) Ballooned memory
- E) IOPS

<details>
<summary>Click to reveal answer</summary>

**Answer: C) CPU and E) IOPS**
</details>

---

### Question 3

Which two statements are true about gathering functional business and application requirements? (Choose two.)

- A) It focuses on functional requirements with C-level stakeholders
- B) It leverages a single set of questions for all stakeholders
- C) It might require multiple rounds of stakeholder interviews
- D) It builds stakeholder consensus
- E) It is a non-iterative process

<details>
<summary>Click to reveal answer</summary>

**Answer: C) It might require multiple rounds of stakeholder interviews and D) It builds stakeholder consensus**
</details>

---

### Question 4

During a requirements gathering workshop, the customer provides the following information:
✑ Each host has 2 ֳ— 10 GbE NIC
✑ EtherChannel is not currently configured
✑ No changes can be made to the physical network
✑ Network throughput must be prioritized for defined critical services
Which two recommendations should the architect make with regard to virtual networking? (Choose two.)

- A) Use Route Based on Physical NIC Load
- B) Use Network I/O Control with Shares
- C) Use Network I/O Control with Reservation
- D) Use Link Aggregation Control Protocol (LACP)
- E) Use Network I/O Control with Limits

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Use Network I/O Control with Shares and C) Use Network I/O Control with Reservation**
</details>

---

### Question 5

An architect is designing a new VMware software-designed data center (SDDC) using vSphere 7 to meet the following requirements:
✑ The SDDC must be deployed at two locations: primary and secondary.
✑ vSphere Replication must be used to replicate virtual machines between the two locations.
✑ Site Recovery Manager must be used to orchestrate disaster recovery (DR) activities.
✑ One single-sign on (SSO) domain must be used to authenticate access at both locations.
Which design decision should the architect make to meet these requirements?

- A) vCenter Server Appliance will be deployed to each site. Unique SSO domains will be created per site
- B) vCenter Server will be installed on Windows virtual machines deployed to both sites
- C) vCenter Server Appliance will be deployed to each site
- D) vCenter Server Appliance will be deployed to the primary site only

<details>
<summary>Click to reveal answer</summary>

**Answer: C) vCenter Server Appliance will be deployed to each site**
</details>

---

### Question 6

A customer is deploying a new cluster and wants to be able to patch and update two hosts in parallel. The cluster must be able to maintain N+1 resiliency across the remaining hosts while patching activities are performed. The current expected utilization of the platform requires a minimum of two hosts to support all of the virtual machines.
What is the minimum number of hosts the customer will require in the cluster in order to meet the required resiliency level?

- A) Five
- B) Six
- C) Four
- D) Seven

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Five**
</details>

---

### Question 7

As part of a new hybrid cloud initiative for a large financial company, the customer technical team is presenting an overview of the current state of the infrastructure and their vision for a new solution.
The project team captures notes during the presentation and adds them to the discovery documentation.
Which of the listed statements is a design constraint?

- A) The applications are created in-house with in-guest recovery protection
- B) The maximum tolerable data loss is 10 minutes
- C) The two data center locations have a network latency of 8 ms round-trip time (RTT)
- D) The existing storage is out of maintenance

<details>
<summary>Click to reveal answer</summary>

**Answer: C) The two data center locations have a network latency of 8 ms round-trip time (RTT)**
</details>

---

### Question 8

Which design decision must be included in a design to allow for the deployment of a minimum supported configuration of vCenter High Availability (HA)?

- A) new subnet will be provisioned for vCenter HA services
- B) vSphere cluster will consist of more than three nodes
- C) The deployed vCenter Server will be Tiny
- D) The vCenter HA network will support a latency of less than 50 ms

<details>
<summary>Click to reveal answer</summary>

**Answer: A) new subnet will be provisioned for vCenter HA services**
</details>

---

### Question 9

An architect has 50 ESXi hosts to deploy and DHCP servers are not allowed on any network.
Which automated host deployment method should the architect use?

- A) Stateless vSphere Auto Deploy
- B) Stateful vSphere Auto Deploy
- C) Scripted installation
- D) Interactive installation

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Scripted installation**
</details>

---

### Question 10

An architect decides to separate virtual desktops and application servers into separate vSphere clusters to meet security and management requirements.
What are two implications of this design decision? (Choose two.)

- A) There will be an increase in management overhead
- B) Identical hardware must be procured for all hosts
- C) There will be a reduction in performance
- D) The patching cycles will affect both clusters at the same time
- E) There will be additional licensing and cost requirements for both clusters

<details>
<summary>Click to reveal answer</summary>

**Answer: A) There will be an increase in management overhead and E) There will be additional licensing and cost requirements for both clusters**
</details>

---

### Question 11

An architect is reviewing a physical storage design. The customer has specified that a new active-passive based storage array will be used to provide storage for the vSphere clusters.
Which configuration should for the architect recommended?

- A) VMW_SATP_LOCAL
- B) VMW_PSP_MRU
- C) VMW_SATP_DEFAULT_AA
- D) VMW_PSP_FIXED

<details>
<summary>Click to reveal answer</summary>

**Answer: B) VMW_PSP_MRU**
</details>

---

### Question 12

The architect for a large enterprise is tasked with reviewing a proposed design created by a service partner.
Which design elements are expected to be detailed within the physical design section of the documentation?

- A) design diagram illustrating the configuration and specific attributes, such as IP addresses
- B) list of requirements, constraints, and risks
- C) solution architecture diagram with the components and data flow
- D) An entity relationship diagram describing upstream and downstream dependencies for specific service components

<details>
<summary>Click to reveal answer</summary>

**Answer: A) design diagram illustrating the configuration and specific attributes, such as IP addresses**
</details>

---

### Question 13

An architect is reviewing a physical storage design. The customer has specified that storage DRS will be used for ease of operational management for capacity and performance.
Which recommendation should the architect include in the design?

- A) Create smaller datastores to balance space with Storage DRS
- B) Use a larger number of storage profiles (varied disk speeds and RAID levels) to improve performance
- C) Create larger datastores to balance space with Storage DRS
- D) Create more datastores within each Storage DRS cluster to balance space and performance

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Create more datastores within each Storage DRS cluster to balance space and performance**
</details>

---

### Question 14

Which requirement would be classified as a functional requirement within the application design documentation?

- A) The application must be hosted with redundancy levels of N+1 or better
- B) Penetration testing must be executed quarterly with a pass rate of 80% or higher
- C) The application must be capable of handling 200 transactions per second
- D) Administrators must monitor the network traffic of the desired systems

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Administrators must monitor the network traffic of the desired systems**
</details>

---

### Question 15

An organization's data scientists are executing a plan to use machine learning (ML). They must have access to graphical processing unit (GPU) capabilities to execute their computational models when needed. The solutions architect needs to design a solution to ensure that GPUs can be shared by multiple virtual machines.
Which two solutions should the architect recommend to meet these requirements? (Choose two.)

- A) NVIDIA vGPU
- B) AMD MxGPU
- C) vSphere DirectPath I/O
- D) vSGA
- E) vSphere Bitfusion

<details>
<summary>Click to reveal answer</summary>

**Answer: A) NVIDIA vGPU and E) vSphere Bitfusion**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch 3V0-21.21 Practice Simulator**](https://mockingowl.com/exams/vmware/3v0-2121/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full 3V0-21.21 Exam**](https://mockingowl.com/exams/vmware/3v0-2121/)

---

*3V0-21.21 practice test, vSphere 7 advanced design, 3V0-21.21, VCAP-DCV 7.x, vSphere 7 design*
