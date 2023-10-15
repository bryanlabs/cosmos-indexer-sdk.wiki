# Pluggable DB Modals in the Cosmos Indexer

## Problem Statement
One of the more difficult aspects of using indexer applications is getting the correct fit for the indexed data. Sometimes, the data is indexed in a somewhat useful format, but not efficiently, leading to slow application usage. Even worse, if the application does not provide indexing capabilities for the data you need, you may be completely out of luck.

The Cosmos Indexer team is working towards a generalized indexer system that will allow developers to define the mechanism used to index data into their required schema. Presently, the Indexer uses a data schema designed for the original intention of the application, taxable data. The team is currently working towards the goal of extending the system to allow developers the flexibility to define their own data mappings, so the application indexes the data in the exact way they want it to.

## Indexer Application
The application will handle the general workflow of an indexer application. It will handle the heavy lifting of:

1. Providing application command line commands to start the application and provide useful help dialogues
2. Setting up the application configuration according to the developer’s specifications
3. Querying the blockchain RPC endpoints efficiently
4. Passing queried RPC data along the system to appropriate handlers
5. Inserting the data into the database
6. Handling indexer errors gracefully and with full visibility along the lifecycle of a block index

In general, the points above are some of the hardest parts of an indexer application to get correct and efficient. The indexer will handle these difficult parts, applying the knowledge the team has built over past development to handle all edge cases as they arise.

The application will also have built-in schemas for handling general data indexing. In these cases, the indexer will, by default, index things like Blocks (including height and other general information), Transactions (including transaction hash and Block key), Messages (including type and Transaction key) Addresses (with Cosmos address string), and Events (block events and transaction message events).

Some of these schemas will be required for the indexer to run, but the application will allow configuring some of the more fine-grained data to be skipped to save on database space.

## Indexer Interfaces
The application will present interfaces to extend it to fit a general developer’s needs. The exposed interfaces will allow developers to:

1. Extend the database models the indexer handles
2. Allow custom functionality to be inserted into the Indexer process for:
    * Block event parsing
    * Transaction Message event parsing
3. Allow data mapping to insert data in custom database formats
4. Define completely new indexing processes for alternate RPC endpoints and workflows when more fine-grained control is required

These exposed interfaces are intended to be flexible, to allow Go Cosmos ecosystem developers to use the indexer as an SDK of sorts. These interfaces will require work to be done by the users of the indexer application, but the goal is to make this work as seamless as possible.

## A Few Examples
To provide an explanation by example, a few potential use-cases are presented here to make the goals clearer. The use-cases are actual examples of requirements that the indexer team have been presented with that spurred the initial idea for pluggable DB modals, so these are real-world examples.

### Taxable Data
The original use-case for the application was to index on-chain data for taxable events into an efficient database schema. For this use-case, the pluggable DB modal would behave like this:

1. The developer defines a database modal of their own schema, such as a Taxable-Transaction database table with:
    * Amount sent
    * Denom sent
    * Amount received
    * Denom received
    * Address
2. The developer creates Handler functions for the Transaction Messages of interest, gathering the data from specific data points in the Messages using the built-on Cosmos SDK functionality provided directly in the application. E.g.:
    * A Handler for Withdraw Validator Commission messages for indexing Validator reward transactions
    * A separate Handler for Send messages for indexing
3. The developer provides a Mapping to the application, telling the application to use specific Handler functions for specific Message types. E.g.:
    * For MsgWithdrawValidatorCommission, the application can use the handler designed for it
    * For MsgSend, same as above

### Address Voting Patterns
Another problem the team has been presented with in the past is whether the application can handle indexing address voting patterns on a per-proposal basis. In this case, the developer would do the following:

1. Database Tables:
    * A Proposals table with:
        1. Proposal ID
        2. Proposer Address
    * A Vote table with:
        1. Proposal ID link
        2. Vote Outcome
2. Handlers:
    * A Proposal Handler to parse out proposal data into the Proposal table format
    * A Vote Handler to parse out vote data
3. Mappings:
    * For MsgSubmitProposal, the application can use the Proposal handler designed for it
    * For MsgVote, same as above