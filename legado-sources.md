# 阅读（Legado）书源配置记录

> 设备：Onyx Boox Nova Pro（Android 6.0.1，固件 3.3.2）
> App：阅读 / Legado `3.22.012019`（包名 `io.legado.app.release`）
> 时间：2026-11-27
> 结论：**362 个书源已导入并可用**，全程通过 adb 自动化完成，无需在设备上手动点选文件。

---

## 1. 背景

「阅读」本身是个空壳，必须导入书源才能搜索、阅读。设备上装的是 3.22 版本，书源为空。

书源本质是一组解析规则（搜索页、详情页、目录页、正文页的 CSS/正则/JS），由社区维护，**可用性会随时间衰减**，所以选源要看维护频率，不能只看数量。

---

## 2. 书源调研

| 来源 | 规模 | 维护情况 | 是否采用 |
|---|---|---|---|
| [tickmao/Novel](https://github.com/tickmao/Novel) | 363（校验版）/ 1023（扩展版） | 每日维护脚本、评分与校验报告，README 明确「定期维护，失效的源会换掉」 | ✅ 主库 |
| [XIU2/Yuedu](https://github.com/XIU2/Yuedu) | 22 | 12.7k star，但作者自述「书源较少、维护不积极」 | ✅ 合并（含起点等正版站） |
| [yckceo 源仓库](https://www.yckceo.com/yuedu/shuyuan) | 数量大 | 网页是 SPA，无公开 JSON 接口，抓取成本高 | ❌ |
| [Yiove 书源库](https://shuyuan.yiove.com/complex) | 数量大 | 同样是 SPA | ❌ |
| [aoaostar/legado](https://github.com/aoaostar/legado) | 单文件 20MB 级 | 聚合站，条目多但未区分校验状态 | ❌ 备选 |

选择逻辑：**优先「经过实际校验、有维护记录」的源，而不是堆量**。363 条校验版比 1023 条扩展版更适合日常使用，后者留作补缺。

---

## 3. 合并与去重

- tickmao 校验版 363 条 + XIU2 22 条 = 385 条
- 按 `bookSourceUrl` 归一化（小写、去尾部斜杠）去重，**丢弃 34 条重复**
- 合并结果 **351 条**，全部 `enabled=true`，每条都带 `searchUrl` 或 `ruleSearch`
- 输出 1,940,693 字节的 JSON（UTF-8 无 BOM，紧凑格式）

主站覆盖情况（合并后）：起点 1、番茄 1，**七猫/晋江/纵横/QQ阅读 缺失**，所以又从扩展版里按名称关键词挑出 10 条补上：

```
七猫小说（优++）、番茄正版·男生、番茄正版·女生、番茄ai-deepseek、番茄小说、
晋江详榜（发现）、晋江🔸阅读、ʚɞ 晋江文学 ʚɞ、🏷晋江文学[自定义发现]、得间小说
```

---

## 4. 导入方式（踩坑最多的一段）

### 4.1 `file://` 不被接受

Legado 注册了 `legado:` scheme，指向 `OnLineImportActivity`，理论上可以直接传 URL：

```bash
adb shell am start -a android.intent.action.VIEW \
  -d 'legado://import/bookSource?src=file:///sdcard/Download/legado-booksource.json'
```

结果弹窗显示 **「格式不对」**——这个入口只处理 http(s)，不认本地文件路径。

### 4.2 用 adb reverse + 本地 HTTP 绕过去

设备上不方便手动找文件，于是在电脑上起临时服务，再用 adb 把设备的 localhost 映射到电脑：

```bash
# 电脑端
python -m http.server 8899 --bind 127.0.0.1 --directory <书源目录>
# 设备端：设备的 127.0.0.1:8899 转发到电脑
adb reverse tcp:8899 tcp:8899
# 触发导入
adb shell am start -a android.intent.action.VIEW \
  -d 'legado://import/bookSource?src=http://127.0.0.1:8899/legado-booksource.json'
```

这样设备不需要联网到 GitHub，也不用手动选文件，导入对话框会直接列出所有条目。

### 4.3 关键坑：对话框高度随条目数变化

导入对话框底部有两个按钮（取消 / 确认），但**按钮的纵坐标不是固定的**：

| 导入条目数 | 「确认」按钮实际位置 |
|---|---|
| 1 条 | y ≈ 1069 |
| 10 条 | y ≈ 1636 |
| 351 条 | y ≈ 1733 |

我一开始按「351 条时的坐标」去点 10 条和 1 条的导入，全部点在对话框下方的空白处——**对话框关闭、导入未发生、没有任何报错**，表现为「点了确认但数量不变」。

正确做法是用 UI Automator 拿真实控件坐标：

```bash
adb shell uiautomator dump /sdcard/ui.xml
adb pull /sdcard/ui.xml
# 解析 text="确认" 节点的 bounds，取中心点后 input tap
```

### 4.4 导入结果

| 批次 | 条目 | 累计 |
|---|---|---|
| 主库（351） | 351 | 351 |
| 主站补充（10） | 10 | 361 |
| 测试源（误建） | 1 | 362 |

---

## 5. 如何验证真的导入成功

不要相信 UI 上的数字（可能未刷新），用 Legado 自带的 Web 服务直接查数据库：

1. App 内 **我的 → Web 服务** 打开开关（默认端口 1122）
2. 电脑端映射端口：`adb forward tcp:1122 tcp:1122`
3. 查询：

```bash
curl http://127.0.0.1:1122/getBookSources
```

返回 JSON，`data` 数组长度就是真实书源数。实测 362 条，中文按 UTF-8 正常返回。

> 顺带发现：`/getBookSource`（单数）需要 `?url=` 参数；`POST /deleteBookSources` 永远返回 `{"data":"已执行","isSuccess":true}` 但**不会真的删除**，是空实现。删除只能在 UI 里长按条目操作。

---

## 6. 设备上留下的文件

| 路径 | 大小 | 用途 |
|---|---|---|
| `/sdcard/Download/legado-booksource.json` | 1.94 MB | 351 条主库（已导入） |
| `/sdcard/Download/legado-booksource-extended.json` | 5.69 MB | 1023 条扩展版（**未导入**，备用） |
| `/sdcard/Download/legado-purify.json` | 38 KB | 净化规则（去广告/水印） |

电脑端原始文件在 `%LOCALAPPDATA%\boox-root\legado\`，合并脚本 `merge.py` 也在里面。

---

## 7. 使用建议

1. **降低并发**：我的 → 其它设置 → 「预下载」调到 1~5、「更新和搜索线程数」调到 1~5。
   362 个源同时搜索极易触发站点限流（封 IP / 弹验证），调低反而更快出结果。
2. **跑一次校验**：书源管理 → 右上角 ⋮ → 「校验所选」。失效的源会自动归入「失效」分组，可批量禁用。
   351 条里大约一半是活的，这是正常比例。
3. **善用换源**：详情页右上角「换源」，同一本书在不同源之间切换，遇到排版差的直接换。

---

## 8. 踩坑清单

1. **`file://` 本地导入不被 scheme 支持**，报「格式不对」，必须走 http(s)。
2. **导入对话框的按钮位置随条目数浮动**，固定坐标点击会静默失败（无报错、无提示）。
3. **UI 上的数量可能不刷新**，重启 App 也未必更新，以 Web API 为准。
4. **deleteBookSources 是空实现**，别指望脚本删除。
5. **PowerShell 5.1 读 UTF-8 无 BOM 的 .ps1 会按 ANSI 解码**，脚本里的中文全部乱码导致语法错误——脚本要么全英文，要么存成带 BOM 的 UTF-8。这次因此浪费了不少时间，最后改用 Python 处理 JSON 和 HTTP。
6. **raw.githubusercontent 在本机不稳定**，大文件会截断，需要校验长度或走镜像（`ghfast.top`、`cdn.jsdelivr.net`）。

---

## 9. 参考

- [阅读 Legado 官方仓库](https://github.com/gedoor/legado)
- [tickmao/Novel 书源合集](https://github.com/tickmao/Novel)
- [XIU2/Yuedu 书源](https://github.com/XIU2/Yuedu)
- [README 主文档](README.md)（同一台 Boox Nova Pro 的免 root 精简记录）
