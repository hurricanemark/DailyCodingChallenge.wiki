> # Welcome to the DailyCodingChallenge wiki!

## **My favorites**
If you like my contribution to these puzzles, give it a star.
***

* [**codechallenge_008.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_008.py)
* [**codechallenge_011.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_011.py)
* [**codechallenge_022.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_022.py)
* [**codechallenge_023.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_023.py)
* [**codechallenge_026.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_026.py)
* [**codechallenge_029.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_029.py)
* [**codechallenge_033.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_033.py)
* [**codechallenge_038.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_038.py)
* [**codechallenge_040.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_040.py)

## **These interview questions was asked by Google:**
***

* [**codechallenge_001.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_001.py):
Given a list of numbers and a number k, return whether any two numbers from the list add up to k.
For example, given `[10, 15, 3, 7]` and k of 17, return true since 10 + 7 is 17.

* [**codechallenge_003.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_003.py): Given the root to a binary tree, implement serialize(root), which serializes the tree into a string,
and deserialize(s), which deserializes the string back into the tree.

* [**codechallenge_006.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_006.py):  Given an array of integers and a number k, where 1 <= k <= length of the array,
compute the maximum values of each subarray of length k.

For example, given array = `[10, 5, 2, 7, 8, 7]` and `k = 3`,
we should get: `[10, 7, 8, 8]`, since:
    `10 = max(10, 5, 2)`
    `7 = max(5, 2, 7)`
    `8 = max(2, 7, 8)`
    `8 = max(7, 8, 7)`
Do this in O(n) time and O(k) space. You can modify the input array in-place
and you do not need to store the results.
You can simply print them out as you compute them.


* [**codechallenge_009.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_009.py):  Given two singly linked lists that intersect at some point, find the intersecting node. The lists are non-cyclical.

For example, given
`A = 3 -> 7 -> 8 -> 10` and
`B = 99 -> 1 -> 8 -> 10`,
return the node with value 8.
* [**codechallenge_011.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_011.py):  You are given an M by N matrix consisting of booleans that represents a board.
Each True boolean represents a wall. Each False boolean represents a tile you can walk on.

Given this matrix, a start coordinate, and an end coordinate, return the minimum number
of steps required to reach the end coordinate from the start. If there is no possible path,
then return null. You can move up, left, down, and right. You cannot move through walls.
You cannot wrap around the edges of the board.

* [**codechallenge_015.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_015.py):  Given a singly linked list and an integer k, remove the kth last element from the list.
k is guaranteed to be smaller than the length of the list.

The list is very long, so making more than one pass is prohibitively expensive.

* [**codechallenge_016.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_016.py):  Given two strings, compute the edit distance between them.

The edit distance between two strings refers to the minimum number of character insertions,
deletions, and substitutions required to change one string to the other. For example, the
edit distance between 'kitten' and 'sitting' is three: substitute the 'k' for 's',
substitute the 'e' for 'i', and append a 'g'.


* [**codechallenge_020.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_020.py):  Given an array of strictly the characters 'R', 'G', and 'B', segregate the values of
the array so that all the Rs come first, the Gs come second, and the Bs come last.
You can only swap elements of the array.

Do this in linear time and in-place.
For example, given the array `['G', 'B', 'R', 'R', 'B', 'R', 'G']`,
it should become `['R', 'R', 'R', 'G', 'G', 'B', 'B']`.

* [**codechallenge_022.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_022.py):
The power set of a set is the set of all its subsets.
Write a function that, given a set, generates its power set.

For example, given the set `{1, 2, 3}`, it should return
`{{}, {1}, {2}, {3}, {1, 2}, {1, 3}, {2, 3}, {1, 2, 3}}`.
You may also use a list or array to represent a set.

* [**codechallenge_025.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_025.py):
Given an array of integers where every integer occurs three times 
except for one integer, which only occurs once, find and return the 
non-duplicated integer.

For example, given `[6, 1, 3, 3, 3, 6, 6]`, return `1`. 
Given `[13, 19, 13, 13]`, return `19`.

Do this in O(N) time and O(1) space.

* [**codechallenge_028.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_028.py):
Given a list of integers S and a target number k, write a function 
that returns a subset of S that adds up to k. If such a subset cannot 
be made, then return null.

Integers can appear more than once in the list. You may assume all 
numbers in the list are positive.

For example, given `S = [12, 1, 61, 5, 9, 2]` and `k = 24`, 
return `[12, 9, 2, 1]` since it sums up to `24`.

