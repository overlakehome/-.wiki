<iframe width="800" height="500" frameborder="0" src="http://pythontutor.com/iframe-embed.html#code=x+%3D+%5B1,+2,+3%5D%0Ay+%3D+%5B4,+5,+6%5D%0Az+%3D+%5Bx,+10,+y%5D%0A%0Adef+fib(n,+m+%3D+%7B0%3A+0,+1%3A+1%7D)%3A%0A++++if+n+%3C+2%3A%0A++++++++return+1%0A++++if+not+n+in+m%3A%0A++++++++m%5Bn%5D+%3D+fib(n+-+1,+m)+%2B+fib(n-2,+m)%0A++++return+m%5Bn%5D%0A%0Ax+%3D+fib(10)%0Aprint(%5Bx%5D)&cumulative=false&heapPrimitives=false&drawParentPointers=true&textReferences=false&showOnlyOutputs=false&py=3&curInstr=0&codeDivWidth=350&codeDivHeight=400"> </iframe>

#### Cookie Clicker

```ruby
module CodeJam
  def self.solve(tc, c, f, x)
    e, m = 0.0, 1e6
    g = 2.0
    begin
      m = e + x/g
      e += c/g
      g += f
      d = m - (e + x/g)
    end until d < 1e-6
    sprintf('Case #%d: %.7f', tc, m)
  end
end

=begin
Input
4
30.0 1.0 2.0
30.0 2.0 100.0
30.50000 3.14159 1999.19990
500.0 4.0 2000.0
=end
```

#### Mine Sweeper

```ruby
module CodeJam
  def self.solve(tc, r, c, m)
    g = mine_field([r, c].min, [r, c].max, m)
    g = g.transpose if g && r > c
    s = g ? g.map { |e| e.join('') }.join("\n") : "Impossible"
    sprintf("Case #%d (%d x %d of %d mines):\n%s", tc, r, c, m, s)
  end

  def self.mine_field(r, c, m)
    n = r * c - m
    if r == 1 || n >= 4 && n != 5 && n != 7
      g = Array.new(r) { Array.new(c, '*') }
      r.times { |j| (n/r).times { |i| g[j][i] = '.' } }
      (n%r).times { |j| g[j][n/r] = '.' }
      g[r-1][n/r-1], g[1][n/r] = '*', '.' if n%r == 1
      g[0][0] = 'c' if n > 0
      g
    end
  end
end
```

```bash
Case #31 (4 x 5 of 0 mines):
c....
.....
.....
.....
Case #32 (4 x 5 of 1 mines):
c....
.....
.....
....*
Case #33 (4 x 5 of 2 mines):
c....
.....
....*
....*
Case #34 (4 x 5 of 3 mines):
c....
.....
....*
...**
Case #35 (4 x 5 of 4 mines):
c...*
....*
....*
....*
Case #36 (4 x 5 of 5 mines):
c...*
....*
....*
...**
Case #37 (4 x 5 of 6 mines):
c...*
....*
...**
...**
Case #38 (4 x 5 of 7 mines):
c...*
....*
...**
..***
```

#### Deceitful War

```ruby
module CodeJam
  def self.solve(tc, n, k)
    y = deceitful_war(n.dup, k.dup)
    z = war(n, k)
    "Case ##{tc}: #{y} #{z}"
  end

  def self.deceitful_war(n, k)
    w = 0
    until n.empty?
      if n[-1] < k[-1]
        a = n.shift
        b = k.pop
      else
        a = n.pop
        b = k.pop
      end
      w += 1 if a > b
    end
    w
  end

  def self.war(n, k)
    w = 0
    h = k.each_with_index.reduce({}) { |h, (e, i)| h[e] = i; h }
    until n.empty?
      a = n.shift
      b = k.bsearch { |x| x > a && x != -1 }
      b = k[k.index { |x| x != 0 }] unless b
      k[h[b]] = 0
      w += 1 if a > b
    end
    w
  end
end
```
