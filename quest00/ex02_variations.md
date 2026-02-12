# Exercise 2: Strengthening Through Variations

def is_palindrome(text):
    s = ''.join(c.lower() for c in text if c.isalnum())

    left = 0
    right = len(s) - 1

    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1

    return True


user_input = input()
print(is_palindrome(user_input))

