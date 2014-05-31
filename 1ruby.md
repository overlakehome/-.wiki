* Ruby Style http://github.com/bbatsov/ruby-style-guide
* Ruby Loops http://www.skorks.com/2009/09/a-wealth-of-ruby-loops-and-iterators/

```ruby
a = [1, 2, 3, 2, 3, 3]
s = 0
a.each { |e| s += e }
a.each_index { |i| s += a[i] }
a.size.times { |i| s += a[i] }
(0...a.size).each { |i| s += a[i] }

(0..99).each { |e| s += e }
s, i = 0, 0
s, i = s+i, i+1 while i < 100
while i < 100
  s += i; i += 1
end
for e in 0..9
  s += e
end

a = [1, 2, 3, 1, 2, 1, 4, 4, 4]
h = a.each_with_object({}) { |e, h| h[e] = (h[e] || 0) + 1 }
h.each { |k, v| break odd = k if v.odd? }
h.max_by { |k, v| v }[0]
h.group_by { |k, v| v }.max[1].map { |k, v| k }

s = "abcbcc"
h = {}
s.chars { |c| h[c] = (h[c] || 0) + 1 }
s.length.times { |i| c = s[i]; h[c] = h.key?(c) ? h[c]+1 : 1 }

'A'.ord != 65.chr
a[0], a[-1] = a[-1], a[0]

q = []
q.push(0).pop == 0 # stack
q.push(1).shift == 1 # queue

def square2(i)
  i * i
end

square = lambda do |i|
  i * i
end

square2(5) == 25
square.call(5) == 25
```