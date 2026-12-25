---
title: "博客写作与命名规范"
date: 2026-12-25
categories: blog
tags: 博客框架
---

PS：年底把博客文件夹整理了一遍，顺手把写文章要遵守的命名和格式规则汇总成这一篇，以后照着做就行

## 一、文件夹里只需要管这些

仓库里看着文件很多，其实大部分是主题自带的源码（`_includes`、`_layouts`、`_sass`、`assets/js`），当作黑盒不用动。平时真正需要自己维护的只有下面这些：

| 位置 | 用途 | 什么时候动 |
|------|------|------------|
| `_posts/` | 所有文章 | 写新文章 |
| `assets/images/` | 文章配图、头像、图标 | 插入新图片 |
| `assets/audio/` | 音乐播放器的音频和歌词 | 新增歌曲 |
| `_data/todos.yml` | 待办页面 | 更新待办 |
| `_data/music.yml` | 音乐播放器歌单 | 新增歌曲 |
| `_data/navigation.yml` | 顶部导航栏 | 改导航 |
| `_pages/about.md` | 关于我页面 | 改个人介绍 |
| `index.md` | 个人首页 | 改首页内容 |
| `_config.yml` | 站点和作者信息 | 改站点配置 |

## 二、文章文件命名

在 `_posts/` 下新建 `.md` 文件，文件名格式：

```
YYYY-MM-DD-english-slug.md
```

**命名规则**：
- 日期部分 `YYYY-MM-DD` 必须和 front matter 里的 `date` 一致
- slug 用**英文小写 + 连字符**，不要用中文和空格，否则 URL 会被百分号编码
- 文章地址是 `/分类英文/slug/`，slug 取自**文件名**而不是标题，发布后不要随便改文件名
- 示例：`2026-12-25-blog-writing-guide.md` 的地址是 `/blog/blog-writing-guide/`

## 三、Front Matter 模板

每篇文章顶部用 `---` 包住元数据，直接复制下面这段改：

```yaml
---
title: "文章标题"
date: 2026-12-25
categories: blog
tags: 博客框架
---
```

- `title`：中文标题，建议用双引号包起来（标题里有冒号时必须加引号）
- `date`：和文件名日期一致，格式 `YYYY-MM-DD`
- `categories`：只能填下面四个之一
- `tags`：一个标签直接写，多个标签写成 `[标签1, 标签2]`
- `mathjax: true`：可选，文章里有数学公式时加上
- `description`：可选，搜索结果里的摘要，不写就取正文第一段

**分类对照表**（URL 用英文，页面自动显示中文）：

| 填写值 | 显示 | 用途 |
|--------|------|------|
| `tech` | 技术 | 算法题解、技术学习笔记 |
| `blog` | 博客 | 博客搭建、写作相关 |
| `life` | 生活 | 日常随笔 |
| `school` | 学校琐事 | 课程实验、校园记录 |

注意：分类的中文显示名写在 `_includes/category-list.html` 和 `_includes/posts-taxonomy.html` 两个文件里，要新增分类必须两处一起改。

## 四、正文格式

### 1. 第一段就是摘要

站点配置了 `excerpt_separator: "\n\n"`，第一段会被当作摘要显示在文章列表和搜索结果里，开头要认真写，或者像这篇一样用 `PS：` 一句话概括。

### 2. 标题和分割线

- 大标题用 `## 一、xxx`，小节用 `### xxx`，`#` 后面要空一格
- 分割线 `---` 前后都要留空行，否则上面一行文字会被当成标题

### 3. 插入图片

图片统一放到 `assets/images/` 下，按主题可以建子文件夹（如 `CF/`、`School/`）：

```markdown
![图片描述](/assets/images/xxx.png){: loading="lazy"}
```

- 以 `/assets/images/` 开头即可，也可以写成 `{% raw %}{{ site.baseurl }}/assets/images/xxx.png{% endraw %}`
- 图片文件名只用英文、数字和连字符，**不要有中文、空格和零宽字符**，否则线上容易 404
- 照片存 JPG（宽度不超过 1080、质量 85），截图存 PNG
- 两张图并排用 `<figure class="half">`，三张用 `<figure class="third">`，里面只写 HTML，不要写 markdown 语法

### 4. 数学公式

有公式的文章在 front matter 里加 `mathjax: true`，然后：

- 行内公式写 `$$...$$`
- 单独成行的块级公式也写 `$$...$$`
- 正文里不要直接写竖线 `|`，会被当成表格语法，公式里的竖线用 `\mid`
- 单 `$...$` 虽然也能显示，但站内统一用 `$$` 更保险

### 5. 代码块

用带语言名的围栏代码块，页面会自动出现复制按钮：

````markdown
```cpp
cout << "hello" << endl;
```
````

`{% raw %}{% highlight %}{% endraw %}` 这种写法没有复制按钮，不推荐。

### 6. 待办、时间轴和音乐

- 待办：编辑 `_data/todos.yml`，每条写 `name`、`date`、`icon`，过期的会自动划掉
- 时间轴：自动读取文章，只要有 `date` 就会出现在 `/timeline/`，不用手动维护
- 音乐：mp3 放进 `assets/audio/`，再在 `_data/music.yml` 加一条 `name`、`artist`、`url`；歌词文件每行必须带 `[mm:ss.xx]` 时间戳，否则会被播放器丢掉

## 五、发布流程

1. 在 `_posts/` 新建文件，填好 front matter
2. 写完对照下面的清单检查一遍
3. `git add`、`git commit`、`git push`
4. 等 GitHub Pages 自动构建，打开线上页面确认

## 六、发布前检查清单

- [ ] 文件名是 `YYYY-MM-DD-英文slug.md`，日期和 front matter 一致
- [ ] `categories` 是 `tech` / `blog` / `life` / `school` 之一
- [ ] 第一段写了摘要
- [ ] 图片路径以 `/assets/images/` 开头，文件名没有中文、空格和零宽字符
- [ ] 有公式时加了 `mathjax: true`，正文没有裸的 `|`
- [ ] 代码块都带了语言名

---

这篇算是 2026-05-05《上传博客文章指北》的更新版，规则没变，补充了命名细节和这次整理的文件夹地图。这次还顺手清理了根目录误留的临时文件、会被发布到线上的 `_pages/README.md`，以及 `assets/images/` 里没用到的旧图（已挪到仓库外备份）。