* [**codechallenge_030.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_030.py)
We can determine how "out of order" an array A is by counting the number of inversions it has. 
Two elements `A[i]` and `A[j]` form an inversion if `A[i] > A[j]` but `i < j`. That is, a smaller 
element appears after a larger element.

Given an array, count the number of inversions it has. Do this faster than `O(N^2)` time.
You may assume each element in the array is distinct.

For example, a sorted list has zero inversions. The array `[2, 4, 1, 3, 5]` 
has three inversions: `(2, 1), (4, 1)`, and `(4, 3)`. 

The array `[5, 4, 3, 2, 1]` has ten inversions: every distinct pair forms an inversion.



## These interview questions was asked by Microsoft

***

* [**codechallenge_010.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_010.py):  Given a dictionary of words and a string made up of those words (no spaces),
return the original sentence in a list. If there is more than one possible
reconstruction, return any of them. If there is no possible reconstruction, then return null.

For example, given the set of words 'quick', 'brown', 'the', 'fox', and the
string "thequickbrownfox", you should return `['the', 'quick', 'brown', 'fox']`.

Given the set of words 'bed', 'bath', 'bedbath', 'and', 'beyond', and the
string "bedbathandbeyond", return either `['bed', 'bath', 'and', 'beyond]`
or `['bedbath', 'and', 'beyond']`.


* [**codechallenge_018.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_018.py):  Compute the running median of a sequence of numbers. That is, given a stream of numbers,
print out the median of the list so far on each new element.

Recall that the median of an even-numbered list is the average of the two middle numbers.
For example, given the sequence `[2, 1, 5, 7, 2, 0, 5]`, your algorithm should print out:
`2`
`1.5`
`2`
`3.5`
`2`
`2`
`2`

* [**codechallenge_023.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_023.py):
You have an N by N board. Write a function that, given N, returns 
the number of possible arrangements of the board where N queens can 
be placed on the board without threatening each other, i.e. no two 
queens share the same row, column, or diagonal.


* [**codechallenge_040.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_040.py):
Given a 2D matrix of characters and a target word, write a function that returns 
whether the word can be found in the matrix by going left-to-right, or up-to-down.

For example, given the following matrix:

[['F', 'A', 'C', 'I'],

 ['O', 'B', 'Q', 'P'],

 ['A', 'N', 'O', 'B'],

 ['M', 'A', 'S', 'S']]

and the target word 'FOAM', you should return true, since it's the leftmost column. 
Similarly, given the target word 'MASS', you should return true, since it's the last row.


***

## Others

### Asked by Amazon

* [**codechallenge_029.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_029.py):
Implement a stack that has the following methods:

-- push(val), which pushes an element onto the stack

-- pop(), which pops off and returns the topmost element of the stack. 
If there are no elements in the stack, then it should throw an error or return null.--

-- max(), which returns the maximum value in the stack currently. 
If there are no elements in the stack, then it should throw an error or return null.

Each method should run in constant time.

* [**codechallenge_032.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_032.py):
Given a string, find the longest palindromic contiguous substring. If there are more than one with the maximum length, return any one.

For example, the longest palindromic substring of `"aabcdcb"` is `"bcdcb"`. The longest palindromic substring of `"bananas"` is `"anana"`.

* [**codechallenge_038.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_038.py):
Given a string s and an integer k, break up the string into multiple texts such that 
each text has a length of k or less. You must break it up so that words don't break 
across lines. If there's no way to break the text up, then return null.

You can assume that there are no spaces at the ends of the string and that there is
exactly one space between each word.

For example, given the string "the quick brown fox jumps over the lazy dog" and k = 10,
you should return: ["the quick", "brown fox", "jumps over", "the lazy", "dog"].
No string in the list has a length of more than 10.

* [**codechallenge_039.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_039.py):
An sorted array of integers was rotated an unknown number of times.
Given such an array, find the index of the element in the array in faster than linear time. If the element doesn't exist in the array, return null.

For example, given the array [13, 18, 25, 2, 8, 10] and the element 8, return 4 (the index of 8 in the array).

You can assume all the integers in the array are unique.


### Asked by Uber

* [**codechallenge_002.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_002.py):
Given an array of integers, return a new array such that each element at index i of the new array is the product of all the numbers in the original array except the one at i.

For example, if our input was `[1, 2, 3, 4, 5]`, the expected output would be `[120, 60, 40, 30, 24]`. If our input was [3, 2, 1], the expected output would be `[2, 3, 6]`.

_Follow-up_: what if you can't use division?

### Asked by Jane Street

