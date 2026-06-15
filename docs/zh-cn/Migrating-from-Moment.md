# 从 Moment.js 迁移到 Day.js 实践指南

> Day.js 的 API 设计大量对齐 Moment.js，「如果你会用 Moment.js，基本就会用 Day.js」。但二者在**不可变性**、**插件化**、**时区**、**自定义解析/格式化**上有几个关键差异，是迁移时踩坑的重灾区。本文聚焦这几块，给出可直接落地的配置与对照写法。

### 提醒

完整 API 以官网为准：📚[插件列表](https://day.js.org/docs/en/plugin/plugin) · 📚[解析](https://day.js.org/docs/en/parse/parse) · 📚[安装](https://day.js.org/docs/en/installation/installation)。本文示例均基于本仓库 `src/plugin/` 下的插件源码与 `test/plugin/` 用例核对。

---

## 一、两个必须先建立的心智差异

迁移失败往往不是某个 API 不存在，而是下面这两点没先想清楚。

### 1. Day.js 对象是不可变的（Immutable）

Moment 的 `add` / `subtract` / `set` / `startOf` 等会**就地修改**原对象；Day.js 一律**返回新对象**，原对象不变。

```js
// Moment：就地修改，m 被改成了明天
const m = moment('2024-01-01')
m.add(1, 'day')
m.format('YYYY-MM-DD') // '2024-01-02'  ← 原对象变了

// Day.js：返回新对象，d 不变
const d = dayjs('2024-01-01')
d.add(1, 'day')
d.format('YYYY-MM-DD') // '2024-01-01'  ← 原对象没变！
const d2 = d.add(1, 'day') // 必须接住返回值
d2.format('YYYY-MM-DD') // '2024-01-02'
```

**最典型的踩坑**——在循环里累加：

```js
// ❌ Moment 写法直接搬过来，结果全是同一天
let cursor = dayjs('2024-01-01')
const days = []
for (let i = 0; i < 7; i++) {
  cursor.add(1, 'day')   // 返回值被丢弃，cursor 永远是 01-01
  days.push(cursor.format('YYYY-MM-DD'))
}

// ✅ 接住返回值
let cursor = dayjs('2024-01-01')
const days = []
for (let i = 0; i < 7; i++) {
  cursor = cursor.add(1, 'day')
  days.push(cursor.format('YYYY-MM-DD'))
}
```

> 因为不可变，Moment 里常见的 `m.clone()` 在 Day.js 里基本用不到；需要拷贝时用 `dayjs(existing)` 即可。

### 2. Day.js 核心很小，功能靠插件按需加载

Moment 是「全家桶」，`fromNow()`、`isBetween()`、`duration()`、时区、`Q`/`Do` 等格式 token 都内置。Day.js 核心只保留解析/取值设值/加减/比较/格式化等最常用能力，**其余全部是插件**，不 `extend` 就用不了，调用时会直接 `xxx is not a function`。

| 你在 Moment 里用的 | Day.js 对应插件 |
| --- | --- |
| `fromNow()` / `from()` / `toNow()` | `relativeTime` |
| `calendar()` | `calendar` |
| `isBetween()` | `isBetween` |
| `isSameOrBefore()` / `isSameOrAfter()` | `isSameOrBefore` / `isSameOrAfter` |
| `week()` / `isoWeek()` | `weekOfYear` / `isoWeek` |
| `quarter()` | `quarterOfYear` |
| `duration()` | `duration` |
| `utc()` | `utc` |
| `tz()`（moment-timezone） | `timezone`（依赖 `utc`） |
| `Q` `Do` `k` `X` `x` `z` 等格式 token | `advancedFormat` |
| `L` `LL` `LT` `LLLL` 等本地化格式 | `localizedFormat` |
| 按指定格式解析非 ISO 字符串 | `customParseFormat` |
| `dayjs({...})` 对象入参 / `dayjs([...])` 数组入参 | `objectSupport` / `arraySupport` |
| `min()` / `max()` | `minMax` |
| `updateLocale()` / `localeData()` | `updateLocale` / `localeData` |

---

## 二、插件配置：建一个统一入口

不要在每个文件零散 `extend`，否则容易出现「A 文件 extend 了，B 文件没 extend」的偶发报错。推荐建一个集中模块，全项目从这里引入 `dayjs`。

```js
// src/utils/dayjs.js
import dayjs from 'dayjs'

// —— 时区（timezone 依赖 utc，必须先 extend utc）——
import utc from 'dayjs/plugin/utc'
import timezone from 'dayjs/plugin/timezone'

// —— 解析与格式化 ——
import customParseFormat from 'dayjs/plugin/customParseFormat'
import advancedFormat from 'dayjs/plugin/advancedFormat'
import localizedFormat from 'dayjs/plugin/localizedFormat'

// —— 常用能力 ——
import duration from 'dayjs/plugin/duration'
import relativeTime from 'dayjs/plugin/relativeTime'
import isBetween from 'dayjs/plugin/isBetween'

// —— 语言包按需引入 ——
import 'dayjs/locale/zh-cn'

dayjs.extend(utc)
dayjs.extend(timezone)        // 顺序：utc 在前，timezone 在后
dayjs.extend(customParseFormat)
dayjs.extend(advancedFormat)
dayjs.extend(localizedFormat)
dayjs.extend(duration)
dayjs.extend(relativeTime)    // duration.humanize() 依赖它
dayjs.extend(isBetween)

dayjs.locale('zh-cn')                 // 设置全局语言
dayjs.tz.setDefault('Asia/Shanghai')  // 设置全局默认时区（可选）

export default dayjs
```

```js
// 业务代码统一从这里引入，确保插件已就绪
import dayjs from '@/utils/dayjs'
```

要点：

- **`extend` 是幂等的**，重复 extend 同一插件无副作用，但仍建议集中一次。
- **顺序很重要**：`timezone` 依赖 `utc`，`utc` 必须先 extend；`duration().humanize()` 依赖 `relativeTime`。
- **语言包不会自动全量打包**，用哪个 `import 'dayjs/locale/xx'` 哪个，再 `dayjs.locale('xx')` 生效。

---

## 三、时区处理（utc + timezone）

这是迁移中最容易出错的部分。Day.js 把时区拆成两个插件：`utc` 处理 UTC / 偏移量，`timezone` 处理 IANA 命名时区（如 `Asia/Shanghai`），后者依赖前者。

### 3.1 UTC 模式

```js
dayjs.utc()                          // 当前时间，UTC 模式
dayjs.utc('2024-01-01 12:00')        // 按 UTC 解析
dayjs('2024-01-01T12:00:00Z').utc()  // 本地实例转成 UTC 模式
dayjs.utc().local()                  // 从 UTC 模式转回本地模式
dayjs().isUTC()                      // 是否处于 UTC 模式
```

`.utc(true)` 的 `keepLocalTime` 参数：保持「墙上时间」不变，只切换模式（不换算时刻）。

```js
dayjs('2024-01-01 12:00').utc().format()      // 时刻换算到 UTC，小时数会变
dayjs('2024-01-01 12:00').utc(true).format()  // 12:00 这个数字保留，仅打上 UTC 标记
```

> UTC 模式下 `.format()` 不传参的默认输出是 `YYYY-MM-DDTHH:mm:ss[Z]`（见 `src/plugin/utc/index.js`）。

### 3.2 命名时区转换

```js
// moment-timezone:  moment.tz('2014-06-01 12:00', 'America/New_York')
// Day.js:
dayjs.tz('2014-06-01 12:00', 'America/New_York')          // 按该时区解析字符串
dayjs.tz('2014-06-01', 'YYYY-MM-DD', 'America/New_York')  // 带格式按该时区解析

dayjs('2014-06-01T12:00:00Z').tz('America/Los_Angeles')   // 把已有实例换算到目标时区
dayjs.utc('2014-06-01 12:00').tz('Europe/Paris')          // 先 UTC 再换时区

dayjs.tz.guess()                       // 猜测当前环境时区，如 'Asia/Shanghai'
dayjs.tz.setDefault('Asia/Shanghai')   // 设置默认时区，之后 .tz() 不传参即用它
dayjs().offsetName('short')            // 时区缩写，如 'GMT+8'（需 advancedFormat 的 z token 配合）
```

> ⚠️ **注意 `dayjs.tz()` 的参数顺序**：时区永远是**最后一个**参数。两参时是 `(input, timezone)`，三参时才是 `(input, format, timezone)`。把时区写在中间会被当成 format 解析。

### 3.3 偏移量 `utcOffset`：最隐蔽的坑

`.utcOffset(input)` 的入参单位会**根据数值大小自动判定**：`Math.abs(input) <= 16` 视为**小时**，否则视为**分钟**（见 `src/plugin/utc/index.js`）。

```js
dayjs().utcOffset(8)    // +8 小时（8 ≤ 16，按小时）
dayjs().utcOffset(480)  // +8 小时（480 > 16，按分钟 = 480/60）
dayjs().utcOffset(8 * 60) // 同上，+8 小时
// 想表达「8 分钟」是做不到的，会被当成 8 小时
```

而**读取** `.utcOffset()` 返回的是**分钟**：

```js
dayjs('2014-06-01T12:00:00Z').tz('America/Los_Angeles').utcOffset() // -420（= -7*60）
```

### 3.4 DST（夏令时）与 Node 环境

- `timezone` 插件底层用 `Intl.DateTimeFormat` + `formatToParts` 计算偏移，**能正确处理夏令时**：同一地点夏季/冬季偏移不同（如 `America/Los_Angeles` 夏 `-07:00`、冬 `-08:00`）会自动区分。
- **Node 环境注意 ICU 数据**：`timezone` 依赖完整的 Intl 时区数据。Node 13+ 默认带 full-icu，一般没问题；老版本或精简构建可能拿不到时区数据，导致 `.tz()` 结果不对。需要时通过 `full-icu` 包或 `NODE_ICU_DATA` 环境变量补齐。
- `Intl.DateTimeFormat` 的实例创建较慢，插件内部已做缓存，但仍建议避免在超大循环里反复 `.tz()`。

---

## 四、解析与自定义格式化

### 4.1 默认只认 ISO 8601 → 非 ISO 字符串必须用 customParseFormat

这是另一个高频坑：Day.js **核心**只可靠解析 ISO 8601 类字符串。把 Moment 里「随手丢个格式就能解析」的写法直接搬过来，会得到 `Invalid Date`。

```js
// ❌ 没有 customParseFormat 时
dayjs('12-25-1995').isValid()  // false（非 ISO，无法解析）

// ✅ extend(customParseFormat) 后，按格式解析
dayjs('12-25-1995', 'MM-DD-YYYY').isValid()        // true
dayjs('2024/01/02 14:30', 'YYYY/MM/DD HH:mm')      // OK
dayjs('30/1/2020 10:59 PM', 'D/M/YYYY h:mm A')     // OK（含 12 小时制 + AM/PM）
```

### 4.2 严格模式

第三个参数传 `true` 开启严格解析（输入必须与格式**完全**匹配），对应 moment 的 `moment(str, fmt, true)`。

```js
dayjs('1970-00-00', 'YYYY-MM-DD', true).isValid()   // false（严格，非法日期）
dayjs('2020-Jan-01', 'YYYY-MMM-DD', true).isValid() // true
```

### 4.3 按语言解析（月份名/上下午等）

第三个参数传语言代码即可；与严格模式叠加时为四个参数 `(input, format, locale, strict)`。

```js
dayjs('2018 三月 15', 'YYYY MMMM DD', 'zh-cn').isValid()       // true
dayjs('2018 三月 15', 'YYYY MMMM DD', 'zh-cn', true).format('YYYY MMMM DD')
// 严格 + 指定语言
```

> 两位数年份的世纪判定：`> 68` 归入 19xx，否则 20xx（见 `parseTwoDigitYear`，可通过插件 option 自定义）。

### 4.4 多格式尝试

入参传**格式数组**，按顺序匹配第一个有效的：

```js
dayjs('2024-01-02', ['YYYY/MM/DD', 'YYYY-MM-DD']).isValid() // true
```

### 4.5 输出格式：缺失的 token 要靠插件

核心 `format()` 支持 `YYYY MM DD HH mm ss SSS A Z` 等常用 token。Moment 里常用但 Day.js **核心没有**的，需要 `advancedFormat`：

| Token | 含义 | 来源插件 |
| --- | --- | --- |
| `Q` | 季度 | `advancedFormat` |
| `Do` | 带序数的日（1st/2nd…） | `advancedFormat` |
| `k` `kk` | 1–24 小时制 | `advancedFormat` |
| `X` `x` | Unix 秒 / 毫秒时间戳 | `advancedFormat` |
| `w` `ww` `wo` `W` `WW` | 周序号 | `advancedFormat`（依赖 weekOfYear/isoWeek） |
| `z` `zzz` | 时区名 | `advancedFormat`（配合 timezone） |
| `gggg` `GGGG` | week year | `advancedFormat` |
| `L` `LL` `LLL` `LLLL` `LT` `LTS` | 本地化日期/时间 | `localizedFormat` |

```js
dayjs.extend(advancedFormat)
dayjs('2024-04-15').format('Q Do k X') // 季度、序数日、1–24 时、时间戳

dayjs.extend(localizedFormat)
dayjs().locale('zh-cn').format('LLLL') // 本地化长格式
```

> 未加载对应插件时，这些 token 会被**原样输出**（不会报错，但结果不对），排查时容易误判。

---

## 五、Duration（时长）

`duration` 是插件，API 与 moment 基本一致。

```js
dayjs.extend(duration)

dayjs.duration(2, 'days')          // 2 天
dayjs.duration({ days: 2, hours: 3 })
dayjs.duration('P1Y2M3DT4H')       // ISO 8601 时长字符串

const d = dayjs.duration(90, 'minutes')
d.asHours()    // 1.5
d.hours()      // 1（取「时」分量）
d.minutes()    // 30

// 与实例相加减
dayjs('2024-01-01').add(dayjs.duration(1, 'month'))

// 人类可读（依赖 relativeTime 插件！）
dayjs.duration(1, 'hour').humanize(true) // '1 小时'
```

> `humanize()` 内部调用 `fromNow`，**必须同时 extend `relativeTime`**，否则报错。

---

## 六、常见踩坑点速查表

| 现象 | 根因 | 解决 |
| --- | --- | --- |
| `add/subtract` 后值没变 | Day.js 不可变，返回新对象 | 接住返回值：`d = d.add(...)` |
| 循环里日期始终不变 | 同上，丢弃了返回值 | `cursor = cursor.add(1, 'day')` |
| 非 ISO 字符串变 `Invalid Date` | 核心只解析 ISO 8601 | `extend(customParseFormat)` + 传格式 |
| `xxx.fromNow is not a function` | 功能在插件里 | extend `relativeTime` |
| `xxx.isBetween is not a function` | 同上 | extend `isBetween` |
| `dayjs.duration is not a function` | 同上 | extend `duration` |
| `dayjs.tz is not a function` | 时区是插件 | extend `utc` **和** `timezone` |
| `.tz()` 结果不对（Node） | 缺完整 ICU 时区数据 | Node 13+ 或安装 `full-icu` |
| `.tz('YYYY-MM-DD', 'Asia/...')` 解析错 | 时区参数位置写错 | 时区放**最后**：`(input, format, tz)` |
| `.utcOffset(8)` 以为是 8 分钟 | `≤16` 按小时解析 | 要分钟用 ≥17 的值或显式 `8*60` |
| `Q`/`Do`/`L` 等 token 原样输出 | 未加载格式插件 | extend `advancedFormat` / `localizedFormat` |
| `duration.humanize()` 报错 | 依赖 relativeTime | extend `relativeTime` |
| 语言没生效 | 语言包未引入 | `import 'dayjs/locale/zh-cn'` 后 `dayjs.locale('zh-cn')` |

> 月份/星期仍是 **0 基**（`month()` 0=一月、`day()` 0=周日），与 Moment 一致，这点不用改。

---

## 七、迁移检查清单

1. 建立统一的 `dayjs` 入口模块，集中 `extend` 所有用到的插件（注意 `utc` 在 `timezone` 之前）。
2. 全局搜索 `.add(` / `.subtract(` / `.set(` / `.startOf(` / `.endOf(`，确认**返回值都被接住**。
3. 全局搜索 `moment(` 的**带格式解析**和**非 ISO 字符串解析**，补 `customParseFormat` 并传格式。
4. 全局搜索 `.fromNow(` / `.isBetween(` / `.duration(` / `.tz(` / `.calendar(` 等，确认对应插件已加载。
5. 检查所有 `.format(` 中是否含 `Q` `Do` `k` `X` `L` `LL` 等 token，补 `advancedFormat` / `localizedFormat`。
6. 时区相关逻辑重点回归测试 **DST 边界**与 **Node 服务端 ICU**。
7. 留意 `utcOffset` 入参单位（小时/分钟）的边界。

---

## 参考

- 📚[Day.js 插件列表](https://day.js.org/docs/en/plugin/plugin)
- 📚[解析（Parse）](https://day.js.org/docs/en/parse/parse)
- 📚[安装](https://day.js.org/docs/en/installation/installation)
- 插件源码（本仓库）：`src/plugin/utc`、`src/plugin/timezone`、`src/plugin/customParseFormat`、`src/plugin/advancedFormat`、`src/plugin/localizedFormat`、`src/plugin/duration`
