# Tools.EasyBinary.SplitByte

## Description
Splits a byte into 8 bools contained in an array. Option available for specifying significant byte order.

## Syntax
`bool[] SplitByte(byte binaryData, bool MSBo)`
* binaryData - The value that is parsed into booleans.
* MSBo - The order of the resultant array. When false, index 0 - 7 corresponds to 1-128, and 0-7 corresponds to 128-1 when true. By default, this argument is false.

## Usage
`SplitByte(0b110000);       // Returns { false, false, false, false, false, false, true, true}`

`SplitByte(0b110000, true); // Returns { true , true , false, false, false, false, false, false}`

`SplitByte(15);             // Returns { true, true, true, true, false, false, false, false }`

`SplitByte(0b10101010);             // Returns { false, true, false, true, false, true, false, true}`

***

_Last edited 22:24 10-11-2019_