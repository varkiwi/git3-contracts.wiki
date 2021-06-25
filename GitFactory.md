This Section will describe which methods the GitFactory contract provides and how it internally works.

The GitFactory contract inherits from the Ownable contract and provides the following methods:

```Solidity
createRepository(string memory _repoName) public 
removeRepository(string memory _repoName, uint256 _userIndex, uint256 _repoIndex) public
collectTips() public onlyOwner()
getRepositoryNames() view public returns (string[] memory)
getUsersRepositories(address _owner) view public returns (string[] memory)
getRepositoriesUserList(string memory _repoName) view public returns (address[] memory)
getUserRepoNameHash(address _owner, string memory _repoName) pure public returns (bytes32)
getRepository(bytes32 location) view public returns (LibGitFactory.Repository memory)
addFacet(IDiamondCut.FacetCut memory _diamondCut) public onlyOwner
removeFacet(uint index) public onlyOwner
replaceFacet(IDiamondCut.FacetCut memory _diamondCut, uint index) public onlyOwner
updateRepositoriesFacets(address reposAddress, IDiamondCut.FacetCut[] calldata _diamondCut, address _init, bytes calldata _calldata) public onlyOwner
receive() public
```

***

```Solidity
createRepository(string memory _repoName) public 
```
This function is used to create a new repository. By providing a name, a new  GitRepository smart contract is deployed.

```Solidity
removeRepository(string memory _repoName, uint256 _userIndex, uint256 _repoIndex) public
```

```Solidity
collectTips() public onlyOwner()
```

```Solidity
getRepositoryNames() view public returns (string[] memory)
```

```Solidity
getUsersRepositories(address _owner) view public returns (string[] memory)
```

```Solidity
getRepositoriesUserList(string memory _repoName) view public returns (address[] memory)
```

```Solidity
getUserRepoNameHash(address _owner, string memory _repoName) pure public returns (bytes32)
```

```Solidity
getRepository(bytes32 location) view public returns (LibGitFactory.Repository memory)
```

```Solidity
addFacet(IDiamondCut.FacetCut memory _diamondCut) public onlyOwner
```

```Solidity
removeFacet(uint index) public onlyOwner
```

```Solidity
replaceFacet(IDiamondCut.FacetCut memory _diamondCut, uint index) public onlyOwner
```

```Solidity
updateRepositoriesFacets(address reposAddress, IDiamondCut.FacetCut[] calldata _diamondCut, address _init, bytes calldata _calldata) public
```

```Solidity
onlyOwner
```

```Solidity
receive() public
```






