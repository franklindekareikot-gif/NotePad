# NotePad 记事本

移动软件开发课程期中实验。项目以 Android 官方 NotePad 示例为基础，沿用 ContentProvider + SQLite 的数据结构，完成了列表时间戳、搜索两个基本功能，另外扩展了待办状态、笔记排序、UI 美化和长按分享。

## 功能一览

| 功能 | 说明 | 类型 |
| --- | --- | --- |
| 列表时间戳 | 每条笔记显示最后修改时间，格式 `yyyy-MM-dd HH:mm` | 基本功能 |
| 笔记搜索 | 输入即查，按标题或正文匹配 | 基本功能 |
| 待办状态 | 每条笔记可勾选完成，支持只看未完成 / 已完成 | 扩展功能 |
| 笔记排序 | 按修改时间、创建时间、标题排序 | 扩展功能 |
| UI 美化 | 卡片式列表、统一配色、空状态提示、纸张样式编辑页 | 扩展功能 |
| 长按分享 | 把笔记标题和正文发送到系统分享面板 | 扩展功能 |

## 运行方式

构建环境：

- Android Gradle Plugin 8.12.2，Gradle 8.13
- compileSdk 37，buildTools 36.0.0，minSdk 11（沿用示例配置），targetSdk 33
- JDK 17 及以上（我用的是 JDK 21）
- 没有引入 AndroidX 和第三方依赖，全部使用 framework API

命令行构建和安装：

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

也可以直接用 Android Studio 打开项目根目录，等 Gradle 同步完成后点 Run。

## 界面

以下截图来自 Android 17 模拟器（API 37）。

### 笔记列表

![笔记列表](docs/images/notes-list.jpg)

每一行从左到右是完成勾选框、标题和最后修改时间。已完成的笔记标题会加删除线并变灰，一眼能区分。

### 编辑页

![笔记编辑页](docs/images/editor.jpg)

正文编辑区做成了横线纸的样式，保存时会更新这条笔记的修改时间。

## 基本功能实现

### 1. 列表显示笔记时间戳

- 布局：`noteslist_item.xml` 在标题下面加了一个 `timestamp` TextView。
- 查询：`NotesList` 的 `PROJECTION` 多查一列 `modified`，然后用 `SimpleCursorAdapter.ViewBinder` 把毫秒值格式化成 `yyyy-MM-dd HH:mm` 再显示。
- 刷新：`NoteEditor.updateNote()` 保存笔记时把 `modified` 写成 `System.currentTimeMillis()`，Provider 通知 Cursor 刷新，回到列表就能看到新时间。
- 涉及文件：`NoteEditor.java`、`NotesList.java`、`noteslist_item.xml`。

### 2. 按标题或内容搜索

- `notes_list.xml` 顶部放了搜索框，`TextWatcher.afterTextChanged()` 里调用 `requery()`，输入变化就重新查询，不需要再点按钮。
- 查询条件写成 `(title LIKE ? OR note LIKE ?)`，参数是 `%关键字%`。如果同时选了完成状态过滤，再接 `AND done = ?`；外面那层括号是必须的，否则 OR 的优先级会让完成过滤失效。
- 没有匹配结果时列表区域显示 "No notes" 空状态。
- 涉及文件：`NotesList.java`、`notes_list.xml`、`strings.xml`。

![搜索 list](docs/images/search.jpg)

## 扩展功能实现

### 1. 待办状态

- 数据库 `notes` 表新增 `done` 列（`INTEGER NOT NULL DEFAULT 0`），版本号从 2 升到 3。
- `onUpgrade()` 里用 `ALTER TABLE notes ADD COLUMN done ...` 只加一列，已有笔记会保留。原示例是升级时直接删表重建，那样用户数据会丢，所以改成了迁移。
- 列表每行加了 CheckBox。勾选时只更新 `done`，不改 `modified`，避免条目因为修改时间变化突然跳到列表顶部。
- 选项菜单的 Show 子菜单提供 All / Incomplete / Completed 三种过滤，和搜索、排序可以叠加使用。
- 涉及文件：`NotePad.java`、`NotePadProvider.java`、`NotesList.java`、`noteslist_item.xml`、`list_options_menu.xml`。

Show 菜单：

![Show 菜单](docs/images/show-menu.jpg)

只看未完成：

![只看未完成](docs/images/filter-incomplete.jpg)

### 2. 笔记排序

- 选项菜单的 Sort 子菜单有三种排序：最后修改时间（默认）、创建时间、标题。
- 对应 SQL 排序分别是 `modified DESC`、`created DESC`、`title COLLATE NOCASE ASC`，标题排序忽略大小写。
- 当前排序项会打勾。切换排序时保留搜索关键字和完成状态过滤，三个条件是同时生效的。

![Sort 菜单](docs/images/sort-menu.jpg)

