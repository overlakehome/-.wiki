##### Idiomatic Python

* http://cscircles.cemc.uwaterloo.ca/visualize vs. http://pythontutor.com/visualize.html
* http://cscircles.cemc.uwaterloo.ca/cheatsheet/ and http://cscircles.cemc.uwaterloo.ca/12-tips/

##### Python 1-liners

* http://code.activestate.com/recipes/277600-one-liner-frequency-count/
* http://martin-thoma.com/python-one-liners-for-project-euler/
* http://stackoverflow.com/questions/4935957/fibonacci-numbers-with-an-one-liner-in-python-3
* http://stackoverflow.com/questions/7076108/sorting-the-content-of-a-dictionary-by-the-value-and-by-the-key
* http://stackoverflow.com/questions/268272/getting-key-with-maximum-value-in-dictionary
* http://stackoverflow.com/questions/7197315/5-maximum-values-in-a-python-dictionary

```python
d = {'x': 1, 'y': 2, 'z': 3}
%timeit -n 1000 -r 100 {k:d[k] for k in d.keys() - {'z', 'x'}}
%timeit -n 1000 -r 100 {k:v for k, v in a.items() if k not in ('z', 'x')}

first_or_none = next((x for x in some_list if match(x)), None)
mode = max(dict((x, v.count(x)) for x in v).items(), key=lambda i: i[1])[0]
max(A, key=A.get)
sorted(A, key=A.get, reverse=True)[:5]

import heapq
heapq.nlargest(5, A, key=A.get)

def read_data(location):
    if location.startswith(('http:', 'https:', 'ftp:')):
        return urlopen(location).read()
    else:
        with open(location) as f:
            return f.read()
```

##### Ref

* http://www.tutorialspoint.com/python/python_dictionary.htm
* http://chimera.labs.oreilly.com/books/1230000000393/ch01.html
* http://nbviewer.ipython.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/Python_101.ipynb
* http://docs.python.org/3/library/itertools.html#itertools-recipes
* http://docs.python.org/3/library/functools.html
* http://interactivepython.org/runestone/static/thinkcspy/toc.html
* http://stephensugden.com/crash_into_python/
* http://anandology.com/python-practice-book/functional-programming.html
* http://hackab.it/2013/05/thinking-functional-programming/ - thinking in FP.
* http://www.cs.hmc.edu/csforall/FunctionalProgrammingDeux/functionalprogrammingdeux.html
* http://www.cs.put.poznan.pl/csobaniec/software/python/py-qrc.html - python 3 quick ref.
* https://docs.python.org/3/tutorial/datastructures.html - python data structures.
* http://www.opensourceforu.com/2012/05/functional-programming-and-python/ - python 2.6.

##### iPython

* http://cloud.sagemath.com
* http://nbviewer.ipython.org/github/henry4j/-/blob/master/pythonista/kaggle.ipynb

##### Cheat Sheet

##### Python Tricks http://en.literateprograms.org/Fibonacci_numbers_(Python)

```python
import urllib.request, urllib.parse, urllib.error
print(urllib.request.urlopen('http://diveintopython3.org/').read())

with urllib.request.urlopen('http://diveintopython3.org/') as io:
  text = io.read()

with urllib.urlopen(url) as io:
  text = io.read()

with open("/tmp/io.txt") as io:
  for line in io:
    print(line)
```

```python
# In Ruby, def fib(n, memo={0=>1, 1=>1}) memo[n] ||= fib(n-1, memo) + fib(n-2, memo) if n >= 0 end
fib = lambda n, memo={0:0, 1:1}: n >= 0 and (memo.get(n) or memo.setdefault(n, fib(n-1, memo) + fib(n-2, memo))) or None
fib(-1) == None

fib = lambda n, memo={0:0, 1:1}: memo.get(n) or memo.setdefault(n, fib(n-1, memo) + fib(n-2, memo)) if n >= 0 else None
fib(-1) == None

fib = lambda n: reduce(lambda r, n: [r[1], r[0] + r[1]], range(n), [0, 1])[0]

@lru_cache(maxsize = None)
def fib(n):
  return fib(n-1) + fib(n-2) if > 1 else n

def fib(n):
  a, b = 0, 1
  for i in range(n):
    a, b = b, a + b
  return a

def fib():
  a, b = 0, 1
  while True:
    yield a
    a, b = b, a + b
```

```python
# list comprehension
[i + 1 for i in a if i % 3 == 0] # select and map
[i for i in [i + 1 for i in a] if i % 3 == 0] # map and select
```

```python
sorted_items = sorted(items, key=lambda item: item['width'])
```

```python
' '.join([word.capitalize() for word in reversed(sentence.split())])
```

```python
letters = ['a', 'b', 'c']
[a.capitalize() for a in letters]

capitalize = lambda x: x.capitalize()
list(map(capitalize, letters))

list(map(str.capitalize, ['a', 'b', 'c']))
```

```python
s = 'string-with-palindromes-like-abbalabba'
l = len(s)
[s[x:y] for x in range(l) for y in range(x,l+1) if p(s[x:y])] 
```

##### Python Core

* http://eradman.com/posts/ruby-python.html
* http://grschafer.com/guides/2013/08/20/ruby-and-python-by-example/
* http://refcardz.dzone.com/refcardz/core-python
* [Code like Pythonista](http://speakerdeck.com/astreal/best-practices-and-coding-style-for-python)
* [Python for Ruby Programmer](http://speakerdeck.com/mleone/python-for-ruby-programmers)
* [The 'ugliness' of Python](http://wit.io/posts/the-ugliness-of-python)
* [Port to Python 3](http://www.diveintopython3.net/porting-code-to-python-3-with-2to3.html)
* [Ruby vs Python](http://www.senktec.com/2013/06/ruby-vs-python/)
* [One way to do it? (Ruby vs Python)](http://www.senktec.com/2013/09/one-way-to-do-it/)
* [SOLID principles in Python](http://www.slideshare.net/DrTrucho/python-solid)
* http://www.youtube.com/watch?v=PvMDPYSlki4

#### Resources

* http://josepferrandiz.blogspot.com/2012/12/bigger-data-with-ruby-python-and-r.html

#### Rubyist

* http://batsov.com/articles/2013/09/03/a-couple-of-useful-extensions-to-rubys-enumerable-module/
* http://batsov.com/articles/2013/09/26/the-elements-of-style-in-ruby-number-11-invoking-lambdas-slash-procs/
* http://batsov.com/articles/2013/12/04/using-rubys-each-with-object/
* http://batsov.com/articles/2014/02/17/the-elements-of-style-in-ruby-number-13-length-vs-size-vs-count/