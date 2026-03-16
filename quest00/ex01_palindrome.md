# Exercise 1: THe Palindrome Challenge

Step 1: Pseudocode
Function Pseudocode
start
Input s
Set reverse to reverse of s
if s is equal to reverse then it is palindrome
else is not a palindrome
end

#Implemented solution in Python

s = input()
reverse = s[::-1] #slicing a string

if( s == reverse): #comparing 2 string
    print("yes it is palindrome") #check if it palindrome
else:
    print("No it is not palindrome") #check if not palindrome

Step 2 Use AI to learn:

The time complexity: String slicing s[::-1] creates a new string.
This takes O(n) time, where n is the length of the string

Edge cases might I miss: Your function → Not palindrome
But logically it is one (ignoring punctuation and case).

Are there better approaches: No asymptotically faster approach exists for checking a string palindrome.

Step 3 Reflection

I learn how to start using python
My understanding getting better than before
Yes I can now write similar functions
