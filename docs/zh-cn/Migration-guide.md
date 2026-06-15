# Moment.js 迁移至 Day.js 实践指南

> 本文档涵盖从 Moment.js 迁移到 Day.js 的完整实践方案，重点覆盖时区处理、插件配置和常见踩坑点。

## 目录

- [迁移概览](#迁移概览)
- [插件配置](#插件配置)
- [API 对照表](#api-对照表)
- [时区处理](#时区处理)
- [自定义格式化](#自定义格式化)
- [Duration 处理](#duration-处理)
- [国际化](#国际化)
- [常见踩坑点](#常见踩坑点)
- [推荐迁移流程](#推荐迁移流程)
- [集中式日期工具模块](#集中式日期工具模块)

---

## 迁移概览

### 为什么迁移

| | Moment.js | Day.js |
|---|---|---|
| 包体积 (gzip) | ~72 kB | ~2 kB |
| 设计模式 | 可变 (Mutable) | 不可变 (Immutable) |
| Tree Shaking | 不支持 | 支持 |
| API 风格 | 与 Day.js 高度一致 | 与 Moment.js 高度一致 |

Day.js 的 API 设计刻意与 Moment.js 保持高度一致，大部分场景下可以做到近乎无缝替换。但由于 Day.js 采用**不可变设计**和**插件化架构**，迁移时仍需注意若干关键差异。

### 核心设计差异：不可变性

Day.js 的所有操作都返回**新实例**，不会修改原对象。这是迁移过程中最大的思维转变点：

```javascript
// Moment.js（可变）
const m = moment('2025-01-01')
m.add(1, 'day')
console.log(m.format('YYYY-MM-DD')) // '2025-01-02' ← 原对象被修改

// Day.js（不可变）
const d = dayjs('2025-01-01')
d.add(1, 'day')
console.log(d.format('YYYY-MM-DD')) // '2025-01-01' ← 原对象不变

// Day.js 正确用法：需要重新赋值
let d2 = dayjs('2025-01-01')
d2 = d2.add(1, 'day')
console.log(d2.format('YYYY-MM-DD')) // '2025-01-02'
```

**特别注意链式调用中的副作用：**

```javascript
// Moment.js（可变，链式调用中每一步都在修改同一对象）
var m = moment()
m.add(1, 'day').startOf('day')
// m 已经被修改为「明天的零点」

// Day.js（不可变，必须重新赋值）
let d = dayjs()
d.add(1, 'day').startOf('day') // d 仍然是原来的值！
// 正确写法：
d = d.add(1, 'day').startOf('day')
```

---

## 插件配置

Moment.js 是「电池全包」的设计，所有功能内置。Day.js 采用模块化插件架构，需要按需引入。

### Moment.js 内置功能 → Day.js 插件映射

| Moment.js 内置功能 | Day.js 插件 | 引入路径 |
|---|---|---|
| 自定义格式解析 `moment(str, format)` | `customParseFormat` | `dayjs/plugin/customParseFormat` |
| 时区支持 `moment.tz()` | `utc` + `timezone` | `dayjs/plugin/utc`、`dayjs/plugin/timezone` |
| UTC 模式 `moment.utc()` | `utc` | `dayjs/plugin/utc` |
| Duration `moment.duration()` | `duration` | `dayjs/plugin/duration` |
| 相对时间 `.fromNow()` | `relativeTime` | `dayjs/plugin/relativeTime` |
| 本地化格式 `L`、`LL`、`LLL` | `localizedFormat` | `dayjs/plugin/localizedFormat` |
| 高级格式化 `Qo`、`Do`、`X` | `advancedFormat` | `dayjs/plugin/advancedFormat` |
| 对象输入 `moment({year: 2025})` | `objectSupport` | `dayjs/plugin/objectSupport` |
| 季度 `.quarter()` | `quarterOfYear` | `dayjs/plugin/quarterOfYear` |
| `.isBetween()` | `isBetween` | `dayjs/plugin/isBetween` |
| `.isSameOrBefore()` | `isSameOrBefore` | `dayjs/plugin/isSameOrBefore` |
| `.isSameOrAfter()` | `isSameOrAfter` | `dayjs/plugin/isSameOrAfter` |
| `moment.localeData()` | `localeData` | `dayjs/plugin/localeData` |
| 周数 `.week()` | `weekOfYear` | `dayjs/plugin/weekOfYear` |
| `moment.isMoment()` | `isMoment` | `dayjs/plugin/isMoment` |
| `moment.updateLocale()` | `updateLocale` | `dayjs/plugin/updateLocale` |

### 插件加载顺序（重要！）

部分插件之间存在依赖关系，**加载顺序不正确会导致运行时报错或静默失效**：

```javascript
import dayjs from 'dayjs'
import utc from 'dayjs/plugin/utc'
import timezone from 'dayjs/plugin/timezone'
import customParseFormat from 'dayjs/plugin/customParseFormat'
import advancedFormat from 'dayjs/plugin/advancedFormat'
import localizedFormat from 'dayjs/plugin/localizedFormat'
import duration from 'dayjs/plugin/duration'
import relativeTime from 'dayjs/plugin/relativeTime'
import objectSupport from 'dayjs/plugin/objectSupport'
import localeData from 'dayjs/plugin/localeData'
import updateLocale from 'dayjs/plugin/updateLocale'
import isMoment from 'dayjs/plugin/isMoment'

// 有依赖关系的插件必须按顺序加载
dayjs.extend(utc)                   // 1. utc 必须最先加载
dayjs.extend(timezone)              // 2. timezone 依赖 utc，必须在其后
dayjs.extend(customParseFormat)     // 3. 如需 dayjs.tz(str, format, tz) 解析

// 以下插件无顺序要求
dayjs.extend(advancedFormat)
dayjs.extend(localizedFormat)
dayjs.extend(duration)
dayjs.extend(relativeTime)
dayjs.extend(objectSupport)
dayjs.extend(localeData)
dayjs.extend(updateLocale)
dayjs.extend(isMoment)
```

---

## API 对照表

### 解析 (Parse)

| 场景 | Moment.js | Day.js |
|---|---|---|
| ISO 8601 字符串 | `moment('2025-01-01')` | `dayjs('2025-01-01')` |
| Date 对象 | `moment(new Date())` | `dayjs(new Date())` |
| Unix 毫秒时间戳 | `moment(1609459200000)` | `dayjs(1609459200000)` |
| Unix 秒时间戳 | `moment.unix(1609459200)` | `dayjs.unix(1609459200)` |
| 自定义格式解析 | `moment('01/01/2025', 'MM/DD/YYYY')` | `dayjs('01/01/2025', 'MM/DD/YYYY')` ⚠️ 需 `customParseFormat` 插件 |
| 严格模式解析 | `moment(str, fmt, true)` | `dayjs(str, fmt, true)` ⚠️ 需 `customParseFormat` 插件 |
| 数组输入 | `moment([2025, 0, 15])` | ❌ 不支持，需 `objectSupport` 插件 |
| 对象输入 | `moment({year: 2025, month: 0})` | `dayjs({year: 2025, month: 0})` ⚠️ 需 `objectSupport` 插件 |

### 操作 (Manipulate)

| 场景 | Moment.js | Day.js |
|---|---|---|
| 加一天 | `.add(1, 'day')` | `.add(1, 'day')` |
| 减一月 | `.subtract(1, 'month')` | `.subtract(1, 'month')` |
| 设置年份 | `.set('year', 2025)` | `.set('year', 2025)` |
| 设置多个字段 | `.set({year: 2025, month: 5})` | `.set({year: 2025, month: 5})` ⚠️ 需 `objectSupport` 插件 |
| 取月初 | `.startOf('month')` | `.startOf('month')` |
| 取月末 | `.endOf('month')` | `.endOf('month')` |
| 克隆 | `.clone()` | `.clone()` 可用但因不可变设计**已无必要** |

### 查询 (Query)

| 场景 | Moment.js | Day.js |
|---|---|---|
| 是否之前 | `.isBefore(date)` | `.isBefore(date)` |
| 是否之后 | `.isAfter(date)` | `.isAfter(date)` |
| 是否相同 | `.isSame(date)` | `.isSame(date)` |
| 是否范围之间 | `.isBetween(a, b)` | `.isBetween(a, b)` ⚠️ 需 `isBetween` 插件 |
| 是否有效日期 | `.isValid()` | `.isValid()` ⚠️ 默认行为不同，见踩坑点 |

### 静态方法

| Moment.js | Day.js |
|---|---|
| `moment.isMoment(input)` | `dayjs.isDayjs(input)` 或加载 `isMoment` 插件后使用 `dayjs.isMoment(input)` |
| `moment.isDate(input)` | 使用原生 `input instanceof Date` |
| `moment.isArray(input)` | 使用原生 `Array.isArray(input)` |
| `moment.max(a, b)` | 无内置等效，需自行实现 |
| `moment.min(a, b)` | 无内置等效，需自行实现 |

---

## 时区处理

时区是迁移中**最复杂、风险最高**的部分。两个库在架构上有本质区别。

### 架构差异

| | Moment-Timezone | Day.js |
|---|---|---|
| 时区数据来源 | 自带 IANA tzdata 数据库 | 依赖运行环境的 `Intl.DateTimeFormat` API |
| 额外包体积 | 较大（包含时区数据） | 零额外体积（利用浏览器/Node.js 内置数据） |
| 历史日期准确性 | 高（自带数据） | 依赖运行环境的 Intl 实现，旧环境可能不准确 |

### 基本时区操作

```javascript
// 加载插件（顺序重要！）
import utc from 'dayjs/plugin/utc'
import timezone from 'dayjs/plugin/timezone'
dayjs.extend(utc)
dayjs.extend(timezone)

// 在指定时区解析日期
dayjs.tz('2025-06-15 12:00:00', 'America/New_York')
// Moment 等效: moment.tz('2025-06-15 12:00:00', 'America/New_York')

// 转换到指定时区显示
dayjs('2025-06-15T12:00:00Z').tz('Asia/Shanghai').format('YYYY-MM-DD HH:mm:ss')
// → '2025-06-15 20:00:00'

// 猜测用户时区
dayjs.tz.guess()
// → 'Asia/Shanghai'

// 设置全局默认时区
dayjs.tz.setDefault('Asia/Shanghai')
```

### 带自定义格式的时区解析

需要同时加载 `utc`、`timezone`、`customParseFormat` 三个插件：

```javascript
import utc from 'dayjs/plugin/utc'
import timezone from 'dayjs/plugin/timezone'
import customParseFormat from 'dayjs/plugin/customParseFormat'

dayjs.extend(utc)
dayjs.extend(timezone)
dayjs.extend(customParseFormat)

// 带格式的时区解析
dayjs.tz('15-06-2025 12:00', 'DD-MM-YYYY HH:mm', 'Europe/London')
```

### UTC 操作

```javascript
import utc from 'dayjs/plugin/utc'
dayjs.extend(utc)

// 创建 UTC 时间
dayjs.utc('2025-06-15')
// Moment 等效: moment.utc('2025-06-15')

// 判断是否 UTC
dayjs.utc().isUTC() // true

// 转换到 UTC（保持本地时间不变，底层时间戳偏移）
dayjs('2025-06-15 12:00:00').utc(true)
// Moment 等效: moment('2025-06-15 12:00:00').utc(true)

// 转回本地时间
dayjs.utc('2025-06-15').local()

// 获取/设置 UTC 偏移量（单位：分钟）
dayjs().utcOffset()      // 获取，如 480（东八区）
dayjs().utcOffset(8)     // 设置，值为 ±16 以内视为小时，自动 ×60
dayjs().utcOffset(480)   // 设置，直接传分钟数
dayjs().utcOffset('+08:00') // 设置，字符串格式
```

### 时区名称显示

需要同时加载 `timezone` 和 `advancedFormat` 插件：

```javascript
import utc from 'dayjs/plugin/utc'
import timezone from 'dayjs/plugin/timezone'
import advancedFormat from 'dayjs/plugin/advancedFormat'

dayjs.extend(utc)
dayjs.extend(timezone)
dayjs.extend(advancedFormat)

// 短名称
dayjs.tz('2025-01-15', 'America/New_York').format('z')
// → 'EST'

// 长名称
dayjs.tz('2025-01-15', 'America/New_York').format('zzz')
// → 'Eastern Standard Time'

// 程序化获取
dayjs.tz('2025-01-15', 'America/New_York').offsetName('short') // 'EST'
dayjs.tz('2025-01-15', 'America/New_York').offsetName('long')  // 'Eastern Standard Time'
```

### 时区相关的已知限制

1. **`moment.parseZone()` 无等效替代** — Moment 的 `parseZone()` 会保留输入字符串中的时区偏移信息。Day.js 会丢弃该信息，目前没有直接替代方案。
2. **夏令时回退 (Fall Back) 的歧义时间** — 在夏令时回退时，同一本地时间会出现两次（如 `2025-11-02 01:30:00` 在 `America/New_York` 存在两次）。Day.js 对此的处理方式与 Moment-Timezone 不同，需特别注意。
3. **历史日期的准确性** — Day.js 依赖运行环境的 `Intl.DateTimeFormat`，对于远古日期（如 1900 年之前）的时区偏移计算可能与 Moment-Timezone 的自带数据不一致。
4. **`startOf` 的时区感知** — 当使用 `tz()` 后调用 `startOf('day')`，Day.js 会正确地在目标时区计算当天零点，但内部实现是先剥离时区、计算、再恢复时区。

---

## 自定义格式化

### 基础格式化（内置，无需插件）

以下 token 在 Day.js 核心中直接可用，与 Moment.js 行为一致：

| Token | 输出 | 说明 |
|---|---|---|
| `YYYY` | 2025 | 4 位年份 |
| `YY` | 25 | 2 位年份 |
| `MM` | 01-12 | 月份，补零 |
| `M` | 1-12 | 月份 |
| `DD` | 01-31 | 日，补零 |
| `D` | 1-31 | 日 |
| `HH` | 00-23 | 24 小时制，补零 |
| `H` | 0-23 | 24 小时制 |
| `hh` | 01-12 | 12 小时制，补零 |
| `h` | 1-12 | 12 小时制 |
| `mm` | 00-59 | 分钟，补零 |
| `ss` | 00-59 | 秒，补零 |
| `SSS` | 000-999 | 毫秒 |
| `Z` | +08:00 | UTC 偏移 |
| `ZZ` | +0800 | UTC 偏移（无冒号） |
| `A` | AM/PM | 大写 |
| `a` | am/pm | 小写 |

### 需要插件的格式化 Token

| Token | 输出 | 所需插件 |
|---|---|---|
| `Q` | 1-4 | `advancedFormat` |
| `Do` | 1st, 2nd... | `advancedFormat` |
| `k`, `kk` | 1-24（24 小时制，从 1 开始） | `advancedFormat` |
| `X` | 1410715640（Unix 秒） | `advancedFormat` |
| `x` | 1410715640579（Unix 毫秒） | `advancedFormat` |
| `w`, `ww` | 1-53（年内周数） | `advancedFormat` + `weekOfYear` |
| `gggg` | 2025（周年） | `advancedFormat` + `weekYear` |
| `z` | EST（短时区名） | `advancedFormat` + `timezone` |
| `zzz` | Eastern Standard Time | `advancedFormat` + `timezone` |
| `L` | 01/15/2025 | `localizedFormat` |
| `LL` | January 15, 2025 | `localizedFormat` |
| `LLL` | January 15, 2025 3:30 PM | `localizedFormat` |
| `LLLL` | Thursday, January 15, 2025 3:30 PM | `localizedFormat` |
| `LT` | 3:30 PM | `localizedFormat` |
| `LTS` | 3:30:25 PM | `localizedFormat` |

### 转义字符

与 Moment.js 一致，使用方括号 `[]` 转义不需要格式化的文本：

```javascript
dayjs().format('YYYY-MM-DD [是] dddd')
// → '2025-01-15 是 Wednesday'

dayjs().format('[Today is] MMMM Do')
// → 'Today is January 15th'  ← 需 advancedFormat 插件支持 Do
```

---

## Duration 处理

需要加载 `duration` 插件：

```javascript
import duration from 'dayjs/plugin/duration'
dayjs.extend(duration)
```

### 基本用法

```javascript
// 创建 Duration
dayjs.duration(2, 'hours')
dayjs.duration({ hours: 2, minutes: 30 })
dayjs.duration(7200000) // 毫秒

// ISO 8601 格式
dayjs.duration('PT2H30M')

// Moment 等效: moment.duration(2, 'hours')
```

### Duration 方法

```javascript
const dur = dayjs.duration({ hours: 2, minutes: 30 })

dur.asHours()       // 2.5
dur.asMinutes()     // 150
dur.as('seconds')   // 9000
dur.hours()         // 2（取部分）
dur.minutes()       // 30（取部分）

dur.humanize()      // '3 hours'（需同时加载 relativeTime 插件）
dur.toISOString()   // 'PT2H30M'
dur.valueOf()       // 9000000（毫秒）
```

### Duration 差异注意

- **ISO 字符串含周数时精度不同**：`dayjs.duration('P2M3W4D').asDays()` 返回 `85.833...`，而 Moment.js 返回 `86`。差异来自月份常量的计算方式不同（Day.js 用 365/12，Moment 用实际天数 61）。
- **`.format()` 方法差异**：Day.js 的 duration 有 `.format()` 方法，默认格式为 `'YYYY-MM-DDTHH:mm:ss'`，但**不支持** Moment 风格的模板字符串如 `'h [hrs] m [min]'`。如需自定义格式输出，需自行拼接。

---

## 国际化

### Moment.js vs Day.js 国际化对比

Moment.js 默认包含所有 locale，Day.js 需要**显式导入**：

```javascript
// Moment.js — 内置所有 locale
moment.locale('zh-cn')

// Day.js — 需要显式导入 locale 文件
import 'dayjs/locale/zh-cn'
dayjs.locale('zh-cn')
```

### 按需加载 locale

```javascript
// 全局设置
import 'dayjs/locale/ja'
dayjs.locale('ja')

// 单个实例使用
import 'dayjs/locale/fr'
dayjs().locale('fr').format('dddd D MMMM')

// 动态加载（适用于 webpack/vite 等打包工具）
const loadLocale = async (locale) => {
  await import(`dayjs/locale/${locale}`)
  dayjs.locale(locale)
}
```

### 修改 locale 配置

需要加载 `updateLocale` 插件：

```javascript
import updateLocale from 'dayjs/plugin/updateLocale'
dayjs.extend(updateLocale)

// 修改已有的 locale 配置
dayjs.updateLocale('en', {
  weekStart: 1 // 周一作为一周起始
})
```

### 获取 locale 数据

需要加载 `localeData` 插件：

```javascript
import localeData from 'dayjs/plugin/localeData'
dayjs.extend(localeData)

// 获取月份列表
dayjs.months()        // ['January', 'February', ...]
dayjs.monthsShort()   // ['Jan', 'Feb', ...]

// 获取星期列表
dayjs.weekdays()      // ['Sunday', 'Monday', ...]
dayjs.weekdaysShort() // ['Sun', 'Mon', ...]
dayjs.weekdaysMin()   // ['Su', 'Mo', ...]

// locale 数据对象
const data = dayjs().localeData()
data.firstDayOfWeek() // 0 = Sunday
data.months(dayjs())  // 'June'
```

---

## 常见踩坑点

### 踩坑 1：不可变性导致的赋值遗漏

**严重程度：高** — 这是最常见的迁移 bug 来源。

```javascript
// ❌ 迁移前的 Moment.js 代码
const startDate = moment('2025-01-01')
const endDate = startDate.add(7, 'days')
console.log(startDate.format('YYYY-MM-DD')) // '2025-01-08' ← 已被修改
console.log(endDate.format('YYYY-MM-DD'))   // '2025-01-08' ← 同一个对象

// ❌ 直接替换为 dayjs 后（静默出错）
const startDate = dayjs('2025-01-01')
const endDate = startDate.add(7, 'days')
console.log(startDate.format('YYYY-MM-DD')) // '2025-01-01' ← 没有变化！
console.log(endDate.format('YYYY-MM-DD'))   // '2025-01-08' ← 新对象

// ✅ 正确写法
const startDate = dayjs('2025-01-01')
const endDate = startDate.add(7, 'days') // startDate 不变
```

**排查建议**：全局搜索代码中所有 `.add(`、`.subtract(`、`.set(`、`.startOf(`、`.endOf(` 调用，检查返回值是否被使用。

### 踩坑 2：`isValid()` 验证宽松度不同

**严重程度：高**

Day.js 默认的日期验证比 Moment.js 宽松得多，会导致无效日期静默通过：

```javascript
// Moment.js — 严格验证
moment('2025-02-31').isValid()  // false ← 2 月没有 31 号
moment('2025-13-01').isValid()  // false ← 没有 13 月
moment('not-a-date').isValid()  // false

// Day.js — 默认宽松（溢出进位）
dayjs('2025-02-31').isValid()   // true ← 静默进位为 2025-03-03 ！
dayjs('2025-13-01').isValid()   // true ← 静默进位为 2026-01-01 ！
dayjs('not-a-date').isValid()   // false

// ✅ Day.js 严格模式 — 需 customParseFormat 插件
dayjs('2025-02-31', 'YYYY-MM-DD', true).isValid() // false ← 正确
dayjs('2025-13-01', 'YYYY-MM-DD', true).isValid() // false ← 正确
```

**建议**：所有依赖 `isValid()` 做输入校验的地方，都加上 `customParseFormat` 插件并使用严格模式。

### 踩坑 3：忘记加载插件

**严重程度：高**

Moment.js 的功能全部内置，迁移时容易忘记 Day.js 需要显式加载插件：

```javascript
// ❌ 忘记加载 customParseFormat
dayjs('2025/01/15', 'YYYY/MM/DD').format('YYYY-MM-DD')
// → 不会按期望格式解析！第二个参数被忽略，走默认解析

// ❌ 忘记加载 timezone
dayjs.tz('2025-01-15', 'Asia/Shanghai')
// → TypeError: dayjs.tz is not a function

// ✅ 正确做法：确保在使用前加载插件
import customParseFormat from 'dayjs/plugin/customParseFormat'
dayjs.extend(customParseFormat)
dayjs('2025/01/15', 'YYYY/MM/DD').format('YYYY-MM-DD') // '2025-01-15'
```

### 踩坑 4：`moment.parseZone()` 无等效替代

**严重程度：中**

```javascript
// Moment.js — parseZone 保留输入字符串中的偏移量
moment.parseZone('2025-06-15T12:00:00+05:30').format()
// → '2025-06-15T12:00:00+05:30' ← 保留 +05:30

// Day.js — 没有直接等效方法
// 变通方案：手动提取偏移量并设置
const input = '2025-06-15T12:00:00+05:30'
dayjs(input).utcOffset('+05:30').format()
```

### 踩坑 5：`clone()` 不再需要但存在无害

**严重程度：低**

```javascript
// Moment.js — 由于可变性，clone 是必需的
const original = moment()
const copy = original.clone()
copy.add(1, 'day')
// original 不变，因为 copy 是独立的

// Day.js — 不可变设计，clone 是多余的
const original = dayjs()
const copy = original.add(1, 'day')
// original 本来就不变

// ✅ 建议：迁移时删除所有 .clone() 调用，简化代码
```

### 踩坑 6：夏令时 (DST) 回退时的歧义时间

**严重程度：中** — 仅在涉及时区操作的场景下出现。

```javascript
// 2025-11-02 01:30:00 America/New_York 这一天这个时间存在两次
// （夏令时回退时，时钟从 02:00 拨回 01:00）

// Moment-Timezone 有特定的处理方式
moment.tz('2025-11-02 01:30:00', 'America/New_York').format('Z')
// → '-04:00'（默认取第一次出现的偏移）

// Day.js 的处理可能不同，建议测试
dayjs.tz('2025-11-02 01:30:00', 'America/New_York').format('Z')
// → 需要实测确认，行为可能因 Intl 实现而异
```

**建议**：如果业务涉及夏令时回退时段的时间处理，务必编写针对 DST 转换日期的专项测试。

### 踩坑 7：Duration 的 `asDays()` 精度差异

**严重程度：低**

```javascript
// ISO 字符串含月份和周数时
const d = dayjs.duration('P2M3W4D')
d.asDays() // → 85.8333...（Day.js：月份按 365/12 计算）

const m = moment.duration('P2M3W4D')
m.asDays() // → 86（Moment.js：月份按 61 天计算）
```

### 踩坑 8：Locale 需要显式导入

**严重程度：中**

```javascript
// ❌ Moment.js 可以直接切换（locale 已内置）
moment.locale('ja') // 生效

// ❌ Day.js 未导入 locale 文件时静默回退到 English
dayjs.locale('ja')  // 如果没 import 'dayjs/locale/ja'，不会生效

// ✅ 必须先导入再使用
import 'dayjs/locale/ja'
dayjs.locale('ja')  // 生效
```

### 踩坑 9：`dayjs.isMoment()` 只识别 Dayjs 实例

**严重程度：中** — 仅在迁移过程中两个库共存时出现。

```javascript
import isMoment from 'dayjs/plugin/isMoment'
dayjs.extend(isMoment)

const d = dayjs()
const m = moment()

dayjs.isMoment(d) // true  ← 识别 Dayjs 实例
dayjs.isMoment(m) // false ← 不识别真正的 Moment 实例！
```

**建议**：在两个库共存的过渡期内，不要依赖 `dayjs.isMoment()` 做类型判断。使用 `dayjs.isDayjs()` 和 `moment.isMoment()` 分别判断。

### 踩坑 10：`localizedFormat` 插件易遗漏

**严重程度：中**

Moment.js 内置的 `L`、`LL`、`LLL`、`LLLL` 等本地化格式 token 在 Day.js 中需要单独的 `localizedFormat` 插件：

```javascript
// ❌ 忘记加载 localizedFormat
dayjs().format('LL')
// → 'LL' ← token 未被解析，直接输出原文

// ✅ 加载插件后
import localizedFormat from 'dayjs/plugin/localizedFormat'
dayjs.extend(localizedFormat)
dayjs().format('LL')
// → 'January 15, 2025'
```

---

## 推荐迁移流程

### 第一步：审计现有 Moment.js 用法

在项目中搜索以下关键词，统计使用情况：

```bash
# 搜索所有 moment 调用
grep -rn "moment(" src/
grep -rn "\.format(" src/
grep -rn "\.tz(" src/
grep -rn "\.duration(" src/
grep -rn "\.fromNow(" src/
grep -rn "\.isValid(" src/
grep -rn "\.clone(" src/
grep -rn "\.add(" src/
grep -rn "\.subtract(" src/
```

根据搜索结果，列出需要的所有插件。

### 第二步：创建集中式日期工具模块

参考下文「集中式日期工具模块」部分，创建统一的日期入口文件。

### 第三步：逐步替换

Day.js 和 Moment.js 可以共存。建议逐模块替换，每次替换后运行测试：

1. 替换不涉及**时区**和**自定义格式解析**的简单场景
2. 替换 `format()` 和**本地化**相关代码
3. 替换**时区转换**相关代码（需重点测试）
4. 替换 `duration()` 和 `fromNow()` 相关代码
5. 全局搜索并删除所有 `.clone()` 调用
6. 修复因不可变性导致的赋值遗漏

### 第四步：专项测试

重点测试以下场景：

- 所有日期格式化输出是否与迁移前一致
- 时区转换结果（尤其是 DST 转换日期）
- `isValid()` 对无效日期的拦截是否正确
- 相对时间显示（`fromNow()`）
- Duration 计算精度

### 第五步：清理

```bash
# 卸载 moment.js
npm uninstall moment moment-timezone

# 最终确认：搜索残留引用
grep -rn "moment" src/
grep -rn "from 'moment'" src/
grep -rn 'require("moment")' src/
```

---

## 集中式日期工具模块

推荐在项目中创建统一的日期工具模块，集中管理插件加载和配置：

```javascript
// src/utils/date.js

import dayjs from 'dayjs'

// 插件
import utc from 'dayjs/plugin/utc'
import timezone from 'dayjs/plugin/timezone'
import customParseFormat from 'dayjs/plugin/customParseFormat'
import advancedFormat from 'dayjs/plugin/advancedFormat'
import localizedFormat from 'dayjs/plugin/localizedFormat'
import duration from 'dayjs/plugin/duration'
import relativeTime from 'dayjs/plugin/relativeTime'
import objectSupport from 'dayjs/plugin/objectSupport'
import localeData from 'dayjs/plugin/localeData'
import updateLocale from 'dayjs/plugin/updateLocale'
import isBetween from 'dayjs/plugin/isBetween'
import isSameOrBefore from 'dayjs/plugin/isSameOrBefore'
import isSameOrAfter from 'dayjs/plugin/isSameOrAfter'
import isMoment from 'dayjs/plugin/isMoment'

// Locale（按需导入项目用到的语言）
import 'dayjs/locale/zh-cn'
import 'dayjs/locale/en'

// 按依赖顺序加载插件
dayjs.extend(utc)
dayjs.extend(timezone)
dayjs.extend(customParseFormat)

// 其余插件无顺序要求
dayjs.extend(advancedFormat)
dayjs.extend(localizedFormat)
dayjs.extend(duration)
dayjs.extend(relativeTime)
dayjs.extend(objectSupport)
dayjs.extend(localeData)
dayjs.extend(updateLocale)
dayjs.extend(isBetween)
dayjs.extend(isSameOrBefore)
dayjs.extend(isSameOrAfter)
dayjs.extend(isMoment)

// 全局配置
dayjs.locale('zh-cn')
dayjs.tz.setDefault('Asia/Shanghai') // 根据项目需要设置

export default dayjs
```

项目中所有日期操作统一从该模块导入：

```javascript
// ✅ 正确：从统一入口导入
import dayjs from '@/utils/date'

// ❌ 避免：直接从 dayjs 包导入（缺少插件配置）
import dayjs from 'dayjs'
```

---

> 📚 更多 API 详情和插件文档请访问 [day.js.org](https://day.js.org/)
