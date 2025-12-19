# Sublime Text

一个称手的纯文本编辑器，是必需的。Sublime Text 看起来挺贵的，$99 —— 但用得多了就值了。不缴费也能继续使用，只不过会被经常提醒缴费而已。还有就是，未来你可能会觉得用免费的 Visual Studio Code 可能更舒适 —— 虽然后者启动时间略微长了那么一点点……

```
brew install sublime-text
```

用 Homebrew 安装 Sublime Text 之后，命令行里会多一个命令，`subl`。

任何人（哪怕不是程序员）都一样，经常需要

> * 搜索与替换，或者批量替换
> * 调整段落或者行的顺序，或者排序
> * —— **还有无数因为你不知道所以才不需要的细节……**

## 常用快捷键

### 搜索与替换

* **查找**：`⌘ Command + F`
* **查找下一个**：`⌘ Command + G`
* **查找上一个**：`⌘ Command + Shift + G`
* **查找并替换**：`⌘ Command + Option + F`（或 `⌘ Command + H`）
* **在多个文件中查找**：`⌘ Command + Shift + F`
* **快速查找**（选中文字后查找相同内容）：`⌘ Command + E`
* **增量查找**：`⌘ Command + I`

### 批量替换技巧

1. **替换单个**：在查找/替换对话框中，使用 `⌘ Command + Option + E` 替换当前匹配项
2. **替换全部**：在查找/替换对话框中，使用 `⌘ Command + Option + Enter` 或点击 "Replace All" 按钮
3. **多光标编辑**：`⌘ Command + D` 选择下一个相同的词，配合多光标同时编辑
4. **列选择**：按住 `Option` 键拖动鼠标，或使用 `⌘ Command + Shift + L` 将多行选择转换为多光标

以下是一个用 Sublime Text 多行同时操作的演示：

![](images/sublimetext-multiselection.gif)

更多的功能，不妨去查看以下别人的教程：

> * [GETTING STARTED WITH SUBLIME TEXT: 25 TIPS, TRICKS, AND SHORTCUTS - Sublime Text 3 Tips and Tricks | General Assembly](https://generalassemb.ly/blog/sublime-text-3-tips-tricks-shortcuts/))
> * [Sublime Text GIFS Cheat Sheet](https://www.shortcutfoo.com/blog/sublime-text-3-gifs-cheat-sheet/)

当然，任何人最终为了（极大）提高效率，都会（也都有可能）学一点编程的 —— 明明花同样的钱买了一个自动化工具（就是电脑），会不会写程序所带来的效率差异，而不是一倍两倍，有可能万倍千万倍都不止呢。

