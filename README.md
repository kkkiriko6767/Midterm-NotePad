# 期中实验 NotePad 记事本应用

移动软件开发课程期中实验，作者：王鑫懿（学号 121052024077，软工三班）。

在课程提供的 NotePad 示例基础上扩展功能：列表增加时间戳、支持按标题或正文查询，另外自选了三项扩展功能（分类颜色、置顶、分享导出）。

## 如何运行

1. 用 Android Studio 打开本目录（不要打开上层文件夹）
2. 首次 Sync 需要联网下载 Gradle 8.7 与依赖；国内网络若拉不动 Google Maven，可保留 `settings.gradle` 里的阿里云镜像
3. 选择模拟器或真机，运行 `app`

环境配置：Android Gradle Plugin 8.5.2 / Gradle 8.7 / compileSdk 34 / minSdk 24 / JDK 17 / SQLite（SQLiteOpenHelper）/ Java。

---

## 实验报告

### 一、实验目的

前三个实验都是单个知识点的练习，这次期中实验要把它们串起来：在一个已有的记事本应用上做功能扩展，涉及界面、列表、数据库和交互。具体要求是完成两项基本功能，再自选至少两项扩展功能，做完之后这个应用能真正拿来记东西，而不只是一个演示。

### 二、实验环境

| 项目 | 配置 |
| --- | --- |
| 开发工具 | Android Studio 2026.1.4（Quail 4） |
| 构建工具 | Gradle 8.7，Android Gradle Plugin 8.5.2 |
| 编译 / 目标 SDK | compileSdk 34，targetSdk 34 |
| 最低 SDK | minSdk 24（Android 7.0） |
| 数据存储 | SQLite（SQLiteOpenHelper） |
| 运行设备 | 模拟器 Android 14（API 34） |
| 参考源码 | https://github.com/fjnucse/NotePad |

### 三、实验内容

**基本要求**

1. 在 NoteList 界面的每条笔记上增加时间戳显示，一眼看出这条笔记是什么时候改的；
2. 增加笔记查询功能，可以按标题查询，也可以按正文内容查询。

**自选扩展功能（三项）**

1. **分类颜色**：每条笔记可以标成默认、红、橙、绿、蓝五种颜色，列表左侧用色条显示，方便按类型区分；
2. **置顶**：长按列表项可以把笔记置顶，排序时置顶笔记始终排在最前面；
3. **分享导出**：把一条笔记以纯文本形式分享到其它应用。

对参考源码的处理：示例用 ContentProvider 对外提供数据，还额外维护了一张 titles 表，结构完整但链路较长。这次的功能都只在本应用内部使用，不需要给别的应用读数据，所以把数据层简化成 SQLiteOpenHelper 直接读写 notes 表，去掉了 ContentProvider 和 titles 表，界面结构和交互方式仍然沿用原来的 NoteList + NoteEditor 两部分。

notes 表结构：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| _id | INTEGER | 主键，自增；用 _id 命名是为了适配 Adapter 等组件的约定 |
| title | TEXT | 笔记标题 |
| content | TEXT | 笔记正文 |
| created | INTEGER | 创建时间（毫秒时间戳） |
| modified | INTEGER | 最后修改时间（毫秒时间戳） |
| color | INTEGER | 分类颜色，0 默认、1 红、2 橙、3 绿、4 蓝 |
| pinned | INTEGER | 是否置顶，1 置顶、0 普通 |

### 四、实现说明与关键代码

#### 1. 建库建表

`NoteDbHelper` 继承 SQLiteOpenHelper，数据库名 `notepad.db`，版本 1，在 `onCreate` 中建 notes 表并给出默认值，方便后面新增字段时不用改插入逻辑。

```java
public class NoteDbHelper extends SQLiteOpenHelper {
    private static final String DB_NAME = "notepad.db";
    private static final String TABLE = "notes";

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE " + TABLE + " ("
                + "_id INTEGER PRIMARY KEY AUTOINCREMENT, "
                + "title TEXT, content TEXT, "
                + "created INTEGER, modified INTEGER, "
                + "color INTEGER DEFAULT 0, pinned INTEGER DEFAULT 0)");
    }
}
```

#### 2. 列表时间戳与色条显示

Adapter 的 `getView` 里除了标题和摘要，还给时间控件赋值，格式统一为“修改于 yyyy-MM-dd HH:mm”；色条颜色按 `color` 字段取五档颜色之一，置顶时右侧显示图钉图标。

