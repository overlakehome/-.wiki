##### Python Cheats

* [python quick reference@poznan](http://www.cs.put.poznan.pl/csobaniec/software/python/py-qrc.html), [python cheatsheet@uwaterloo](http://cscircles.cemc.uwaterloo.ca/cheatsheet/)
* [visualize@uwaterloo](http://cscircles.cemc.uwaterloo.ca/visualize), [visualize@pythontutor](http://pythontutor.com/visualize.html), [python 4 stat. learning](http://www.datarobot.com/blog/introduction-to-python-for-statistical-learning/), [python 101](http://nbviewer.ipython.org/urls/bitbucket.org/hrojas/learn-pandas/raw/master/lessons/Python_101.ipynb), [python cookbook](http://chimera.labs.oreilly.com/books/1230000000393/ch01.html), [cs in python](http://interactivepython.org/runestone/static/thinkcspy/toc.html), [FP in python](http://www.cs.hmc.edu/csforall/FunctionalProgramming/functionalprogramming.html), [Py Style Guide](https://google-styleguide.googlecode.com/svn/trunk/pyguide.html#List_Comprehensions)
* **[dictionary](http://www.programiz.com/python-programming/dictionary)**, [data structures](http://docs.python.org/3/tutorial/datastructures.html), [deque](http://docs.python.org/3/library/collections.html#deque-objects), [heapq](http://docs.python.org/3/library/heapq.html), [string methods](http://docs.python.org/3.4/library/stdtypes.html#string-methods), [format examples](https://docs.python.org/3/library/string.html#format-examples), [itertools](http://docs.python.org/3/library/itertools.html#itertools-recipes), [functools](http://docs.python.org/3/library/functools.html), [built-in functions](http://docs.python.org/3/library/functions.html), [augmented-assignments](http://docs.python.org/3.4/reference/simple_stmts.html#augmented-assignment-statements), [tricks](http://sahandsaba.com/thirty-python-language-features-and-tricks-you-may-not-know.html)
* [algorithms in python](http://www.astro.sunysb.edu/steinkirch/reviews/algorithms_in_python.pdf), [python algorithms](http://www.amazon.com/gp/product/148420056X/)

```python
class PriorityQueue: # requires import heapq
    def __init__(self, key=None):
        self._q = []
        self._key = (lambda e: e) if key is None else key

    def offer(self, e):
        heapq.heappush(self._q, (self._key(e), e))
        return self

    def poll(self):
        return heapq.heappop(self._q)[-1] if self._q else None

def n_grams(a, n):
    z = (islice(a, i, None) for i in range(n))
    return zip(*z)
bigrams = tuple(n_grams((1, 2, 3, 4), 2))

from collections import deque
deq = deque(maxlen=4)
for i, e in enumerate(reversed(range(10))):
    deq.append((i, e))
deq.appendleft((10, -1))
deq.pop()
deq.popleft()

def dedupe(iterable, key=None):
    seen = set()
    for e in iterable:
        v = e if key is None else key(e)
        if e not in seen:
            yield e
        seen.add(v)

def histogram(a):
    d = {}
    for e in a:
        d[e] = d.get(e, 0) + 1
    return d

a = (4, 2, 5, 9, 9, 8, 8, 7, 7, 9)
d = histogram(a)
d = dict((e, a.count(e)) for e in a)

import heapq
mode1 = max(d, key=d.get)
mode1 = min(d.items(), key=lambda kv: -kv[1])[0]
mode5 = heapq.nlargest(5, d, key=d.get) # requires import heapq
mode5 = sorted(d, key=d.get, reverse=True)[:5]
dict(sorted(d.items(), key=lambda kv: (kv[1], kv[0]))[-5:])

{k:d[k] for k in d.keys() - {'z', 'x'}}
{k:v for k, v in d.items() if k not in ('z', 'x')}

[i + 1 for i in a if i % 3 == 0] # select and map
[i for i in [i + 1 for i in a] if i % 3 == 0] # map and select

first_or_none = next((e for e in a if e % 3 == 2), None)

a = [None, 1, 2, 3]
for i, e in zip(range(len(a)-1, -1, -1), reversed(a)):
    if e is not None:
        last = i
        break
else:
    last = None

def read_data(location):
    if location.startswith(('http:', 'https:', 'ftp:')):
        return urlopen(location).read()
    else:
        with open(location) as f:
            return f.read()

sentence = 'Hello, World!'
' '.join([word.capitalize() for word in reversed(sentence.split())])

letters = ['a', 'b', 'c']
[a.capitalize() for a in letters]

capitalize = lambda x: x.capitalize()
list(map(capitalize, letters))

list(map(str.capitalize, ['a', 'b', 'c']))
```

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
fib = lambda n, memo={0:0, 1:1}: memo.get(n) or memo.setdefault(n, fib(n-1, memo) + fib(n-2, memo)) if n >= 0 else None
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

##### [Stat. Learning in Python](http://www.datarobot.com/blog/category/stat-learning/) on [OSX](http://fnl.es/installing-a-full-stack-python-data-analysis-environment-on-osx.html) [Mavericks](http://jeetworks.org/setting-up-a-python-scientific-environment-numpy-scipy-pandas-statsmodels-etc-in-os-x-10-9-mavericks/) - [OLS](http://nbviewer.ipython.org/github/henry4j/-/blob/master/man/2.ordinary_least_squares_in_python3.ipynb), [multiple/polynomial regression models](http://nbviewer.ipython.org/github/henry4j/-/blob/master/man/3.multiple_regression_in_python3.ipynb)

##### How to install iPython on Mac OSX

```bash
brew install python3
brew install gfortran # or, brew install gcc
curl http://python-distribute.org/distribute_setup.py | python3 
curl http://raw.github.com/pypa/pip/master/contrib/get-pip.py | python3

pip3 install ipython[zmq,qtconsole,notebook,test]
pip3 install numpy
pip3 install scipy
pip3 install pandas
pip3 install networkx
pip3 install Cython
pip3 install patsy
pip3 install -U rpy2
pip3 install statsmodels
git clone http://github.com/statsmodels/statsmodels; cd statsmodels; pip3 install .
pip3 install scikit-learn
git clone http://github.com/scikit-learn/scikit-learn; cd scikit-learn; pip3 install .
```

##### How to install iPython on Android

```
apt-get update -y
apt-get upgrade -y
apt-get install gfortran -y
apt-get install python -y
apt-get install python-pip -y
apt-get install python-dev -y
pip install functools32
pip install ipython[zmq,notebook] --upgrade
```

##### Python Resources

* [SOLID principles in Python](http://www.slideshare.net/DrTrucho/python-solid)
* [One way to do it? (Ruby vs Python)](http://www.senktec.com/2013/09/one-way-to-do-it/)
* [Python for Ruby Programmers](http://www.youtube.com/watch?v=PvMDPYSlki4)
* http://eradman.com/posts/ruby-python.html
* http://grschafer.com/guides/2013/08/20/ruby-and-python-by-example/
* http://refcardz.dzone.com/refcardz/core-python
* [Code like Pythonista](http://speakerdeck.com/astreal/best-practices-and-coding-style-for-python)
* [The 'ugliness' of Python](http://wit.io/posts/the-ugliness-of-python)
* [Port to Python 3](http://www.diveintopython3.net/porting-code-to-python-3-with-2to3.html)
* [Ruby vs Python](http://www.senktec.com/2013/06/ruby-vs-python/)

#### Ruby Resources

* http://josepferrandiz.blogspot.com/2012/12/bigger-data-with-ruby-python-and-r.html
* http://batsov.com/articles/2013/09/03/a-couple-of-useful-extensions-to-rubys-enumerable-module/
* http://batsov.com/articles/2013/09/26/the-elements-of-style-in-ruby-number-11-invoking-lambdas-slash-procs/
* http://batsov.com/articles/2013/12/04/using-rubys-each-with-object/
* http://batsov.com/articles/2014/02/17/the-elements-of-style-in-ruby-number-13-length-vs-size-vs-count/