Welcome to the Odyschrift wiki!

## Introduction
This repository contains the code for applications of *Odyschrift*. 

*Odyschrift* is a [computer language](https://en.wikipedia.org/wiki/Computer_language), such as *[[Qwerty]]*. *Qwerty* is the de facto standard for a [[computer keyboard language]] in a part of the western world on this moment (the year 2021). The assumption for Odyschrift is that some users will take the trouble to learn *Odyschrift* for some applications. We hope to demonstrate the correctness of this assumption by applications in this repository. 

There are two design principles for *Odyschrift*. The keyboard computer language *Odyschrift* should look like the machine language, therefore it is a number system which base is a power of 2,  and Odyschrift is as human friendly as possible. 

### The base of Odyschrift
The first principle makes the number systems with bases 4, 8, 16, 32, ... candidates for *Odyschrift*. *Qwerty* is not a candidate, not being a number system and having a 101 symbols. But the [octal](https://en.wikipedia.org/wiki/Octal) and [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal) number systems are.  The advantage of being a number system is that the numbers are hierarchical ordered, so when the place of one number is known, the places of all numbers can be found by counting. The advantage of a base with a power of the fundamental number system is that input can be done in [[input cycles]]. 

The second design principle narrows the number of candidates. A keyboard can be too small or too large. The qwerty-keyboard is a good indication of the amount needed. So Odyschrift is related to the number system with base 64 or base 128. Odyschrift is the smallest of the two. There is no need for a larger keyboard, and 64 is large enough to contain the core of the symbol systems needed. 

### The symbols of Odyschrift
64 is a large base for a number system. It is a problem to design symbols for each of its numbers. The solution for the hexadecimal number system was to borrow the symbols of the known decimal number system and letters from the Latin alphabet. The solution for Odyschrift is to use the concept of [[input cycles]]. The base of Odyschrift is a power of 2 (2^6), a power of 4 (4^3) and a power of 8 (8^2). An Ody-symbol can be represented by six binary numbers, or by three numbers out of a quaternary number system, or by two octal numbers, that is 6 keystrokes on a binary keyboard, 3 on a quaternary and 2 on an octal keyboard. radition that a binary keyboard carries the symbols 0 and 1. ), quaternary 000 (= 3 keystrokes),  or octal 00 (= 2 keystrokes). From these representations the quaternary form is most human friendly   
