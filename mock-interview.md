```ruby
def self.quicksort_first!(ary, k = 1, left = 0, right = ary.length - 1)
  Arrays.quickfind_first!(ary, k, left, right, true)
end

def self.quickfind_first!(ary, k = 1, left = 0, right = ary.length - 1, sort = false)
  # http://en.wikipedia.org/wiki/Selection_algorithm#Optimised_sorting_algorithms
  if right > left
    pivot = left + rand(right - left + 1) # select pivot between left and right
    pivot = partition(ary, left, right, pivot)
    quickfind_first!(ary, k, left, pivot-1, sort) if sort || pivot > left+k
    quickfind_first!(ary, left+k - pivot-1, pivot+1, right, sort) if pivot < left+k
  end
  ary
end

def self.partition(ary, left, right, pivot)
  ary[pivot], ary[right] = ary[right], ary[pivot]
  pivot = left
  (left..right-1).each do |i|
    if ary[i] < ary[right]
      ary[pivot], ary[i] = ary[i], ary[pivot]
      pivot = pivot + 1
    end
  end
  ary[pivot], ary[right] = ary[right], ary[pivot]
  pivot
end
```

```ruby
def find_path_of_sum_in_linear_time(x, sum, breadcrumbs = [], prefix_sums = [], prefix_sums_from = {})
  return [] if x.nil?
  breadcrumbs << x.value
  prefix_sums << x.value + (prefix_sums[-1] or 0)
  paths = []
  case
  when sum == prefix_sums[-1] then paths << breadcrumbs.join(' -> ')
  else (prefix_sums_from[prefix_sums[-1] - sum] or []).each do |from|
         paths << breadcrumbs[from..-1].join(' -> ')
       end
  end
  prefix_sums_from[prefix_sums[-1]] = (prefix_sums_from[prefix_sums[-1]] or []) << breadcrumbs.length
  paths = paths \
    + find_path_of_sum(x.left, sum, breadcrumbs, prefix_sums, prefix_sums_from) \
    + find_path_of_sum(x.right, sum, breadcrumbs, prefix_sums, prefix_sums_from)
  prefix_sums_from[prefix_sums[-1]].pop
  prefix_sums.pop
  breadcrumbs.pop
  paths
end
```

```ruby
def wildcard_match?(pattern, path)
  return true if pattern == '*'
  [pattern.length, path.length].min.times do |i|
    case pattern[i].chr
    when '*' then 
      return wildcard_match?(pattern[i+1..-1], path[i..-1]) ||
        wildcard_match?(pattern[i..-1], path[i+1..-1])
    else
      return false if pattern[i].chr != '?' && pattern[i] != path[i]
    end
  end

  return pattern.length == path.length
end
```

```ruby
def common_ancestors(root, p, q)
  found = 0
  breadcrumbs = [] # contains ancestors.
  enter_v_iff = lambda do |v|
    return false if 2 == found # does not enter if 2 is found.
    breadcrumbs << v if 0 == found
    found += [p, q].select { |w| v == w }.length
    true
  end

  exit_v = lambda do |v|
    breadcrumbs.pop if breadcrumbs[-1] == v && found < 2
  end

  dfs(root, enter_v_iff, exit_v)
  breadcrumbs
end
```

```ruby
def graph_has_cycle?(edges, directed)
  entered = []
  exited = []
  tree_edges = [] # keyed by a child; also called parents map.
  back_edges = [] # keyed by ancestors, or the other endpoint.
  enter_v_iff = lambda do |v|
    return false if entered[v] # does not re-enter this vertex.
    entered[v] = true
  end

  exit_v = lambda do |v|
    exited[v] = true
  end

  cross_e = lambda do |x, e|
    case
    when !entered[e.y]
      tree_edges[e.y] = x
    when entered[e.y] && (directed || !exited[e.y] && e.y != tree_edges[x])
      back_edges[e.y] = (back_edges[e.y] or []) << x
    end
  end

  has_cycle = nil
  edges.length.times do |v|
    break if has_cycle
    next if entered[v]
    entered = []
    exited = []
    tree_edges = []
    back_edges = []
    Graph.dfs(v, edges, enter_v_iff, exit_v, cross_e)
    back_edges = back_edges.flatten.select {|a| a}
    has_cycle = back_edges.length > 0
  end

  has_cycle
end
```

