# Architecture

| ![Git3 Architecture](https://github.com/varkiwi/git3-contracts/blob/main/docs/img/Contract_Architecture.png) |
|:--:| 
| *Figure 1 - Git3 Architecture*#  |



As it can be seen in Figure 1, the GitFactory Contract is the main contract. It is responsible for initializing new Repository contracts and keeping track of them.

Whenever a new Repository is created, the GitFactory contract triggers the GitRepositoryDeployer contract, which deploys a new Smart Contract. This newly created Smart Contract represents a repository.

The GitRepository Contract uses the [EIP-2535: Diamonds](https://eips.ethereum.org/EIPS/eip-2535) architecture. Each functionality is capsuled into another Smart Contract, so-called Facet. The GitRepository Contract uses a delegate call to these facets, which give the necessary functionality. In our case we currently have five facet contracts:

1. DiamondCutFacet
2. DiamondLoupeFacet
3. GitRepositoryManagement
4. GitIssues
5. GitBranch