```java
Note note = notes.get(position);
holder.title.setText(note.displayTitle());
holder.snippet.setText(oneLine(note.content));
holder.time.setText("修改于 " + format.format(new Date(note.modified)));

int color = (note.color >= 0 && note.color < COLORS.length)
        ? COLORS[note.color] : COLORS[0];
holder.colorBar.setBackgroundColor(color);
holder.pin.setVisibility(note.isPinned() ? View.VISIBLE : View.GONE);
```

#### 3. 按标题或正文查询

搜索关键字非空时拼出 LIKE 条件，两个字段共用同一个模糊值；关键字为空时查全部。排序规则写成 `pinned DESC, modified DESC`，保证置顶优先、再按修改时间倒序。

```java
public List<Note> query(String keyword) {
    List<Note> result = new ArrayList<>();
    String selection = null;
    String[] args = null;
    if (keyword != null && !keyword.trim().isEmpty()) {
        selection = "title LIKE ? OR content LIKE ?";
        String like = "%" + keyword.trim() + "%";
        args = new String[]{like, like};
    }
    Cursor cursor = getReadableDatabase().query(TABLE, null, selection, args,
            null, null, "pinned DESC, modified DESC");
    while (cursor.moveToNext()) {
        result.add(readNote(cursor));
    }
    cursor.close();
    return result;
}
```

界面层把 SearchView 的输入直接接到查询上，输入变化就刷新列表；没有匹配结果时用 `setEmptyView` 显示“没有找到包含某关键字的笔记”，不会出现一片空白。

```java
searchView.setOnQueryTextListener(new SearchView.OnQueryTextListener() {
    @Override
    public boolean onQueryTextChange(String newText) {
        keyword = newText == null ? "" : newText;
        loadNotes();                 // 重新查库并刷新列表
        return true;
    }

    @Override
    public boolean onQueryTextSubmit(String query) {
        return true;                 // 输入过程中已实时查询，提交时无需重复
    }
});
```

#### 4. 编辑与自动保存

编辑页有标题和正文两个输入框，进入时按传过来的 `_id` 读取原笔记，没有 id 就是新建。标题或正文发生变化时把 `dirty` 置为 true；`onPause` 里检查 `dirty`，返回键离开或切到后台都会把内容写回数据库，并更新 `modified` 字段。标题和正文都为空时不产生新记录，避免列表里出现一堆空白笔记。

```java
private boolean save(boolean showToast) {
    String title = etTitle.getText().toString().trim();
    String content = etContent.getText().toString();
    if (title.isEmpty() && content.trim().isEmpty()) {
        return false;                       // 空笔记不保存
    }
    note.title = title;
    note.content = content;
    note.modified = System.currentTimeMillis();   // 更新时间戳
    note.color = color;
    if (isNew) {
        dbHelper.insert(note);              // 新笔记插入
        isNew = false;
    } else {
        dbHelper.update(note);              // 旧笔记更新
    }
    dirty = false;
    return true;
}
```

#### 5. 扩展一：分类颜色

编辑页菜单里加了一项“分类颜色”，弹出单选对话框列出五种颜色，选中后立刻改顶部色条的颜色，并把 `color` 写回数据库。列表页读这个字段决定左侧色条的颜色，不用进详情也能看出笔记属于哪一类。

```java
final String[] colors = {"默认", "红色", "橙色", "绿色", "蓝色"};
new AlertDialog.Builder(this)
        .setTitle("选择笔记分类颜色")
        .setSingleChoiceItems(colors, color, new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
                color = which;
                applyColor();               // 立即改变顶部色条
                dirty = true;
                dialog.dismiss();
            }
        })
        .show();
```

#### 6. 扩展二：置顶

列表项长按弹出操作菜单，第一项根据当前状态显示“置顶”或“取消置顶”。修改 `pinned` 后再查一次库，因为排序依赖这个字段，重新查询比手动移动列表项更可靠。置顶的笔记右侧会显示一个图钉图标。

```java
String[] items = {note.isPinned() ? "取消置顶" : "置顶", "删除", "分享"};
// 选择“置顶”时：
note.pinned = note.isPinned() ? 0 : 1;
note.modified = System.currentTimeMillis();
dbHelper.update(note);
loadNotes();                         // 重新查询，置顶项自动排到最前
```

#### 7. 扩展三：分享导出

分享用系统标准的 `ACTION_SEND` 意图，把标题和正文拼成纯文本，交给系统弹出应用选择器。不用自己实现导出文件，也能发到邮件、备忘录、浏览器等任何支持纯文本的应用。