```ruby
def successor_in_binary_search_tree(node)
  case
  when node.nil? then raise ArgumentError, "'node' must be non-null."
  when !node.right.nil? then smallest(node.right)
  else descend_off(node)
  end
end

def descend_off(node) # descend off ancestors until a parent becomes greater than offspring(s).
  (node.parent.nil? || node == node.parent.left) ? node.parent : descend_off(node.parent)
end

def smallest(node)
  node.left.nil? ? node : smallest(node.left)
end
```

```java
public static class TicTacToeEngine {
    public enum TicTacToePiece { None, X, O; }
    public enum TicTacToeState { Uninitialized, Initialized, InProgress, Over; }
    public enum TicTacToeEngineResponse { IllegalPiece, IllegalPosition, GameOver, GameInProgress }

    private TicTacToeState gameState = TicTacToeState.InProgress;
    private TicTacToePiece winningPiece = TicTacToePiece.None;
    private TicTacToePiece currentPiece = TicTacToePiece.None;
    private TicTacToePiece[] boardArray = new TicTacToePiece[9];
    private final static int[][] boardLines = new int[][] {
        {0, 1}, {3, 1}, {6, 1}, // horizontal lines
        {0, 3}, {1, 3}, {2, 3}, // vertical lines
        {0, 4}, {2, 2} }; // diagonal lines

    public TicTacToeEngine(TicTacToePiece firstPiece) { initialize(firstPiece); }
    public TicTacToeEngineResponse reset(TicTacToePiece firstPiece) { initialize(firstPiece); return null; }
    private void initialize(TicTacToePiece firstPiece) {
        this.boardArray = new TicTacToePiece[9];
        this.currentPiece = firstPiece;
        this.gameState = TicTacToeState.Initialized;
        this.winningPiece = TicTacToePiece.None;
    }

    public TicTacToeEngineResponse movePiece(TicTacToePiece piece, int offset) {
        if (gameState == TicTacToeState.Over) {
            return TicTacToeEngineResponse.GameOver;
        }

        if (piece != currentPiece) {
            return TicTacToeEngineResponse.IllegalPiece;
        }

        if (offset < 0 || offset > 9 || boardArray[offset] != TicTacToePiece.None) {
            return TicTacToeEngineResponse.IllegalPosition;
        }

        boardArray[offset] = currentPiece;
        updateGameState();

        if (gameState == TicTacToeState.Over) {
            return TicTacToeEngineResponse.GameOver;
        } else {
            return TicTacToeEngineResponse.GameInProgress;
        }
    }

    public void updateGameState() {
        for (int i = 0; i < boardLines.length; i++) {
            if (3 == countPiecesUsingSteps(boardLines[i][0], boardLines[i][1], this.currentPiece)) {
                winningPiece = currentPiece;
            }
        }

        gameState = TicTacToeState.Over;
        if (winningPiece == TicTacToePiece.None) {
            for (int i = 0; i < 9; i++) {
                if (boardArray[i] == TicTacToePiece.None) {
                    gameState = TicTacToeState.InProgress;
                    break;
                }
            }
        }

        if (gameState == TicTacToeState.InProgress) {
            currentPiece = (currentPiece == TicTacToePiece.X) ? TicTacToePiece.O : TicTacToePiece.X;
        }
    }

    private int countPiecesUsingSteps(int offset, int step, TicTacToePiece current) {
        for (int count = 0; count < 3; count++, offset += step) {
            if (current != boardArray[offset]) {
                return count;
            }
        }

        return 3;
    }
}
```

```ruby
def knapsack01(values, costs, capacity)
  max_sums = []
  costs.length.times do |k|
    max_sums << []
    0.upto(capacity) do |c|
      max_sums[k][c] = case
      when k == 0
        c >= costs[k] ? values[k] : 0
      when c >= costs[k] && max_sums[k - 1][c - costs[k]] + values[k] > max_sums[k - 1][c]
        max_sums[k - 1][c - costs[k]] + values[k]
      else
        max_sums[k - 1][c]
      end
      puts ""
    end
    puts ""
  end
end
```