* [**codechallenge_017.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_017.py):
Suppose you are given a table of currency exchange rates, represented as a 2D array. 
Determine whether there is a possible arbitrage: that is, whether there is some sequence 
of trades you can make, starting with some amount A of any currency, so that you can 
end up with some amount greater than A of that currency.

There are no transaction costs and you can trade fractional quantities.


### Asked by Quora

* [**codechallenge_019.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_019.py):
Given a string, find the palindrome that can be made by inserting the fewest number of characters 
as possible anywhere in the word. If there is more than one palindrome of minimum length that can 
be made, return the lexicographically earliest one (the first one alphabetically).

For example, given the string "race", you should return "ecarace", since we can add three letters 
to it (which is the smallest amount to make a palindrome). There are seven other palindromes that 
can be made from "race" by adding three letters, but "ecarace" comes first alphabetically.
As another example, given the string "google", you should return "elgoogle".


### Asked by Dropbox

* [**codechallenge_021.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_021.py):
Given the root to a binary search tree, find the second largest node in the tree.

* [**codechallenge_026.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_026.py):
Conway's Game of Life takes place on an infinite two-dimensional board of square cells. Each cell is either dead or alive, and at each tick, the following rules apply:

	Any live cell with less than two live neighbours dies.

	Any live cell with two or three live neighbours remains living.

	Any live cell with more than three live neighbours dies.

	Any dead cell with exactly three live neighbours becomes a live cell.

A cell neighbours another cell if it is horizontally, vertically, or diagonally adjacent.

Implement Conway's Game of Life. It should be able to be initialized with a starting list of live cell coordinates and the number of steps it should run for. Once initialized, it should print out the board state at each step. Since it's an infinite board, print out only the relevant coordinates, i.e. from the top-leftmost live cell to bottom-rightmost live cell.

You can represent a live cell with an asterisk (*) and a dead cell with a dot (.).

### Asked by Facebook

* [**codechallenge_027.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_027.py):
Given an unordered list of flights taken by someone, each represented as 
(origin, destination) pairs, and a starting airport, compute the person's itinerary. 
If no such itinerary exists, return null. If there are multiple possible itineraries, 
return the lexicographically smallest one. All flights must be used in the itinerary.

For example, given the list of flights `[('SFO', 'HKO'), ('YYZ', 'SFO'), ('YUL', 'YYZ'), ('HKO', 'ORD')]` 
and starting airport `'YUL'`, you should return the list `['YUL', 'YYZ', 'SFO', 'HKO', 'ORD']`.

Given the list of flights `[('SFO', 'COM'), ('COM', 'YYZ')]` and starting airport `'COM'`, 
you should return null.

Given the list of flights `[('A', 'B'), ('A', 'C'), ('B', 'C'), ('C', 'A')]` and starting airport `'A'`, 
you should return the list `['A', 'B', 'C', 'A', 'C']` even though `['A', 'C', 'A', 'B', 'C']` is 
also a valid itinerary. However, the first one is lexicographically smaller.

* [**codechallenge_033.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_033.py)
Given a array of numbers representing the stock prices of a company in 
chronological order, write a function that calculates the maximum profit 
you could have made from buying and selling that stock once. You must 
buy before you can sell it.

For example, given `[9, 11, 8, 5, 7, 10]`, you should return `5`, since you 
could buy the stock at 5 dollars and sell it at 10 dollars.


* [**codechallenge_041.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_041.py):
Given a multiset of integers, return whether it can be partitioned into two subsets whose sums are the same.

For example, given the multiset {15, 5, 20, 10, 35, 15, 10}, it would return true,
since we can split it up into {15, 5, 10, 15, 10} and {20, 35}, which both add up to 55.

Given the multiset {15, 5, 20, 10, 35}, it would return false, since we can't split it
up into two subsets that add up to the same sum.


* [**codechallenge_044.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_044.py):
Given a list of integers, return the largest product that can be made by multiplying any three integers.

For example, if the list is [-10, -10, 5, 2], we should return 500, since that's -10 * -10 * 5.

You can assume the list has at least three integers.



### Asked by Sigma

* [**codechallenge_031.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_031.py):
Using a function rand5() that returns an integer from 1 to 5 (inclusive) with uniform probability, implement a function rand7() that returns an integer from 1 to 7 (inclusive).


### Asked by Apple


* [**codechallenge_036.py**](https://github.com/hurricanemark/DailyCodingChallenge/blob/master/codechallenge_036.py):
Implement a queue using two stacks. Recall that a queue is a FIFO (first-in, first-out) 
data structure with the following methods: enqueue, which inserts an element into the 
queue, and dequeue, which removes it.

