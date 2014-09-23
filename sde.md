* [algorithm design manual](https://github.com/henry4j/-/blob/master/man/manual.md)
* [cramming interview](https://github.com/henry4j/-/blob/master/man/crammer.md)
* [algorithm problems](https://github.com/henry4j/-/blob/master/man/problems.md)
* [algorithm questions](https://github.com/henry4j/-/blob/master/man/questions.md)
* [java concurrency](https://github.com/henry4j/-/blob/master/man/fiber.md) - [cheat](http://github.com/henry4j/-/blob/master/algorist/beans/src/com/henry4j/Fiber.java)
* [java 8](http://github.com/henry4j/-/blob/master/algorist/beans/src/com/henry4j/Beans.java)

***

Q: how big should the hash table be? With bucketing, m should be about the same as the maximum number of items you expect to put in the table. With open addressing, make it (say) 30% larger or more.

```ruby
class BNode
  attr_accessor :value, :left, :right, :parent

  def initialize(value = nil, left = nil, right = nil, parent = nil)
    @value = value; @left = left; @right = right; @parent = parent
  end
end

class Edge
  attr_accessor :y, :weight

  def initialize(y, weight = 1)
    @y = y; @weight = weight
  end
end
```

```ruby
class SNode
  attr_accessor :value, :next_

  def initialize(value, next_ = nil)
    @value = value; @next_ = next_
  end
end

class DNode
  attr_accessor :value, :prev_, :next_

  def initialize(value, next_ = nil, prev_ = nil)
    @value = value; @prev_ = prev_; @next_ = next_
  end
end
```

```ruby
class MinStack
  def initialize
    @stack = []
    @minimum = nil
  end
end
```

```ruby
class BinaryHeap # min-heap by default, http://en.wikipedia.org/wiki/Binary_heap
  # http://docs.oracle.com/javase/7/docs/api/java/util/PriorityQueue.html
  # a binary heap is a complete binary tree, where all levels but the last one are fully filled, and
  # each node is smaller than or equal to each of its children according to a comparer specified.
  # In Java, new PriorityQueue<Node>(capacity, new Comparator<Node>() {
  #     public int compare(Node a, Node b) { return a.compareTo(b) }
  # });
  def initialize(comparer = lambda { |a, b| a <=> b }) # min-heap by default
    @heap = []
    @comparer = comparer
  end
end
```

```ruby
@@graph = <<HERE
    A0 ---⟶ D3 ⟶ F5
    │ ↖   ↗ │     │
    │   C2    │     │
    ↓ ↗  ↘  ↓     ↓
    B1 ⟵--- E4 ⟶ G6
HERE

edges = []
edges[0] = [Edge.new(1), Edge.new(3)]
edges[1] = [Edge.new(2)] # B1 → C2
edges[2] = [Edge.new(0), Edge.new(3), Edge.new(4)] # C2 → A0, D3, D4
edges[3] = [Edge.new(4), Edge.new(5)] # D3 → E4, F5
edges[4] = [Edge.new(1), Edge.new(6)] # E4 → B1, G6
edges[5] = [Edge.new(6)]
edges[6] = []
```

```ruby
module Search
  def self.backtrack(candidate, expand_out, reduce_off)
    unless reduce_off.call(candidate)
      expand_out.call(candidate).each do |e|
        candidate.push e
        backtrack(candidate, expand_out, reduce_off)
        candidate.pop
      end
    end
  end

  # a k-combination of a set S is a subset of k distinct elements of S, and 
  # the # of k-combinations is equals to the binomial coefficient, n! / (k! * (n-k)!).
  def self.combination(ary, k = nil, n = ary.size)
    nCk = []
    expand_out = lambda { |c| [ary[c.size], nil] }
    reduce_off = lambda { |c| nCk << c.compact if c.size == n }
    Search.backtrack([], expand_out, reduce_off)
    (k ? nCk.select { |c| c.size == k } : nCk).uniq
  end

  # a k-permutation of a set S is an ordered sequence of k distinct elements of S, and 
  # the # of k-permutation of n objects is denoted variously nPk, and P(n,k), and its value is given by n! / (n-k)!.
  def self.permutation(ary, n = ary.size)
    nPn = []
    indices = (0...n).to_a
    expand_out = lambda { |p| indices - p }
    reduce_off = lambda { |p| nPn << p.map { |i| ary[i] } if p.size == n }
    Search.backtrack([], expand_out, reduce_off)
    nPn.uniq
  end

  def self.permutate(ary, n = ary.size)
    if 0 == n
      [ ary.dup ]
    else
      h = {}
      (0...n).
        select { |i| h[ary[i]] = true unless h[ary[i]] }.
        map do |i|
          ary[n-1], ary[i] = ary[i], ary[n-1]
          p = permutate(ary, n-1)
          ary[n-1], ary[i] = ary[i], ary[n-1]
          p
        end.reduce(:+)
    end
  end

  def self.permutate_succ(ary, n = ary.size)
    (n-1).downTo(1) do |i|
      if ary[i] > ary[i-1]
        ((n-i)/2).times { |j| ary[i+j], ary[n-1-j] = ary[n-1-j], ary[i+j] }
        (i...n).each { |j| if ary[j] > ary[i-1]; ary[i], ary[j] = ary[j], ary[i]; return end }
      end
    end
    (n/2).times { |j| ary[j], ary[n-1-j] = ary[n-1-j], ary[j] }
  end

  # http://www.youtube.com/watch?v=p4_QnaTIxkQ
  def self.queens_in_peace(n)
    answers = []
    peaceful_at = lambda do |queens, c|
      queens.size.times.all? { |i| (queens[i] != c) && (queens.size - i).abs != (queens[i] - c).abs }
    end

    expand_out = lambda do |queens|
      n.times.select { |c| peaceful_at.call(queens, c) }
    end

    reduce_off = lambda do |queens|
      answers << queens.dup if queens.size == n
    end

    Search.backtrack([], expand_out, reduce_off)
    answers
  end
end
```

```ruby
def self.minimal_coins(k, denominations, memos = {0 => []})
  memos[k] ||= denominations.
    select { |d| d <= k }.
    map { |d| [d] + minimal_coins(k-d, denominations, memos) }.
    min_by { |coins| coins.size }
end
```

```ruby
# http://en.wikipedia.org/wiki/Longest_common_substring_problem
def self.longest_common_substring(a, b) # best solved by suffix tree
  n, m = a.size, b.size
  memos = []
  longest = []
  1.upto(n) do |i|
    memos[i] = []
    1.upto(m) do |j|
      if a[i-1] == b[j-1]
        l = memos[i][j] = 1 + (memos[i-1][j-1] || 0)
        s = a[i-l, l]
        longest << s if longest.empty? || l == lonest[0].size
        longest.replace([s]) if l > longest[0].size
      end
    end
  end
  longest
end
```

```ruby
def self.edit_distance(s, t, whole = true, i = s.size, j = t.size, memos = {}) 
  memos[i] ||= {}
  memos[i][j] ||= case
  when 0 == i then whole ? j : 0
  when 0 == j then i
  else
    [
      edit_distance(s, t, i-1, j, memos) + 1,
      edit_distance(s, t, i, j-1, memos) + 1,
      edit_distance(s, t, i-1, j-1, memos) + (s[i-1] == t[j-1] ? 0 : 1)
    ].min
  end
end
```

```ruby
class LRUCache
  def initialize(capacity = 1)
    @capacity = capacity
    @hash = {}
    @head = @tail = nil
  end

  def put(k, v)
    @hash[k] and delete_node(@hash[k])
    push_node(DNode.new([k, v]))
    @hash[k] = @tail
    @hash.delete(shift_node.value[0]) while @hash.size > @capacity
    self
  end

  def get(k)
    if @hash[k]
      delete_node(@hash[k])
      push_node(@hash[k])
      @tail.value[1]
    end
  end

  def delete_node(node)
    if @head != node
      node.prev_.next_ = node.next_
    else
      (@head = @head.next_).prev_ = nil
    end
    if @tail != node
      node.next_.prev_ = node.prev_
    else
      (@tail = @tail.prev_).next_ = nil
    end
    self
  end

  def push_node(node) # push at tail
    node.next_ = nil
    node.prev_ = @tail
    if @tail
      @tail.next_ = node
      @tail = @tail.next_
    else
      @head = @tail = node
    end
    self
  end

  def shift_node # pop at head
    if @head
      head = @head
      if @head.next_
        @head = @head.next_
        @head.prev_ = nil
      else
        @head = @tail = nil
      end
      head
    end
  end

  def to_a() @head.to_a end
  def to_s() @head.to_s end

  private :delete_node, :push_node, :shift_node
end
```

```ruby
class CircularBuffer
  def initialize(capacity)
    @ary = Array.new(capacity+1)
    @head = @tail = 0
  end
end
```

```ruby
def self.has_cycle?(edges, directed)
  edges.each_index.any? do |v|
    entered = []
    exited = []
    tree_edges = [] # keyed by children; also called parents map.
    back_edges = [] # keyed by ancestors, or the other end-point.
    enter = lambda { |v| entered[v] = true unless entered[v] }
    exit = lambda { |v| exited[v] = true }
    cross = lambda do |x, e|
      if not entered[e.y]
        tree_edges[e.y] = x 
      elsif (!directed && tree_edges[x] != e.y) || (directed && !exited[x])
        (back_edges[e.y] ||= []) << x # x = 1, e.y = 0
      end
    end
    Graph.dfs(v, edges, enter, nil, cross)
    !back_edges.empty?
  end
end
```