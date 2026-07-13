# Go競プロチートシート

巨大な共通ライブラリを作らず、必要な標準パッケージと短い処理を問題ごとの `main.go` に書くためのメモ。

## 入出力

```go
in := bufio.NewReader(os.Stdin)
out := bufio.NewWriter(os.Stdout)
defer out.Flush()

var n int
fmt.Fscan(in, &n)
fmt.Fprintln(out, n)
```

## slice

```go
a := make([]int, n)
for i := range a {
	fmt.Fscan(in, &a[i])
}

a = append(a, value)
copy(a[i+1:], a[i:])
a[i] = value
```

## sortと二分探索

```go
sort.Ints(a)

// a[i] >= x となる最小の i
i := sort.Search(len(a), func(i int) bool {
	return a[i] >= x
})
```

## queueとstack

```go
// queue
queue := []int{start}
v := queue[0]
queue = queue[1:]

// stack
stack := []int{start}
v = stack[len(stack)-1]
stack = stack[:len(stack)-1]
```

## よく使う型

- 個数・添字が十分小さい場合は `int`
- 積や総和が32 bitを超え得る場合は `int64`
- `fmt.Fscan` では変数の型に応じて読み込まれるため、演算前に必要な型へそろえる

## 提出前確認

- 制約から最大値とオーバーフローを確認したか
- `O(N^2)` などの計算量が制約内か
- `bufio.Writer` を `Flush` しているか
- debug出力を残していないか
- `acs test go` が通ったか
