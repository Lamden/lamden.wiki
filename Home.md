`                     High level requirements of a fully developed Lamden system`
`Lamden system is a high throughput block chain sytem that uses smart contracts. `
`This system will have 3 sets of (compute) nodes that handle user transactions and manage the system: master, witness and delegates. Master nodes take input from users and pass them to delegates via witness nodes. Master nodes are also responsible for the update of block chain based on consensus block-contender from delegates.`
`Delegates are responsible for the verification and interpretation of contracts as well as reaching the consensus over order of the exact transactions for the next block.`
`Here are some high level requirements based on the above description of Lamden system.`
`1. Block-chain`
   `By definition, any blockchain system implies operating in a trustless environment where a min set of nodes independently doing`
   `the same work and verifying each other. It should be able to reach consensus even when there are some failures whether they`
   `occured with malice intent or just random system failures. Only consensus that met the minimum quorum requirement is considered`
   `to be truth that is added to the blockchain and maintained. In this proposed system, masters and delegates work together in`
   `verifying and reaching consensus on next block to be added to the system as well as committing it to the blockchain.`
 `a) In this model, no work load sharing is possible between nodes. All will duplicate entire work.`
 `b) It will add non-trivial communication cost (compared to single node execution) as there are synchronization points.`
 `c) The only parallelism here is within a single node by using threads.  *** `
`2. Self Configuration`
   `Since it is a trustless environment, there is a need to self-configure through consensus using either auto triggering of`
   `policies and/or participant induced voting.`
   `a) This should impose less than 0.1% cost `
`3. Smart Contracts`
   `Smart Contracts provides a way for users to initiate their contracts. Given these contracts can be made in a programming`
   `language like Python, gives the users the ability to write very powerful (and potentially) compute intensive contracts. In the`
   `current proposal, S.C. are blackboxes to us with no prior knowledge of resource (whether it is user crypto accounts or database`
   `tables/rows) contention, thereby imposing significant constraints on parallelism we can achieve. Looks like most of the other`
   `blockchain technologies push dependency responsibility to the users by assuming that each S.C. is an atomic transaction and`
   `system can process any subset of contracts in any order. For any dependency between contracts or resources, users have to`
   `initiate them in sequence and wait for the confirmation of commit for the first one before initiating second contract.`
   `Another issue with this black model approach is that we don't know upfront the cost of executing that contract. Industry takes`
   `the approach where users will have to set aside a pool that system can draw from once execution is over. This is a bit contrary`
   `to real world operations, but users seem to accept this model as blockchain costs are less overall. Once there is enough`
   `competition in this space, users may demand knowing their costs upfront.`
   `To solve the above two problems due to black-box nature of the contracts, we may have to think about 2-step process to contracts like:`
   `i) Add and register the contract to the library. This step can preprocess the contract for identifying db resources, validating`
      `and authenticating user resources as well as computing the cost of the processing the contract. That information can be`
      `annotated in a 'compiled' contract that system will use in the order processing.`
  `ii) use the compiled contract for order processing.`
  `But, for now, pushing the responsibilities to user for inter-contract dependencies or ordering, we can get by with these`
  `requirements:`
  `a) S.C. are atomic`
  `b) system can choose any subset of contracts in any order for committing.`
`4. Priority Processing`
   `There are some contracts that users are willing to pay a fee to jump the queue and have a faster (and predictable) commit times.`
   `This is also important if there are multiple orders have to be run in a sequence to complete a complex transaction.`
   `This priority processing will help them finish their entire transaction in a reasonable time rather than waiting unpredictable time between each of their sub-orders in order to wait for the confirmation of previous order before initiating the next order.`
   `a) Priority setting have to be at the time of order entry so system will know upfront which order is a priority. This cannot be part of a contract, but at the command level.`
   `b) we propose a method called "stamps" and users can add stamps at the time of their order to indicate priority. And number of stamps can indicate the level of priority. `
   `c) Priority level range has to be limited and discrete, for eg, 1 - 5.`
   `We can have a "system" contract called stamp that has imposes a fixed cost and users can specify the number of stamps they are`
   `willing to spend with their order.`
`With these restrictive requirements, here are the constraints that this system has to meet:`
`A. Goal`
   `a) Process 10k effective transactions per sec. Transaction is defined in terms of a base unit and all Smart Contracts are`
      `defined as multiples of that base transaction to get effective transaction throughput.`
`B. System`
   `a) Master nodes:`
      `Up time reliability: 99.99%`
      `Compute power: moderate`
      `Storage: Heavy. ability to handle large block-chain as time passes`
      `Network: Heavy. Gigabit connection as primarily interfacing with large set of user base and fixed set of delegates.`
   `b) Witness nodes: `
      `Up time reliability: 99.99%`
      `Compute power: minimal`
      `Storage: moderate`
      `Network: Heavy. Gigabit connections as this adds communication cost as well as bottleneck to the blockchain processing.`
   `c) Delegate nodes: `
      `Up time reliability: 99.99%`
      `Compute power: Heavy. Ability to handle large number of threads to get maximum intra-process parallelism`
      `Storage: Heavy. ability to handle large snapshot of the blockchain`
      `Network: Heavy. Gigabit connections as this adds communication cost as well as bottleneck to the blockchain processing.`
