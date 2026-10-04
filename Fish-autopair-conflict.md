# fish 与 autopair.fish 的冲突

## 现象

同时使用 [autopair.fish](https://github.com/jorgebucaran/autopair.fish) 时，输入
`^^` 再按 Tab 不会打开端砚，Tab 只执行 autopair 自己的绑定。

## 原因

autopair.fish 在两个时机绑定 Tab：

1. 加载时（`conf.d`）绑定一次，但前提是 `fish_key_bindings` 已经有值；
2. 之后 `fish_key_bindings` 每变化一次，就重新绑定 Tab，并擦掉另一个按键模式的
   Tab 绑定。

端砚只能记住加载那一刻 Tab 上的绑定，没有触发字符时转回给它。所以 autopair 必须在
端砚之前绑好 Tab；如果它在端砚加载之后才重新绑定，就会盖掉端砚。

## 解决办法

不论使用哪种按键模式，都在加载端砚**之前**用 `set` 设置 `fish_key_bindings`：

```fish
# ~/.config/fish/config.fish
set -g fish_key_bindings fish_default_key_bindings   # vi 用户写 fish_vi_key_bindings
duanyan init fish | source
```

fish 要到 `config.fish` 执行完才给 `fish_key_bindings` 赋默认值，那时 autopair 会
重新绑定 Tab，盖掉端砚；提前设好，autopair 就会在端砚之前绑好 Tab。

注意：

- 要用 `set` 设置变量，不要直接调用 `fish_vi_key_bindings` 函数。在 fish 4 中，
  直接调用会让 autopair 的 Tab 绑定在端砚加载前丢失。
- 不要把这一行放在端砚之后，否则 autopair 会在端砚加载后重新绑定 Tab。
- 如果已经用 `set -U` 把 `fish_key_bindings` 设成了 universal 变量，则无需再设。

## 在交互中切换按键模式

在交互中切换按键模式（例如运行 `fish_vi_key_bindings`）可能让 autopair 重新绑定
Tab。如果切换之后按 Tab 不再打开端砚，重新加载一次端砚即可：

```fish
duanyan init fish | source
```
