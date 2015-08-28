Y: How would you write a program that can tell if a string has all unique chars?  
X: Let me clarify functionality (or, let me know make sure I understand the problem.  
Y: Sure  
X: Here is example input and output. Given "abc", return True. Given "brb", return False.  
Y: Yes, you should.  
X: Do you have any time and space (or performance/scalability) requirements? e.g. Can I use a map or dictionary?  
Y: Yes, you can.  
X: Here is an idea. Let me know what you think.  
I would build a histogram or a dictionary of frequencies keyed by each distinct character. In a loop of scanning the input string, I will set a frequency value to 1 if a char is unseen and +1 if it is seen before.  
In another loop of scanning the dictionary, I will return False if a value is greater than 1, or return True. What do you think?  
Y: Sounds reasonable.  
X: Can I implement it?  

```python
# I'd validate input args, e.g., None or "" empty strings.
d = {}
for e in s:
  if e in d:
    d[e] += 1
  else:
    d[e] = 1
for v in d.items:
   if v > 1:
     return False
else:  # else case for "for" loop.
  return True
```

Y: What is the time and space complexity of your algorithm/solution?  
X: It's a linear time & space algorithm. It runs in O(n) time and O(n) space.  

Y: What if you can't use an addition memory? Can you do it in O(1) space?  
X: I'm afraid that we need a nested loop which runs in O(n<sup>2</sup>) time.  
   (also called, n-squared, or quadratic time). What do you think?  
Y: That sounds reasonable.  
X: Here is an idea.  

```python
n = len(s)
for i, e in enumerate(s):
  for j in range(i+1, n):
    if s[i] == s[j]:
      return False
else:  # else for the outer-most `for` loop.
  return True
```

Y: How would you design test cases?  
X: I would think of positive and negative test cases.  
Here are negative cases:  
* Given None, it should raise an exception.  
Here are positive cases:  
* Given "" (empty string), it should return True.  
* Given "abc", it should return True.  
* Given "aba", it should return False.  

What do you think?  
Y: You nailed down this problem. Do you have any questions about this job or our company?  