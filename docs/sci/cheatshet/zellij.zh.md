# zellij 常用命令与快捷键速查表

> 基于 zellij 0.46.1 默认快捷键（`zellij setup --dump-keybinds default` 导出）  
> 主修饰键 primary = Ctrl，次修饰键 secondary = Alt  
> 与 tmux 不同：zellij 没有单一前缀键，而是 **Ctrl + 字母 进入某个模式**，再按单键操作；Enter / Esc 回到 Normal 模式

底部状态栏会实时显示当前模式可用的按键，忘了就看底栏。

```
session（会话）
  └── tab（标签页，相当于 tmux 的 window）
        └── pane（面板，可平铺 tiled / 浮动 floating / 堆叠 stacked）
```

---

## 安装

```bash
# GitHub release 静态版（musl），解压即用
curl -LO https://github.com/zellij-org/zellij/releases/latest/download/zellij-x86_64-unknown-linux-musl.tar.gz
tar xzf zellij-x86_64-unknown-linux-musl.tar.gz
install -m755 zellij ~/.local/bin/zellij
zellij --version
```

---

## 会话（session）管理

### 会话：命令行

```bash
zellij                          # 新建会话（随机名）
zellij -s name                  # 新建指定名字的会话
zellij attach name              # 连接会话（别名 zellij a name）
zellij attach -c name           # 存在就连接，不存在就创建（常用）
zellij attach -b name           # 在后台创建会话，不进入
zellij ls                       # 列出会话（list-sessions）
zellij kill-session name        # 结束会话（别名 k）
zellij delete-session name      # 删除已退出的会话记录（别名 d）
zellij kill-all-sessions        # 结束全部（别名 ka）
zellij delete-all-sessions      # 删除全部退出的会话（别名 da）
```

### 会话：快捷键（Ctrl o 进入 Session 模式）

```
Ctrl o d        # detach 当前会话
Ctrl o w        # 会话管理器（浮窗，可切换 / 新建 / 恢复会话）
Ctrl o r        # 重命名会话
Ctrl o Tab      # 切回上一个会话
Ctrl o ← / →    # 上一个 / 下一个会话
Ctrl o c        # 配置界面（可视化改设置）
Ctrl o p        # 插件管理器
Ctrl o l        # 布局管理器
Ctrl q          # 退出 zellij（默认会询问）
```

---

## 模式一览

| 按键 | 模式 | 用途 |
|------|------|------|
| `Ctrl p` | Pane | 面板：新建、关闭、切换、浮动、全屏 |
| `Ctrl t` | Tab | 标签页：新建、切换、重命名 |
| `Ctrl n` | Resize | 调整面板大小 |
| `Ctrl h` | Move | 移动面板位置 |
| `Ctrl s` | Scroll | 滚动 / 搜索 / 编辑回滚内容 |
| `Ctrl o` | Session | 会话：detach、切换、配置 |
| `Ctrl b` | Tmux | tmux 兼容键位 |
| `Ctrl g` | Locked | 锁定：除 `Ctrl g` 外所有按键都直接发给程序 |
| `Enter` / `Esc` | → Normal | 从任意模式回到 Normal |

> **按键冲突**：`Ctrl p/n/s/o/h/t/b/g` 会和 vim、shell、emacs 等冲突。  
> 在 vim 等程序里先按 `Ctrl g` 进入 Locked 模式，用完再按 `Ctrl g` 解锁。  
> 或者换成 “unlock-first” 预设：`zellij options --keybinds-preset unlock-first`（单次会话生效），或在配置里写 `keybinds preset="unlock-first"`。

---

## 免模式快捷键（Normal 模式下直接用，最常用）

```
Alt n               # 新建 pane（自动找位置）
Alt f               # 显示 / 隐藏浮动 pane
Alt h / Alt ←       # 焦点向左（到边缘时切到左边的 tab）
Alt l / Alt →       # 焦点向右（到边缘时切到右边的 tab）
Alt j / Alt ↓       # 焦点向下
Alt k / Alt ↑       # 焦点向上
Alt = / Alt +       # 放大当前 pane
Alt -               # 缩小当前 pane
Alt [ / Alt ]       # 上一个 / 下一个 swap layout（自动重排布局）
Alt i / Alt o       # 把当前 tab 左移 / 右移
Alt p               # 把 pane 加入 / 移出多选组
```

---

## 面板（pane）管理：Ctrl p

### 新建 / 关闭

```
Ctrl p n        # 新建 pane（自动方向）
Ctrl p r        # 向右分割
Ctrl p d        # 向下分割
Ctrl p s        # 新建堆叠（stacked）pane
Ctrl p a        # 新建浮动 pane
Ctrl p x        # 关闭当前 pane
```

### 切换焦点

