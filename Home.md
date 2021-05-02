Welcome to the Odyschrift wiki on [Github](https://en.wikipedia.org/wiki/GitHub)!

## Introduction
This repository contains the code for applications of *Odyschrift*. 

*Odyschrift* is a [computer language](https://en.wikipedia.org/wiki/Computer_language), such as *[[Qwerty]]*. *Qwerty* is the de facto standard for a [[computer keyboard language]] in a part of the western world on this moment (the year 2021). The assumption for Odyschrift is that some users will take the trouble to learn *Odyschrift* for some applications. We hope to demonstrate the correctness of this assumption by applications in this repository. 

There are two design principles for *Odyschrift*. The keyboard computer language *Odyschrift* should look like the machine language, therefore it is a number system which base is a power of 2,  and Odyschrift is as human friendly as possible. 

### The base of Odyschrift
The first principle makes the number systems with bases 4, 8, 16, 32, ... candidates for *Odyschrift*. *Qwerty* is not a candidate, not being a number system and having a 101 symbols. But the [octal](https://en.wikipedia.org/wiki/Octal) and [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal) number systems are.  The advantage of being a number system is that the numbers are hierarchical ordered, so when the place of one number is known, the places of all numbers can be found by counting. The advantage of a base with a power of the fundamental number system is that input can be done in [[input cycles]]. 

The second design principle narrows the number of candidates. A keyboard can be too small or too large. The qwerty-keyboard is a good indication of the amount needed. So Odyschrift is related to the number system with base 64 or base 128. Odyschrift is the smallest of the two. There is no need for a larger keyboard, and 64 is large enough to contain the core of the symbol systems needed. 

### The symbols of Odyschrift
#### Only 4 needed
64 is a large base for a number system. It is a huge task to design an individual symbol for each of its numbers and it will be a problem for users to learn all these individual symbols. The designer of the hexadecimal number system borrowed the 10 symbols of the known decimal number system and 6 letters from the Latin alphabet for its solution. Odyschrift is too large for such a solution. 

Odyschrift downsized the task, by using [[input cycles]]. Input cycles can be used with computer keyboard languages which base is a radix in a calculation which results in the base of the computer keyboard language at hand. These radix for the base of Odyschrift are 2, 4 and 8. (2^6, 4^3 8^2 result in 64). An Ody-symbol is represented by typing 6 times one of 2 keys,  3 times one of 4 keys or 2 times one of 8 keys.  Odyschrift uses 4 keys and their 4 symbols to built Ody-symbols. The choice is made following the second design principle. A user needs a single hand to type the translation of Ody-symbols on a four-keys keyboard. That is more efficient than typing them with two fingers on a two-keys keyboard (less time is needed) or on a 8-keys keyboard (less space is needed). 

#### DO, RE, MI and FA
The four symbols are borrowed from the Latin alphabet, but two for each number. The first number has the letters D and O, the second the letters R and E, the third the letters M and I, the fourth and last the letters F and A. (binary numbers, which has 2 symbols or by three numbers out of a quaternary number system, which has 4 symbols or by two octal numbers, which has 8 symbols. The amount of symbols is When we use , that is 6 keystrokes on a binary keyboard, 3 on a quaternary and 2 on an octal keyboard. radition that a binary keyboard carries the symbols 0 and 1. ), quaternary 000 (= 3 keystrokes),  or octal 00 (= 2 keystrokes). From these representations the quaternary form is most human friendly   