`C. Blockchain`
   `a) operate in trustless environment. Every node has to independently do the entire work.`
   `b) Fast consensus mechanism to determine the block contender (including the order of transactions in the block)`
   `c) Independent commit to block-chain. Need another verification here between masters commit?`
`D. Priority Processing`
   `a) predictable commit times for users?`
      `- definition of commit? write to blockchain and/or embedded into blockchain 3 levels deep?`
        `- may require shorter block sizes`
      `- highest priority has to be some order of magnitude better than lowest priority to justify the cost.`
        `Priority:`
           `high - 2 - 3 secs? `
           `mid - 30sec - 1m? `
           `low - 5min - 10min?`
`What we get here:`
`In this base system, total work is viewed as:`
`User -> master  -> witness -> delegates -> BC`
`Assuming we have sufficient number of transactions in the system, a transaction flow`
`1. Input into master          - P1m   (P -> processing, N -> network communication cost, S -> Storage cost)`
   `a) basic validation`
   `b) put in a envelop and sign it`
`2. Send it to witness         - N1m`
`3. Witness: forward it to delegates  - Nw`
`4. Delegate                   - Pd`
   `a) basic validation        - P1d`
   `b) interpret contract      - P2d + S1d`
`5. Consensus                  - N1d`
`6. Prepare Block contender    - P3d`
`7. Send BC to master          - N2d`
`8. Master: Verify BC          - P2m`
`9. Request leaves             - N2m`
`10. Commit BC                 - Sm`
`11. Notify to witness and delegates - N3m`
`P1m -> N1m -> Nw -> P1d + P2d + S1d + N1d + N2d + P2m + N2m + Sm`
`By having many transaction per block, we can improve overall throughput by`
`1. Hiding the some of the costs of P1m, N1m, Nw `
`2. Thread level parallelism for P1d, P2d  -> S1d is the bottleneck (db parallelism)`
`3. small amortizing the cost of N1d for N transactions when N is small, `
   `nonlinear increase of cost for N is large`
   `(consensus complexity will increase non-linearly due to ordering restriction)`
`4. efficiency to reduce the cost of P3d`
`5. Amortize the cost: N2d`
`6. Efficiency P2m`
`7. Hide some of the cost of N2m`
`8. Efficiency N3m and catch up cost of delegates that can hide the cost of #1 for next block`
`Increasing the number of transactions per block will improve throughput, but will also increase the contention of S1d and cost of consensus and error recovery that may take away improved efficient beyond a point. Also the larger the block, larger the latency of commit for user.`
`To improve latency and throughput here, we need to focus:`
`1. Reduce complexity of the consensus problem for large N`
   `- system has a deterministic way of ordering and so ordering is not an issue in correct system. Still may be an issue in partial communication failures.`
     `this deterministic ordering can also give users a bit more flexibility by giving them some ordering guarantee, but poses some issues in priority processing and/or intermittent failures`
   `- change the way consensus is reached. Instead of N2 communication between delegates, perhaps a way to reach consensus at a pub/sub point at master? Still need to worry about not reaching consensus, failures, communication errors`
`2. Reduce the bottleneck for db`
   `- Proper name space usage - (kind of many dbs) - will also help implement caching scheme to reduce peak memory requirement`
     `- will also give us ability to work on more than one block simultaneously -> also needs blockchain having more than one chain`
   `- contract preparsing to know upfront db contentions. leads efficient subset selection that minimizes this contention.`
`3. ability to update snapshots quickly when new blocks are committed.`
`4. ability to have more than one chain in the blockchain`
   `- can have separate chains that partition db resources appropriately.`
     `- ability to sync up a partition would be easy as only log N chains have to be consulted.`
   `- still have linked chains by having chained to more than one root.`
   
`Also as storage requirements go up as time goes on, having an ability to limit the peak storage requirement with fast caching/loading of needed data will improve overall system performance.`
  
   
  `- low priority txns from any user is pushed into blocks with bounded delay? 10mins/30mins/1hr`
    `- any priority SLA?`
        `- how many priorities? high, mid, low  - priority level - 1 - 5?     highest - lowest - # can correspond to # of stamps`
   
`Lamden system of blockchain will have a set of master nodes (Ms), Witness, Delegates`
   `Master  -> two classes: Primary and Voting only`
   `Witness -> one class only ?`
   `Delegates -> two classes: Primary and voting only?`
`Master nodes -> `
`- how do we store in blockchain st fast reconstruction of snapshot is possible?`
          `- even faster subset (shard) of snapshot?`
`- when do we recreate snapshot from BC? `
     `- out of sync?`
     `- to authenticate?`
`- how witness can be "ready to transition" to a delegate quickly?`