### 3. UI 美化

- 列表改成卡片样式：浅灰背景 + 白色圆角卡片（`item_background.xml`），卡片之间留间距。
- 颜色统一放在 `colors.xml`：蓝色主题色、灰色背景、主次文字色。
- 列表为空、搜索无结果时显示 "No notes" 提示，不会只剩一片空白。
- 编辑页用 `LinedEditText` 画横线，配合 18sp 正文和加大行距，接近纸质笔记本的效果。
- 涉及文件：`colors.xml`、`styles.xml`、`item_background.xml`、`noteslist_item.xml`、`notes_list.xml`、`note_editor.xml`。

### 4. 长按分享

- 长按列表项弹出上下文菜单，原来的 Open / Copy / Delete 之外加了 Share。
- 点 Share 后查询这条笔记的标题和正文，用 `ACTION_SEND` + `text/plain` 拉起系统分享面板，可以发给其他应用。整个过程不需要存储权限。
- 涉及文件：`NotesList.java`、`list_context_menu.xml`、`strings.xml`。

![长按菜单](docs/images/context-menu.jpg)

## 技术实现

### 数据流

```
NotesList / NoteEditor
        │  query / insert / update / delete（content:// 开头的 URI）
        ▼
  ContentResolver
        ▼
  NotePadProvider  ——  UriMatcher 区分「整张表」和「单条笔记」
        ▼
 SQLiteOpenHelper
        ▼
   notes.db（notes 表）
```

### 数据库

| 列名 | 类型 | 说明 |
| --- | --- | --- |
| `_id` | INTEGER PRIMARY KEY | 笔记 ID |
| `title` | TEXT | 标题 |
| `note` | TEXT | 正文 |
| `created` | INTEGER | 创建时间（毫秒） |
| `modified` | INTEGER | 最后修改时间（毫秒） |
| `done` | INTEGER NOT NULL DEFAULT 0 | 0 未完成，1 已完成 |

数据库当前版本是 3。升级逻辑只处理结构变化，不清空数据：

```java
if (oldVersion < 3) {
    db.execSQL("ALTER TABLE notes ADD COLUMN done INTEGER NOT NULL DEFAULT 0");
}
```

### 列表查询

列表页用三个变量记住当前状态：`mKeyword`（搜索词）、`mShowDone`（完成过滤）、`mSortOrder`（排序方式）。任何一项变化都会走 `requery()`，把三者拼成一次查询：

- `selection`：搜索条件 `(title LIKE ? OR note LIKE ?)`，有完成过滤时用 `AND done = ?` 追加；
- `selectionArgs`：`%关键字%` 和 `"0"` / `"1"`；
- `sortOrder`：当前排序对应的 SQL。

查询结果通过 `changeCursor()` 交给适配器，旧 Cursor 先 `stopManagingCursor()` 再由 `changeCursor()` 关闭，不会泄漏。

### 列表渲染

`SimpleCursorAdapter` 负责把 Cursor 的行映射到列表项，`ViewBinder` 处理三个特殊列：

- `modified`：格式化成 `yyyy-MM-dd HH:mm`；
- `done`：设置 CheckBox 选中状态，并把行 ID 存到 `tag` 上，点击时只更新这一行的 `done`；
- `title`：已完成时加 `STRIKE_THRU_TEXT_FLAG` 删除线，并换成次要文字色。

## 目录结构

```
notepad/
├─ app/src/main/java/com/example/android/notepad/
│  ├─ NotesList.java          列表页：时间戳、搜索、排序、过滤、长按菜单
│  ├─ NoteEditor.java         编辑页：正文编辑、保存、删除
│  ├─ TitleEditor.java        标题编辑对话框
│  ├─ NotePadProvider.java    ContentProvider 与 SQLite 实现
│  ├─ NotePad.java            数据库契约（表名、列名、URI）
│  └─ NotesLiveFolder.java    示例自带的 Live Folder
├─ app/src/main/res/
│  ├─ layout/                 列表页、编辑页布局
│  ├─ menu/                   选项菜单、上下文菜单
│  ├─ drawable/               图标与卡片背景
│  └─ values/                 颜色、字符串、主题
├─ docs/
│  ├─ 实现方案.md             开发过程记录
│  └─ images/                 README 截图
└─ README.md
```

## 说明

- 搜索是简单的 `LIKE` 子串匹配，不支持分词和拼写纠错。
- 排序和完成过滤只在当前列表页有效，退出重进会恢复默认的「修改时间 + 全部」。
- 待办只有完成 / 未完成两种状态，没有截止时间和提醒。
- Live Folder 是原示例自带的功能，本次没有改动。

## 参考

- Android 官方 NotePad 示例
- [Android Sample--NotePad 解析](https://blog.csdn.net/llfjfz/article/details/67638499)