```
Ctrl p h/j/k/l  # 左 / 下 / 上 / 右（方向键也行）
Ctrl p p        # 切到下一个 pane
Ctrl p ;        # 切回上一个 pane
```

### 显示

```
Ctrl p f        # 全屏 / 恢复当前 pane（类似 tmux 的 z）
Ctrl p F        # 全屏且隐藏所有 UI
Ctrl p z        # 显示 / 隐藏 pane 边框
Ctrl p Z        # 显示 / 隐藏顶栏与底栏
Ctrl p c        # 重命名 pane
```

### 浮动 pane

```
Ctrl p w        # 显示 / 隐藏所有浮动 pane（同 Alt f）
Ctrl p e        # 当前 pane 在 平铺 ⇄ 浮动 之间切换
Ctrl p i        # 钉住浮动 pane（始终置顶）
```

---

## 标签页（tab）管理：Ctrl t

```
Ctrl t n        # 新建 tab
Ctrl t x        # 关闭 tab
Ctrl t r        # 重命名 tab
Ctrl t h / l    # 上一个 / 下一个 tab（方向键也行）
Ctrl t 1-9      # 跳到第 N 个 tab
Ctrl t Tab      # 切回上一个 tab
Ctrl t s        # 同步输入：当前 tab 所有 pane 同时输入（类似 synchronize-panes）
Ctrl t b        # 把当前 pane 拆成新 tab
Ctrl t ] / [    # 把当前 pane 移到右边 / 左边的 tab
Ctrl t Space    # 下一个 swap layout
```

---

## 调整大小 / 移动：Ctrl n / Ctrl h

```
Ctrl n h/j/k/l  # 向左 / 下 / 上 / 右 扩大
Ctrl n H/J/K/L  # 向左 / 下 / 上 / 右 缩小
Ctrl n + / -    # 整体放大 / 缩小

Ctrl h h/j/k/l  # 把 pane 向左 / 下 / 上 / 右 移动
Ctrl h n / Tab  # 与下一个 pane 交换位置
Ctrl h p        # 与上一个 pane 交换位置
```

---

## 滚动 / 搜索 / 复制：Ctrl s

```
Ctrl s          # 进入 Scroll 模式
j / k           # 下 / 上滚一行
d / u           # 下 / 上滚半页
Ctrl f / Ctrl b # 下 / 上翻一页（PageDown / PageUp 也行）
[ / ]           # 跳到上一个 / 下一个 shell 提示符
c               # 复制上一条命令的输出
e               # 用 $EDITOR 打开整个回滚内容（查找、复制最方便）
Ctrl c          # 滚回底部并退出
s               # 进入搜索，输入关键字后按 Enter
```

搜索模式内：

```
n / p           # 下一个 / 上一个匹配
c               # 切换大小写敏感
w               # 切换回绕搜索
o               # 切换整词匹配
```

复制：默认 **鼠标选中即复制**（copy_on_select），不需要进复制模式。  
鼠标滚轮直接滚动回滚内容；`Alt + 滚轮` 在 shell 提示符之间跳。

---

## tmux 兼容模式：Ctrl b

习惯 tmux 的话，`Ctrl b` 后大部分键位一致：

```
Ctrl b "        # 向下分割
Ctrl b %        # 向右分割
Ctrl b z        # 全屏 pane
Ctrl b c        # 新建 tab
Ctrl b ,        # 重命名 tab
Ctrl b n / p    # 下一个 / 上一个 tab
Ctrl b 方向键   # 切换 pane（hjkl 也行）
Ctrl b o        # 下一个 pane
Ctrl b x        # 关闭 pane
Ctrl b d        # detach
Ctrl b [        # 进入滚动模式
Ctrl b Space    # 下一个 swap layout
Ctrl b Ctrl b   # 发送一个真正的 Ctrl b 给程序
```

---

## 鼠标

```
左键单击          # 聚焦 pane / 切 tab
双击边框          # 全屏 / 恢复该 pane
Ctrl + 拖动边框   # 调整 pane 大小
Ctrl + 拖动内容   # 画一个新的浮动 pane
右键              # 上下文菜单（新建、浮动、重命名、关闭等）
Ctrl + 滚轮       # 调整 pane 大小
```

---

## 命令行控制（zellij action / run）

在会话内部直接用；在会话外加 `-s name`（或设置 `ZELLIJ_SESSION_NAME`）指定会话。

### 运行命令

```bash
zellij run -- htop                     # 在新 pane 运行命令
zellij run -f -- htop                  # 在浮动 pane 运行
zellij run -d down -- make test        # 向下分割后运行
zellij run -c -- ls -la                # 命令结束后自动关闭 pane
zellij run -n build -- cargo build     # 给 pane 命名
zellij edit file.txt                   # 新 pane 中用 $EDITOR 打开文件
```

