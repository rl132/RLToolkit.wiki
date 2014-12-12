# MD5 Helper

***

## Module purpose:

This module allows the user to have easy-to-use access to methods that will compute and verify MD5 hashes.

## Example usage:

Computing a hash of a string:

`string retVal = MD5Helper.ComputeHash("input string");`<br>

computing a hash of a string, using uppercases:

`string retVal = MD5Helper.ComputeHash("input string", true);`<br>

Verifying a hash to see if it matches:

`string myHash = MD5Helper.ComputeHash("input string");`<br>
`bool isMatch = MD5Helper.VerifyMd5Hash("not the same string", myHash)`<br>

## Special Notes:
* comparing hashes is not case-sensitive
