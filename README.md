# SimpleVote2.sol
Remix - Deploy Contract On Base Network SimpleVote2.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleVote2 {
    mapping(address => bool) public voted;

    function vote() public {
        voted[msg.sender] = true;
    }
}