```java
Intent intent = new Intent(Intent.ACTION_SEND);
intent.setType("text/plain");
intent.putExtra(Intent.EXTRA_SUBJECT, note.displayTitle());
intent.putExtra(Intent.EXTRA_TEXT,
        note.displayTitle() + "\n\n" + note.content);
startActivity(Intent.createChooser(intent, "分享笔记"));
```

### 五、运行结果

**图 1　笔记列表：标题、摘要与时间戳**

![笔记列表](docs/images/list.png)

启动后进入笔记列表，每条笔记显示标题、一行内容摘要和“修改于 2026-11-19 16:48”这样的时间，时间精确到分钟，能直接看出最近改过哪几条。没有任何笔记时，中间提示“还没有笔记，点右上角 + 新建一条”。

**图 2　新建 / 编辑笔记界面**

![编辑笔记](docs/images/editor.png)

点右上角的 + 进入编辑页，输入标题“Meeting with team”和一行正文，返回列表后新笔记立即出现；再进入修改一次内容，时间戳随之更新，说明 `modified` 字段确实写进去了。

**图 3　按关键字查询后的列表**

![搜索结果](docs/images/search.png)

在 ActionBar 的搜索框里输入“list”，列表只剩标题或正文里含这几个字母的笔记，其它条目被过滤掉；清空关键字后全部恢复。输入一个不存在的词，列表区显示“没有找到包含某关键字的笔记”。

**图 4　分类颜色选择**

![分类颜色](docs/images/color.png)

编辑页菜单打开“选择笔记分类颜色”，单选列表里有默认、红色、橙色、绿色、蓝色五档，选中后顶部色条立即变化并随笔记保存。

**图 5　置顶与分类颜色的效果**

![置顶与色条](docs/images/pinned.png)

长按某条笔记选择“置顶”，该条移到列表最上方，右侧出现橙色图钉；再长按一次还能取消置顶，取消后它按修改时间回到原来的位置。三条笔记分别设成绿、橙、蓝三种颜色后，列表左侧色条与设置一致。

**图 6　分享笔记时系统弹出的应用选择器**

![分享选择器](docs/images/share.png)

在列表里长按笔记选择“分享”，系统弹出应用选择器，选中后正文以纯文本形式带过去，标题作为主题。删除操作会先弹确认框，确认后该条从列表消失，数据库里也查不到了。

### 六、遇到的问题与解决方法

1. **列表里时间显示成 1970-01-01。** 原因是插入时没有给 `created` 和 `modified` 赋值，字段为 0。在 Note 的构造函数里默认取当前时间，并在保存时刷新 `modified` 后解决。
2. **查询没有结果。** SQL 里写的是 `title LIKE ?`，但传进去的关键字没有加百分号，等于要求完全相等。改成“%关键字%”之后模糊匹配才生效。
3. **每次输入一个字就查一次库，滑动列表时有点卡。** 后来给查询加了空关键字直接返回全部的处理；对这个实验的规模来说，实时查询的体验反而更好。
4. **返回列表后看不到刚改的内容。** 编辑页保存成功了，但列表页没有再查库，用的还是旧数据。把刷新放到 `onResume` 里，每次回到列表都重新查询后正常。
5. **置顶后位置没变。** 只改了 `pinned` 字段但没有重新查询，列表还是原来的顺序。改成修改后调用 `loadNotes()` 重新查库，排序规则自然生效，比在内存里手动挪位置稳妥。
6. **删除后列表残留空白行。** 删除只改了数据源没有通知 Adapter，加上 `notifyDataSetChanged` 之后正常；这个规模的列表用整体刷新比局部刷新更简单。

### 七、小结

这次实验第一次把界面、数据库和交互放在一个应用里，工作量比前三个实验都大，但也最接近一个能用的 App。时间戳看着简单，实际要处理的地方不少；查询功能让我理解了 SearchView 的回调时机，也体会到“输入即查询”和“点按钮查询”在体验上的差别。三个扩展功能是最花时间的部分：颜色分类改动了数据库字段和列表布局，置顶改动了排序规则，分享则用到了 Intent 和系统应用选择器。它们让我意识到，一个功能的入口可能只是一个菜单项，但背后往往要同时改数据库、Adapter 和界面逻辑。

---

## 目录

```
app/src/main/java/        源码（列表、编辑、适配器、数据库）
app/src/main/res/         布局、菜单、字符串、图片等资源
docs/images/              本报告引用的运行截图
docs/                     实验报告（Word 版本）
```

数据存在应用私有目录的 SQLite（`notepad.db`，表 `notes`），卸载重装会清空。
