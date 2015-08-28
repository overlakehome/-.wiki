Y: How would you write a program that rotating an image 90 degree?  
X: Let me clarify functionality (or, let me know make sure I understand the problem.)  
Y: Sure  
X: Here is example input and output. Given matrix A, output is matrix B  

```
 1  2  3  4  5      21 16 11  6  1 
 6  7  8  9 10      22 17 12  7  2
11 12 13 14 15   -> 23 18 13  8  3 
16 17 18 19 20      24 19 14  9  4
21 22 23 24 25      25 20 15 10  5
       A                  B
```

Y: Yes, you should.  
X: Do you have any time and space (or performance/scalability) requirements? e.g. Can I use a list?  
Y: Yes, you can.  
X: Here is an idea. Let me know what you think.  
I would divide by strip like {1,2,3,4}{5,10,15,20}{22,23,24,25}{16,11,16,21}.  
I will use 2 loops and range for outer loop will be n/2 times.  
In inner loop of scanning the the strip, the elements will be moving 90 degree.  
To move elements, I will define a list to save the top strip. Elements in Top strip are assigned to Save list
and then elements in left strip are assigned to Top, Bottom to Left, Right to Bottom, Save to Right.  
  
Once loops are completed, the list will be returned. What do you think?  
Y: Sounds reasonable.  
X: Can I implement it?  
  
```python
def rotate90(m):
n = len(m)
for i in n/2 : 
 for j in (i, n-1-j) : 
  save = m[j][i]
  m[j][i] = m[n-1-j][i]
  m[n-1-j][i] = m[n-1-j][n-1-i]
  m[n-1-j][n-1-i] = m[j][n-1-i]
  m[j][n-1-i] = save
```
Y: How would you design test cases?
X: I would think if positive and negative test cases.
Here are negative cases:
* Given None, it should raise an exception.
Here are positive cases:
* Given "" (empty string)
* Given "1", it should return "1"
```
* Given 1 2                    3 1
        3 4   it should return 4 2
```
* 1 x 1, 2x2, 3x3, 4x4, 5x5

What do you think?  
Y: You nailed this problem. Do you have any questions about this job or our company?