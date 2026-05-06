# StoreMultiple.sol
StoreMultiple.sol
pragma solidity ^0.8.20;
contract StoreMultiple {
    uint public a;
    uint public b;
    uint public c;

    function set(uint _a, uint _b, uint _c) public {
        a = _a;
        b = _b;
        c = _c;
    }
}