### action

```bash
zellij action new-pane -d right        # 新建 pane
zellij action new-pane -f              # 新建浮动 pane
zellij action close-pane               # 关闭当前 pane
zellij action new-tab                  # 新建 tab
zellij action go-to-tab 2              # 跳到 tab 2
zellij action go-to-tab-name dev       # 按名字跳 tab
zellij action rename-tab dev           # 重命名 tab
zellij action toggle-floating-panes    # 显示 / 隐藏浮动 pane
zellij action write-chars 'ls -la'     # 往当前 pane 输入字符
zellij action send-keys "Enter"        # 发送按键
zellij action dump-screen              # 当前 pane 可见内容输出到 stdout
zellij action dump-screen -f --path out.log   # 连同完整回滚写入文件
zellij action dump-layout              # 导出当前布局（KDL）
```

---

## 布局（layout）

布局文件用 KDL 写，启动时加载：

```bash
zellij -l compact                      # 内置紧凑布局（只有一行顶栏）
zellij -l ./dev.kdl                    # 指定布局文件启动新会话
zellij -s dev -l ./dev.kdl             # 指定会话名 + 布局
zellij setup --dump-layout default     # 查看内置 default 布局
```

示例 `dev.kdl`：左边编辑器，右边上下两个 shell，带顶栏和底栏：

```kdl
layout {
    pane size=1 borderless=true { plugin location="tab-bar"; }
    pane split_direction="vertical" {
        pane command="nvim"
        pane split_direction="horizontal" size="35%" {
            pane
            pane command="htop"
        }
    }
    pane size=2 borderless=true { plugin location="status-bar"; }
}
```

---

## 配置

```bash
~/.config/zellij/config.kdl            # 配置文件位置
zellij setup --dump-config > ~/.config/zellij/config.kdl   # 生成带注释的默认配置
zellij setup --check                   # 检查配置与环境
zellij setup --dump-keybinds default   # 查看默认快捷键预设
```

常见设置：

```kdl
default_layout "compact"     // 默认用紧凑布局
pane_frames false            // 不显示 pane 边框
copy_on_select true          // 选中即复制（默认 true）
scroll_buffer_size 50000     // 回滚行数
on_force_close "detach"      // 关闭终端窗口时 detach 而非退出（默认 detach）
keybinds preset="unlock-first" {   // 改用"先解锁"预设，避免 Ctrl 键冲突
}
```

shell 启动时自动进入 zellij（写进 `~/.zshrc`）：

```bash
eval "$(zellij setup --generate-auto-start zsh)"
```

---

## 终端图像（kitty 图形协议 / sixel）

zellij 0.31 起支持 sixel，0.45 起支持 kitty 图形协议，由 zellij 自己解析和管理图像，
所以图像会正确裁剪到 pane 内、被浮动窗口遮挡、切 tab 不留残影。
tmux 不认识 kitty 图像序列，只能靠 `allow-passthrough` 透传，pane 内显示容易错乱。

宿主终端本身也要支持对应协议（kitty 支持 kitty 协议，不支持 sixel）。不想要可关掉：

```kdl
support_kitty_graphics_protocol false
```

---

## 与 tmux 对照

| 操作 | tmux | zellij |
|------|------|--------|
| 新建 / 连接会话 | `tmux new -A -s x` | `zellij attach -c x` |
| detach | `Ctrl b d` | `Ctrl o d` |
| 新窗口 / 新 tab | `Ctrl b c` | `Ctrl t n` |
| 向右分割 | `Ctrl b %` | `Ctrl p r` |
| 向下分割 | `Ctrl b "` | `Ctrl p d` |
| 切换 pane | `Ctrl b 方向键` | `Alt 方向键` |
| 全屏 pane | `Ctrl b z` | `Ctrl p f` |
| 滚动 / 复制 | `Ctrl b [` | `Ctrl s` / 鼠标选中 |
| 同步输入 | `setw synchronize-panes on` | `Ctrl t s` |
| 命令行输入到 pane | `tmux send-keys` | `zellij action write-chars` |
| 抓取 pane 内容 | `tmux capture-pane -p` | `zellij action dump-screen` |
| 浮动窗口 | `display-popup` | `Alt f` / `Ctrl p w` |

---

## 个人高频使用 TOP

```
zellij attach -c main   # 进入 / 创建主会话
Alt n                   # 新 pane
Alt 方向键              # 切 pane / 切 tab
Alt f                   # 浮动 pane 开关
Ctrl p f                # 全屏 pane
Ctrl t n                # 新 tab
Ctrl s e                # 用编辑器看回滚
Ctrl g                  # 锁定（在 vim 里用）
Ctrl o d                # detach
Ctrl o w                # 会话管理器
```
