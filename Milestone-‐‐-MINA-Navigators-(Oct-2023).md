# the zkApps Hackathon & Grant 

> TBD: Best use case that suits Mina's native propoerties <br/>
> TBD: Best reuse of modular code
>> IoT: provable SW updates. <br/>
>> IoT: provable edge computations.

- Milestone 0: Design a domain model.
    * [ERC677](https://github.com/ethereum/EIPs/issues/677)
      * [Consumer](https://github.com/smartcontractkit/chainlink/blob/develop/contracts/src/v0.7/tests/Consumer.sol)
      * [Oracle](https://github.com/smartcontractkit/chainlink/blob/master/contracts/src/v0.7/Oracle.sol)

- Milestone 1: Create a domain model (almost an SDK with Structs, Programs, Contracts, etc.) with o1js that articulates your project's foundations.
    * [oracle/erc677-operator](../tree/main/oracles/erc677-operator)  
      * ✅ [Erc677Contract](../tree/main/oracles/erc677-operator/contracts/src/Erc677Contract.ts)
        * ⬜ perform transferAndCall with data (json/base64).
        * ⬜ provide Erc677Receiver and handle onTokenTransfer().
      * ⬜ [OracleContract](../tree/main/oracles/erc677-operator/contracts/src/OracleContract.ts)
        * ⬜ oracleRequest() - Creates the operator request.
        * ⬜ fulfillOracleRequest() - Called by the operator to fulfill requests.
        * ⬜ cancelOracleRequest - Allows requesters to cancel requests.
        * ⬜ setFulfillmentPermission() - Sets the fulfillment permission for a given operator.
        * ⬜ getAuthorizationStatus() - Use this to check if a operator is authorized for fulfilling requests.
        * ⬜ withdraw() - Allows the operator to withdraw earned.
      * ⬜ [BasicRequest](../tree/main/oracles/erc677-operator/contracts/src/BasicRequest.ts)
        * ⬜ buildBasicRequest() - Creates a request that can hold additional parameters.
        * ⬜ sendChainlinkRequest() - Creates a request to the stored oracle address.
        * ⬜ setChainlinkOracle() - Sets the stored oracle address.

- Milestone 2: Develop unit tests for the domain model to ensure each component works as intended.
    * [token.test.ts](../tree/main/oracles/erc677-operator/contracts/src/token.test.ts)
    * [token-erc677.test.ts](../tree/main/oracles/erc677-operator/contracts/src/token-erc677.test.ts)

- Milestone 3: Extend the domain model to integrate it with existing projects or utilize it for a new idea. This will involve actual coding and integration tasks.
    * [zkOracle-OFW](https://github.com/ubinix-warun/zkOracle-OCW)

- Milestone 4: Draft comprehensive documentation. Start with the README in the main repository, then move to more detailed docs using frameworks like NextJS. Make sure you provide a clear overview, diagrams, a getting started guide, and explain the relevance of "why Mina.”
    * [docs](../tree/main/docs)
    
- Milestone 5: Incorporate integration and end-to-end tests. This ensures that the complete application or tool works seamlessly and is free of major bugs.
- Bonus Milestone: Track and improve test coverage, targeting a specific percentage (e.g., 80% or more). Display a badge in the repository to showcase the coverage.
- Bonus Milestone: Educational content for your contribution
    - Example: A YouTube tutorial or blog that walks through your development process, how to use the application or tool, how you can build on top of it, etc…
