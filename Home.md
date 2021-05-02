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

#### Letters
The four Ody-symbols are borrowed from the [Latin alphabet](https://en.wikipedia.org/wiki/Latin_alphabet). A set consonants - D, R, M and F and a set vowels - O, E, I and A. 

The Latin alphabet is a well known set of symbols for phonemes. Perhaps the Arabic symbols for numbers are still better known. It is for sure that potential users are more familiar with the hierarchical order of decimal numbers, but this is also a problem. It is too great a risk that users will confuse Odyschrift and the decimal number system. The hexadecimal number system made this choice, but many [methods exist](https://en.wikipedia.org/wiki/Hexadecimal#Distinguishing_from_decimal)  to avoid this risk. A big advantage of using symbols that also stand for phonemes is that Ody-symbols are related to speech sounds. By using alternating a vowel and a consonant Ody-symbols become even pronounceable words.  

##### DO, RE, MI and FA
It is a lucky coincidence that the first four notes on a well known musical scale have names that consist of a consonant and a vowel and that no letter is used twice.  The hierarchical order of Ody-symbols is derived from the hierarchical order of the notes on this scale. 

1. Every Ody-symbol starts with a consonant. The first sixteen with D, the second group of sixteen with R, followed by a group starting with M, the last group starts with F. 
1. The middle letter is O for the first four of a group, E for the second group, I for the third group, and A for the last group of four.  
1. Each group of four has an Ody-symbol that ends with D. That Ody-symbol is the first of its group. Ody-symbols which name ends with R are second, ending with M and F are last but one and last of the group. 

##### Map of Ody-symbols
The 64 Ody-symbols are divided in 4 groups of 16 Ody-symbols. Each of these groups is divided in 4 groups of 4 Ody-symbols. An abstract Ody-keyboard offers the Ody-symbols in this order on a . these groupsWhen a four-keyboard is used a 