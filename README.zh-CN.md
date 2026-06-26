# Folder Quick Switcher 中文说明

Folder Quick Switcher 是一个 Obsidian 插件，用来快速搜索并定位仓库里的文件夹。它的体验类似 Obsidian 自带的快速切换笔记，只是搜索对象从笔记变成了文件夹。

English: [README.md](README.md)

## 功能

- 按文件夹名称或完整路径搜索文件夹。
- 使用模糊搜索快速筛选大量文件夹。
- 选中文件夹后，在 Obsidian 左侧文件浏览器中定位该文件夹。
- 如果文件浏览器没有打开，插件会尝试自动打开。
- 可以绑定任意 Obsidian 快捷键，随时呼出文件夹搜索框。

## 运行要求

- Obsidian 1.5.0 或更高版本
- 插件 manifest 标记为支持桌面端和移动端，但主要测试环境是桌面端。

## 安装方式

### 手动安装

1. 下载或克隆这个仓库。
2. 将插件文件复制到你的 Obsidian 仓库插件目录：

```text
<你的仓库>/.obsidian/plugins/folder-quick-switcher/
```

注意：GitHub 仓库名是 `obsidian-folder-quick-switcher`，但 Obsidian 插件目录必须命名为 `folder-quick-switcher`，和 `manifest.json` 里的 `id` 保持一致。

插件目录中应该包含：

```text
main.js
manifest.json
styles.css
```

3. 重启 Obsidian，或重新加载第三方插件。
4. 打开 **设置 -> 第三方插件 -> 已安装插件**。
5. 启用 **Folder Quick Switcher**。

### 使用 BRAT 安装

如果你使用 Obsidian BRAT 插件：

1. 打开 **设置 -> BRAT**。
2. 选择 **Add Beta plugin**。
3. 粘贴这个仓库的 URL。
4. 到第三方插件中启用 **Folder Quick Switcher**。

## 使用方法

1. 打开 **设置 -> 快捷键**。
2. 搜索 **Open folder quick switcher**。
3. 绑定一个你喜欢的快捷键，例如 `⌘ + ⌥ + O`（macOS）或 `Ctrl + Alt + O`（Windows/Linux）。
4. 按下快捷键。
5. 输入文件夹名称或路径。
6. 选中文件夹后，插件会在文件浏览器里定位到该文件夹。

## 命令

| 命令 | 说明 |
| --- | --- |
| Open folder quick switcher | 打开文件夹搜索弹窗。 |

## 隐私

Folder Quick Switcher 只在 Obsidian 本地运行。它不会收集统计数据，不会发送网络请求，也不会存储任何用户数据。

## 兼容性说明

插件会调用 Obsidian 的文件浏览器视图来定位和聚焦文件夹。如果未来 Obsidian 调整了文件浏览器内部行为，插件可能需要对应更新。

## 发布文件

创建 GitHub Release 时，请上传这些文件作为 release assets：

- `main.js`
- `manifest.json`
- `styles.css`

Release tag 应该和 `manifest.json` 里的 `version` 保持一致。

## 开源许可

MIT License。详见 [LICENSE](LICENSE)。
