# Overview

> [Mina Navigators](https://minaprotocol.com/blog/mina-navigators-zk-grants-program) is a community program to encourage exploration and innovation in the ecosystem. 

[zkOracle-OCO](https://github.com/ubinix-warun/zkOracle-OCO) has joined the Mina Protocol ecosystem in the category of 'Best reuse of modular code' and extend [zkOracle-OFW](https://github.com/ubinix-warun/zkOracle-OCW) model.

<img src="https://user-images.githubusercontent.com/3756229/282212820-75b86ff9-11ff-4cd1-bbed-f3845a74352c.png" width="90%"/><br/>

zkOracle-OCO is currently developing roadmaps to extend its capabilities to support Oracle's intensive models based on Erc677 (transferAndCall), which will involve developers coming together to create zkOracle and a new platform that opens up new possibilities for applications such as data oracles, machine learning operators, and artificial intelligence.

# Milestone (Oct 2023)

- Milestone 0: Design a domain model.

  * A dedicated backend for fetching block events efficiently. The OCO backend can fetch events from the archive node and deliver them to Oracle contracts. This ensures that have the data they need to fulfill Oracle requests promptly and accurately.

  * A set of smart contracts for managing oracle contracts effectively. The zkOracle-OCO smart contracts implement all of the necessary functionality for handling oracle requests, fulfilling requests, and withdrawing funds. This makes it easy for developers to create and manage oracle contracts.
    * [OpenNautilus | contracts](https://github.com/zkoracle/opennautilus-contacts)

- Milestone 1: Create a domain model (almost an SDK with Structs, Programs, Contracts, etc.) with o1js that articulate your project's foundations.
    * [OpenNautilus | contracts](https://github.com/zkoracle/opennautilus-contacts)
      * ✅ [contracts/OracleContract](https://github.com/zkoracle/opennautilus-contacts/blob/main/src/zkapp/OracleContract.ts)
        * ✅ oracleRequest() - Creates the operator request.
        * ✅ fulfillOracleRequest() - Called by the operator to fulfill requests.
        * ⬜ cancelOracleRequest - Allows requesters to cancel requests.
        * ⬜ setFulfillmentPermission() - Sets the fulfillment permission for a given operator.
        * ⬜ getAuthorizationStatus() - Use this to check if an operator is authorized for fulfilling requests.
        * ⬜ withdraw() - Allows the operator to withdraw earned.
      * ✅ [contracts/BasicRequestClient](https://github.com/zkoracle/opennautilus-contacts/blob/main/src/zkapp/BasicRequestClient.ts)
        * ✅ buildBasicRequest() - Creates a request that can hold additional parameters.
        * ✅ sendOracleRequest() - Creates a request to the stored oracle address.
        * ✅ onFulfillRequest() - Request callback from Oracle fulfillment.
        * ✅ setOracleContract() - Sets the stored oracle address.
    * [oracles/erc677-operator](../tree/main/oracles/erc677-operator)  
      * ✅ [contracts/Erc677Contract](../tree/main/oracles/erc677-operator/contracts/src/Erc677Contract.ts)
        * ✅ perform Mint/Burn token for Account/zkApps.
        * ✅ perform transferAndCall with data (JSON/base64).
        * 🟨 provide Erc677Receiver and handle onTokenTransfer().
      * ⬜ [backends/fetcher](../tree/main/oracles/erc677-operator/backends/fetcher)
        * 🟨 fetchOracleRequest() - Fetch block's event from MINA archive node.
        * 🟨 handleJob_Price_MINAUSDT() - Handle MINA price in USDT.
        * ⬜ feedOracleRequestWithSigner() - Feed result's job to Signer.
      * ⬜ [backends/signer](../tree/main/oracles/erc677-operator/backends/signer) 
        * 🟨 fulfillOracleRequest() - Call fulfill function with signature.
      * ⬜ [ui/data-feeds](../tree/main/oracles/erc677-operator/ui/data-feeds)
        * ⬜ api/datafeeds-provider() - Fetch block's event from Consumer.
        * ⬜ lib/datafeeds-provider() - Handle datafeeds on NextJS component.
        * ⬜ component/datafeeds() - Render from on-chain data.

- Milestone 2: Develop unit tests for the domain model to ensure each component works as intended.
    * [OpenNautilus | contracts](https://github.com/zkoracle/opennautilus-contacts)
      * [BasicTokenContract.test.ts](https://github.com/zkoracle/opennautilus-contacts/blob/main/src/token/BasicTokenContract.test.ts)
      * [Erc20Token.test.ts](https://github.com/zkoracle/opennautilus-contacts/blob/main/src/token/Erc20Token.test.ts)
      * [Erc677Token.test.ts](https://github.com/zkoracle/opennautilus-contacts/blob/main/src/token/Erc677Token.test.ts)
      * [BasicRequestClient.test.ts](https://github.com/zkoracle/opennautilus-contacts/blob/main/src/zkapp/BasicRequestClient.test.ts)

- Milestone 3: Extend the domain model to integrate it with existing projects or utilize it for a new idea. This will involve actual coding and integration tasks.
    * Inspired by [zkOracle-OFW](https://github.com/ubinix-warun/zkOracle-OCW) with Off-chain worker concept but has key challenges
      * oracle applications are that it can be difficult to fetch events from the Mina blockchain efficiently.
      * oracle applications that it can be difficult to manage oracle contracts.

- Milestone 4: Draft comprehensive documentation. Start with the README in the main repository, then move to more detailed docs using frameworks like NextJS. Make sure you provide a clear overview, diagrams, and a getting started guide, and explain the relevance of "Why Mina.”
    * [docs](../tree/main/docs)

- Milestone 5: Incorporate integration and end-to-end tests. This ensures that the complete application or tool works seamlessly and is free of major bugs.

- Bonus Milestone: Track and improve test coverage, targeting a specific percentage (e.g., 80% or more). Display a badge in the repository to showcase the coverage. <br/>
    * [![CI](https://github.com/ubinix-warun/zkOracle-OCO/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ubinix-warun/zkOracle-OCO/actions/workflows/ci.yml) ✅
    * [![Coverage](https://raw.githubusercontent.com/ubinix-warun/zkOracle-OCO/gh-pages/badges.svg)](https://ubinix-warun.github.io/zkOracle-OCO/lcov-report) ✅

- Bonus Milestone: Educational content for your contribution
    - Example: A YouTube tutorial or blog that walks through your development process, how to use the application or tool, how you can build on top of it, etc…

----

# Next Step

> TBD: Best use case that suits Mina's native properties 
>> IoT: provable SW updates. <br/>
>> IoT: provable edge computations.

# Credit

 * [ERC677](https://github.com/ethereum/EIPs/issues/677)
    * [Consumer](https://github.com/smartcontractkit/chainlink/blob/develop/contracts/src/v0.7/tests/Consumer.sol)
    * [Oracle](https://github.com/smartcontractkit/chainlink/blob/master/contracts/src/v0.7/Oracle.sol)
    * [DataFeeds](https://github.com/smartcontractkit/datastreams-demo)