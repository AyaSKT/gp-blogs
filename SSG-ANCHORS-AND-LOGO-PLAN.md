# gp-blogs 修复交接单｜目录与搜索锚点、校徽 SVG

2026-12-15 · 审查基线 `e9c4d220` · VitePress `2.0.0-alpha.16` · 本文档可单独交给实施 agent

> **执行目标**　修复 84 个正文或目录跳转、19 个搜索跳转，并把每页重复的校徽路径数据改成一份可缓存的彩色 SVG。文末已内嵌 103 条定位记录，无需另取审查报告。请先看仓库根目录的 [AGENTS.md](./AGENTS.md)，再按下列顺序实施。本文是方案，尚未执行这些改动。

## 交付标准

| 检查 | 审查基线 | 完成条件 |
|---|---:|---|
| 站内 HTML 片段 | 6,559 次跳转中 84 处失效，涉及 32 页 | 全站无未匹配的本地片段，原有有效跳转继续命中正确章节 |
| 本地搜索 | 3,456 个带锚点的结果中 19 处失效，涉及 11 页 | 所有索引 URL 能命中实际页面及标题。真实章节可搜，代码示例不生成虚假章节 |
| 异常公式 | CPS 有 1 个 `data-mjx-error` | 错误消失，公式后各节正常显示且可检索 |
| 校徽 | 217 个普通页面各含 3 份，404 含 1 份。约 56.16 MiB 原始 HTML | 校徽完整路径数据在 HTML、站点数据、JS 和 CSS 中均为 0 份。产物内只有一份共享彩色文件，各布局显示正常 |
| 其他资源 | 19,423 次本地文件引用未发现缺失 | 不新增缺失文件。生产构建、站内导航、无 JS 占位及深浅色外观通过检查 |

**改动边界**　只处理以上两项。保留现有 Vue 主题、React 玻璃控件、课程顺序、目录层级、公式语义、链接文案、`activeMatch` 和已有 Windows 稳定性修改。工作区可能已有未提交改动，尤其是 [config.mts](./docs/.vitepress/config.mts)，请按片段编辑，避免整文件回退或覆盖。不要直接编辑 `dist`、依赖包或生成的索引。两项应可分别审查和回滚，未经授权不推送、不部署。

## 0. 先让问题可复现

- [ ] 在仓库根目录执行 `git status --short`、`git diff -- docs/.vitepress/config.mts` 和 `npm run docs:build`。保留构建前后的差异。若已有更新，以新产物为准，附录行号只作定位。
- [ ] 建议新增 `scripts/verify-ssg-output.mjs`，提供 `--report` 只报告模式和默认严格模式。先跑旧产物确认能检出问题，最后才要求零错误。检查范围是 `docs/.vitepress/dist/`，开发模式关闭了搜索，必须核对生产预览。
- [ ] 分别记录 HTML 总字节、首页及两篇讲义的原始和 gzip 字节、搜索索引大小、已索引页面数、带锚点的记录数、构建耗时。将基线另存到 `output/`，下次构建会重建 `dist`。

**产物检查的具体做法**

1. 用 HTML 解析器逐页收集 `id`、`a[name]`、`a[href]`，另查 `link[href]`、`script[src]`、`img[src]` 和 `source[src]` 的本地文件。把当前页面的路径作为 URL 基准，处理相对路径、站点 `base`、空格、中文、查询串、`/index.html` 与省略 `.html` 的链接。跳过外站、非页面协议和空片段。对 URL 路径和片段分别解码一次，按**目标页实际 ID 精确匹配**，不要对最终 ID 再做 slug 化。记录来源页、原链接、目标页、未命中片段。解析失败也要报告。
2. 在 `dist/assets/chunks/` 按文件名模式查找所有 `@localSearchIndex*.js`，不要固定构建哈希。对本地构建生成的索引模块读取默认导出，当前版本为 JSON 字符串，解析后遍历 `Object.values(index.documentIds)`。把 URL 交给同一个检查器。找不到有效索引、检查数意外为零或真实页面覆盖明显下降时直接报错，避免通过清空索引得到零异常。
3. 校徽检查以源 SVG 中一段足够长且唯一的 `path d` 坐标为指纹，统计所有 HTML、JS、CSS 的命中次数，连同 `__VP_SITE_DATA__` 一起检查。不要仅统计 `<svg>` 标签，站内有大量正常的公式 SVG。另查校徽文件本身是否存在、可解析、被实际引用。
4. 回归检查应打印前后分母。删去三个错误目录项、恢复 CPS 标题或重建索引都会改变分母。只要数字有明显变化，就列出增删的页面与章节，确认未误伤。

## A. 修复目录与搜索锚点

### A1. 先修复吞掉后续标题的公式

- [ ] 打开 [CPS 未命名思维导图第 21–23 行](./docs/Y3S1/CPS/未命名思维导图.md#L21)。目前 `- $$` 打开了列表中的公式，结束分隔符和列表层级不一致。将该公式独立成块，前后保留空行，公式内容原样保留。

```markdown
### DSB-WC

$$
\varphi_{AM}(t) = [A + m(t)] \cos{(2 \pi f_c t)}
$$

- 信号包络 $E = A + m(t)$
```

- [ ] 验证该页 `[data-mjx-error]` 为 0，`SSB`、`VSB`、`FM 带宽`、`FM 解调`、`FM 生成` 都是正文标题。基线内存试验中，修正后标题数从 4 恢复到 18。先重建再核对这 5 条搜索记录，无需手工添加隐藏锚点。

### A2. 修正 84 个同页跳转

- [ ] 附录一列出 81 个已有候选和 3 个误收的公式项。先核对小节编号、标题和上下文，再只改相应链接目标。**正文标题、外链和其他已有效锚点保持不变**。同一行可能有多个链接，例如 `early/EP/Lecture3.md` 第 627 行。若写批处理脚本，先输出 dry run，按文件、原片段和标题三者核对，避免全库字符串替换。
- [ ] 附录记录的是构建后的片段。VitePress 会再次规范化 Markdown 链接，例如数字开头的标题会加 `_`。下面的例子已用本项目安装的 VitePress Markdown 渲染器验证，见 [CCD Review 3 第 31 行](./docs/Y3S2/CCD/Review/Review%203.md#L31)。

```diff
-  - [3-1-1 噪声、增益与 dB](#3-1-1-噪声增益与-db)
+  - [3-1-1 噪声、增益与 dB](#3-1-1-噪声、增益与-db)
```

预期最终 `href` 为 `#_3-1-1-噪声、增益与-db`，与标题 `id` 一致。特别检查中文顿号、破折号、斜杠、括号、行内代码与重名后缀。

- [ ] 对下表三处，目录已包含所属小节。确认正文确实没有独立标题后，删除误生成的**目录行**，保留正文公式和真正的父节链接。

| 文件与基线行 | 核对的所属小节 |
|---|---|
| [CCD Review 3 L44](./docs/Y3S2/CCD/Review/Review%203.md#L44) | 3-4-1 乘法关系与输出频率 |
| [CCD Review 3 L63](./docs/Y3S2/CCD/Review/Review%203.md#L63) | 3-9-1 场区、方向性与增益 |
| [EMFT Chapter 6 L51](./docs/Y3S2/EMFT/EMFT%20Chapter%206.md#L51) | 6-6-3 磁矢位的边界条件 |

- [ ] 若目录来自可重复运行的生成器，优先修复生成端并检查二次生成差异。仅在自动目录能保留现有深度、顺序、自定义文本和例外项时采用 `[[toc]]`。本次无需统一改写所有手工目录。不要通过全局修改 slug 规则或给正文增加空标签来消除报错。

### A3. 消除搜索与正文两套标题算法

入口位于 [config.mts 的 renderSearchHtml](./docs/.vitepress/config.mts#L1609) 和 [本地搜索配置](./docs/.vitepress/config.mts#L2416)。原逻辑对源码逐行匹配标题，用布尔值切换代码围栏状态，先清理标题再调用自写 `slugify`。这使展示文字的清洗规则改变了跳转目标。

| 数量 | 来源 | 修复动作 |
|---:|---|---|
| 8 | 课程 README 的 `<br>` 与 `<span>` | 保留页面原排版，搜索标题可添加显示空格，锚点取真实 ID |
| 3 | EP Lecture3 中含尖括号的行内代码 | 保留 `code_inline` 的文字，避免把 `<Label>` 等当 HTML 删除 |
| 3 | 实验室导图示例的嵌套围栏 | 忽略围栏 token 中的伪标题，保留围栏外的真实章节 |
| 5 | CPS 公式跨块 | 按 A1 修正文档后重新索引，确保真实结果仍可搜 |

**首选实现**　沿用轻量搜索输出，把 `_render` 的三个参数传给渲染函数。调用同一个 VitePress Markdown 实例的 `md.parse(src, env)`，从 `heading_open.attrGet('id')` 获取最终 ID。当前安装版的最小试验证实，解析阶段已能得到中文标点、`<br>` 和重名标题的正确 ID，包括 `-1`。实现前再用站点完整插件配置做样本测试。

- [ ] 先写小样本，覆盖 `search: false`、同名标题、数字开头、多行标题、尖括号代码、四个反引号包住三个反引号、数学块后的标题。断言来自**实际页面渲染的标题 ID**，并检查应存在的标题仍保留。
- [ ] `_render: (src, env, md) => renderSearchHtml(src, env, md)`。解析后检查 `env.frontmatter?.search === false`。按 `heading_open → inline → heading_close` 遍历分节，保留标题级别。锚点直接使用 token 的 ID，显示文本从行内子 token 提取，跳过自动附加的永久链接符号。正文可沿用现有精简策略，排除围栏、代码块及无关 HTML。不要重新计算标题序号或从清洗后的文字推出 ID。
- [ ] 保持本版本默认分节器能识别的输出形状。标题和正文做 HTML 转义，锚点也做属性转义。标题本身不能因换行破坏分节匹配。以 `level = 2` 的一节为例，预期输出如下。

```html
<h2>3-1-1 噪声、增益与 dB<a href="#_3-1-1-噪声、增益与-db" class="header-anchor"></a></h2>
<p>该节可搜索的正文</p>
```

- [ ] 如果完整插件链在解析阶段没有所需 ID，先移除自定义 `_render` 验证 VitePress 内置流程。当前版本默认执行 `await md.renderAsync(src, env)` 并处理 `search: false`。对比索引大小、内容噪声、构建时间和内存，尤其是公式密集页。若完整渲染代价明显增大，保留轻量正文提取，单独解决标题来源。避免为这 19 条记录建立硬编码映射。
- [ ] 清掉失去调用者的自定义 slug、围栏或前言解析代码。注意 `escapeHtml` 在约第 288 行还用于其他 HTML 输出，不能连带删除。保留 `provider: 'local'`、`detailedView: false` 和开发环境开关。
- [ ] 生产预览中搜索 ADC 完整课程名、EP 的 `Operands` 和 CPS 的 `SSB`，逐条点击核对地址、滚动位置及目标标题。确认导图示例里的三个伪标题不再作为该页独立结果。

## B. 外置电子科技大学校徽

### B1. 只替换数据源，保留现有图标接口

[config.mts 第 513 行](./docs/.vitepress/config.mts#L513) 将约 90 KB 的 [原始校徽](./docs/Index-assets/logos/UESTC.svg) 整份读入 `uestcIcon`，再交给 [socialLinks](./docs/.vitepress/config.mts#L2407)。桌面和中等宽度的 Vue 占位各输出一次，序列化的站点配置又包含一次。浏览器只显示一套控件也会收到三份数据。校徽包含多种蓝色和白色填充，应保留原始配色。

- [ ] 用 `git grep -in 'uestc\.svg'` 并检查可能的资源扫描逻辑。确认无其他依赖后，采用 `git mv docs/Index-assets/logos/UESTC.svg docs/public/icons/uestc.svg`。若原目录还需保留源文件，可改为构建时输出一份共享资源。禁止维护两份独立修改的校徽源文件。
- [ ] 删除读取完整 SVG 的 `fs.readFileSync(...).replace(...)` 片段，保留供其他功能使用的 `fs` 导入。将 `icon.svg` 改为只有短引用的 SVG 外壳。这样 Vue 的 `VPSocialLink` 和 React 的 `SocialIcon` 都能继续使用现有尺寸选择器。站点当前使用根路径，若已有自定义 `base`，复用现有定义，避免重复拼接。

```ts
// 与 defineConfig 里的 base 使用同一个值。仅引用本地可信静态资源。
const siteBase = '/'
const crestHref = `${siteBase}icons/uestc.svg`
const uestcIcon = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" aria-hidden="true" focusable="false"><image href="${crestHref}" width="20" height="20" preserveAspectRatio="xMidYMid meet"/></svg>`
```

在现有 `defineConfig({ ... })` 中使用 `base: siteBase`，保持 `socialLinks` 的 `icon: { svg: uestcIcon }`、`link: 'https://www.uestc.edu.cn/'` 和 `ariaLabel: '电子科技大学'` 不变。该示例假设 `siteBase` 为以斜杠开头和结尾的站内路径。若项目使用构建参数覆盖 `base`，应在可获得有效 base 的阶段解析资源地址，实测子路径后再定稿。

- [ ] 通过页面源代码确认只剩短引用。不要把路径直接设为字符串图标名，当前 React 分支会按 Iconify 图标解析。不要改成 Base64、数据 URL 或单色 mask，也不要通过隐藏 SSR 占位消除重复。
- [ ] 若 VitePress 当前版本对嵌套 `<image>` 的实际渲染不符合预期，可改用外部 `<img>` 加独立尺寸类，Vue 占位和 React 分支都要覆盖。以浏览器实际显示原色校徽为准，不能只检查请求成功。

### B2. 逐个验证展示入口

| 场景 | 检查位置 | 预期 |
|---|---|---|
| 桌面 1440px | [GlassNavBarSocialLinks.vue](./docs/.vitepress/theme/components/nav/GlassNavBarSocialLinks.vue)、[SocialLinksIsland.tsx](./docs/.vitepress/theme/react/SocialLinksIsland.tsx) | 图标在接管前后可见，GitHub 图标正常，校徽没有错色、空白或跳位 |
| 中等宽度 1024px | [GlassNavBarExtra.vue](./docs/.vitepress/theme/components/nav/GlassNavBarExtra.vue)、[NavExtraIsland.tsx](./docs/.vitepress/theme/react/NavExtraIsland.tsx) | 打开社交链接菜单后显示同一校徽，文字、键盘焦点和目标地址正确 |
| 窄屏 390px、无 JS、深浅色 | 默认移动导航、Vue 的 `VPSocialLinks`、[nav-tabs.css](./docs/.vitepress/theme/style/nav-tabs.css#L138) | 入口与基线一致。无 JS 检查首屏占位及可展开的原生菜单。保留 React 18px 和默认主题 20px 的既有尺寸 |
| 首页、嵌套讲义和 404 | HTML、网络面板及生产站点数据 | URL 始终指向同一站内资源，返回有效 SVG。没有将当前讲义目录当成图标目录，不会请求远端替代图标 |

- [ ] 单独计算移除校徽内联数据的收益。基线 218 个 HTML 共约 113.90 MiB，其中校徽占约 56.16 MiB。首页的内存占位实验为 331,492 → 60,563 字节，gzip 级别 6 为 137,614 → 14,243 字节。这是估算上界，真实结果要扣除短引用和首次下载的一份外部图标。禁止把全站原始字节节省量写成单次访问节省量。
- [ ] 如果主题接口保持原样，预期只需修改配置和静态资源。若确实改变了组件公开接口，同步更新 [CUSTOMIZATION.md](./CUSTOMIZATION.md)。

## C. 最终验证与交付

以下为实施完成后的建议命令。`verify-ssg-output.mjs` 由实施 agent 在第 0 步新建。

```sh
npm run docs:build
node scripts/verify-ssg-output.mjs
npm run test:liquid-glass
npm run docs:preview -- --host 127.0.0.1 --port 49187
```

另开终端运行已有浏览器回归。需要 Playwright 和 Chromium。若 Playwright 在项目外安装，按脚本说明指定 `PLAYWRIGHT_MODULE`。

```sh
BASE=http://127.0.0.1:49187 node --test scripts/verify-glass-stability.mjs
BASE=http://127.0.0.1:49187 node --test scripts/verify-doc-orbit-motion.mjs
git diff --check
git status --short
```

交付时给出两组独立变更说明、构建与测试结果、实际异常数及分母、首页原始及 gzip 大小、全部 HTML 大小、校徽文件字节数，以及桌面与折叠菜单的检查结果。附录中的每项应能解释为「目标已修正」「错误目录行已删除」「原有章节已恢复」或「示例不再误入索引」。如有未完成项，列出精准位置和原因。

---

## 附录使用说明

以下为基线逐项清单。每行链接指向源码，路径相对仓库根目录。行号会随修改移动，请按原片段和附近标题交叉定位。片段省略开头的 `#`。候选来自当次构建中实际存在的标题，仍需人工确认语义。附录一与附录二分别按正文引用和搜索结果计数，同一文件可同时出现在两组。

## 附录一　正文与目录 84 处

以下 84 处均为同页跳转。优先处理 CCD Review 3、DSP Chapter 6、CCD Review 4，三页合计 38 处。另有 3 条看起来是把公式行当成了目录标题，宜删除错误目录项或指向所属小节。

### Y3S2/CCD/Review/Review 3.md（21 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L31](./docs/Y3S2/CCD/Review/Review%203.md#L31) | `_3-1-1-噪声增益与-db` | `_3-1-1-噪声、增益与-db` |
| [L32](./docs/Y3S2/CCD/Review/Review%203.md#L32) | `_3-1-2-采样载波与带宽` | `_3-1-2-采样、载波与带宽` |
| [L34](./docs/Y3S2/CCD/Review/Review%203.md#L34) | `_3-2-bjtjfet-与-mosfet` | `_3-2-bjt、jfet-与-mosfet` |
| [L40](./docs/Y3S2/CCD/Review/Review%203.md#L40) | `_3-3-3-共射共集与共基增益` | `_3-3-3-共射、共集与共基增益` |
| [L41](./docs/Y3S2/CCD/Review/Review%203.md#L41) | `_3-3-4-电容负载与多级增益` | `_3-3-4-电容、负载与多级增益` |
| [L44](./docs/Y3S2/CCD/Review/Review%203.md#L44) | `frac12cosomega-1-omega-2t` | 公式行疑似被误收进目录，核对所属小节 |
| [L47](./docs/Y3S2/CCD/Review/Review%203.md#L47) | `_3-5-lc匹配与反射-lc-and-matching` | `_3-5-lc、匹配与反射-lc-and-matching` |
| [L48](./docs/Y3S2/CCD/Review/Review%203.md#L48) | `_3-5-1-lc-储能q-与谐振` | `_3-5-1-lc-储能、q-与谐振` |
| [L50](./docs/Y3S2/CCD/Review/Review%203.md#L50) | `_3-5-3-最大功率传输反射与-l-型匹配` | `_3-5-3-最大功率传输、反射与-l-型匹配` |
| [L53](./docs/Y3S2/CCD/Review/Review%203.md#L53) | `_3-6-2-lc-反馈网络hartley-与-colpitts` | `_3-6-2-lc-反馈网络、hartley-与-colpitts` |
| [L54](./docs/Y3S2/CCD/Review/Review%203.md#L54) | `_3-6-3-晶体vco-与相位噪声` | `_3-6-3-晶体、vco-与相位噪声` |
| [L56](./docs/Y3S2/CCD/Review/Review%203.md#L56) | `_3-7-1-am-信号调制度与功率` | `_3-7-1-am-信号、调制度与功率` |
| [L57](./docs/Y3S2/CCD/Review/Review%203.md#L57) | `_3-7-2-dsb-scssb-与滤波器-q` | `_3-7-2-dsb-sc、ssb-与滤波器-q` |
| [L60](./docs/Y3S2/CCD/Review/Review%203.md#L60) | `_3-8-2-边频带宽与倍频` | `_3-8-2-边频、带宽与倍频` |
| [L62](./docs/Y3S2/CCD/Review/Review%203.md#L62) | `_3-9-1-场区方向性与增益` | `_3-9-1-场区、方向性与增益` |
| [L63](./docs/Y3S2/CCD/Review/Review%203.md#L63) | `g-mathrmfrontmathrmdb` | 公式行疑似被误收进目录，核对所属小节 |
| [L66](./docs/Y3S2/CCD/Review/Review%203.md#L66) | `_3-10-1-相位检测vco-与锁定范围` | `_3-10-1-相位检测、vco-与锁定范围` |
| [L69](./docs/Y3S2/CCD/Review/Review%203.md#L69) | `_3-11-1-外差if-与镜像频率` | `_3-11-1-外差、if-与镜像频率` |
| [L71](./docs/Y3S2/CCD/Review/Review%203.md#L71) | `_3-11-3-噪声灵敏度与-friis-公式` | `_3-11-3-噪声、灵敏度与-friis-公式` |
| [L72](./docs/Y3S2/CCD/Review/Review%203.md#L72) | `_3-12-dacadc-与转换误差` | `_3-12-dac、adc-与转换误差` |
| [L74](./docs/Y3S2/CCD/Review/Review%203.md#L74) | `_3-12-2-adc-采样量化与类型` | `_3-12-2-adc-采样、量化与类型` |

### Y3S2/DSP/DSP Chapter 6.md（10 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L24](./docs/Y3S2/DSP/DSP%20Chapter%206.md#L24) | `_6-1-z-变换的定义与性质` | `_6-1-☆-z-变换的定义与性质` |
| [L25](./docs/Y3S2/DSP/DSP%20Chapter%206.md#L25) | `_6-1-1-从-dtft-到-zt` | `_6-1-1-☆-从-dtft-到-zt` |
| [L26](./docs/Y3S2/DSP/DSP%20Chapter%206.md#L26) | `_6-1-2-z-变换的基本性质` | `_6-1-2-☆-z-变换的基本性质` |
| [L27](./docs/Y3S2/DSP/DSP%20Chapter%206.md#L27) | `_6-1-3-基本序列的-z-变换` | `_6-1-3-☆-基本序列的-z-变换` |
| [L34](./docs/Y3S2/DSP/DSP%20Chapter%206.md#L34) | `_6-4-反-z-变换-inverse-z-transform-izt` | `_6-4-☆-反-z-变换-inverse-z-transform-izt` |
| [L35](./docs/Y3S2/DSP/DSP%20Chapter%206.md#L35) | `_6-4-1-留数定理及一般表达式` | `_6-4-1-☆-留数定理及一般表达式` |
| [L36](./docs/Y3S2/DSP/DSP%20Chapter%206.md#L36) | `_6-4-2-查表法求解-izt` | `_6-4-2-☆-查表法求解-izt` |
| [L37](./docs/Y3S2/DSP/DSP%20Chapter%206.md#L37) | `_6-4-3-部分分式法求解-izt` | `_6-4-3-☆-部分分式法求解-izt` |
| [L38](./docs/Y3S2/DSP/DSP%20Chapter%206.md#L38) | `_6-4-4-长除法求解-izt` | `_6-4-4-☆-长除法求解-izt` |
| [L39](./docs/Y3S2/DSP/DSP%20Chapter%206.md#L39) | `_6-5-zt-的性质` | `_6-5-☆-zt-的性质` |

### Y3S2/CCD/Review/Review 4.md（7 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L19](./docs/Y3S2/CCD/Review/Review%204.md#L19) | `_4-1-2-信号频谱与传输方式` | `_4-1-2-信号、频谱与传输方式` |
| [L21](./docs/Y3S2/CCD/Review/Review%204.md#L21) | `_4-2-1-材料掺杂与载流子` | `_4-2-1-材料、掺杂与载流子` |
| [L22](./docs/Y3S2/CCD/Review/Review%204.md#L22) | `_4-2-2-pn-结偏置与二极管模型` | `_4-2-2-pn-结、偏置与二极管模型` |
| [L27](./docs/Y3S2/CCD/Review/Review%204.md#L27) | `_4-4-混频lc匹配与振荡-rf-building-blocks` | `_4-4-混频、lc、匹配与振荡-rf-building-blocks` |
| [L29](./docs/Y3S2/CCD/Review/Review%204.md#L29) | `_4-4-2-lcq-与阻抗匹配` | `_4-4-2-lc、q-与阻抗匹配` |
| [L40](./docs/Y3S2/CCD/Review/Review%204.md#L40) | `_4-7-2-pll-状态参数与模型` | `_4-7-2-pll-状态、参数与模型` |
| [L45](./docs/Y3S2/CCD/Review/Review%204.md#L45) | `_4-9-dacadc-与转换误差-converters-and-errors` | `_4-9-dac、adc-与转换误差-converters-and-errors` |

### Y3S2/CCD/Review/Review 1.md（5 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L32](./docs/Y3S2/CCD/Review/Review%201.md#L32) | `_1-2-2-lc匹配与振荡-lc-matching-and-oscillators` | `_1-2-2-lc、匹配与振荡-lc-matching-and-oscillators` |
| [L35](./docs/Y3S2/CCD/Review/Review%201.md#L35) | `_1-2-5-plldacadc-与接收机` | `_1-2-5-pll、dac-adc-与接收机` |
| [L37](./docs/Y3S2/CCD/Review/Review%201.md#L37) | `_1-3-1-难点一先识别模型` | `_1-3-1-难点一-先识别模型` |
| [L38](./docs/Y3S2/CCD/Review/Review%201.md#L38) | `_1-3-2-难点二单位和-db` | `_1-3-2-难点二-单位和-db` |
| [L39](./docs/Y3S2/CCD/Review/Review%201.md#L39) | `_1-3-3-难点三解释题比例上升` | `_1-3-3-难点三-解释题比例上升` |

### Y3S2/EMFT/EFMT Extra 1.md（3 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L43](./docs/Y3S2/EMFT/EFMT%20Extra%201.md#L43) | `ex-1-1-麦克斯韦方程组-maxwells-equations` | `ex-1-1-麦克斯韦方程组-maxwell-s-equations` |
| [L47](./docs/Y3S2/EMFT/EFMT%20Extra%201.md#L47) | `安培环路定理-amperes-circuital-law` | `安培环路定理-ampere-s-circuital-law` |
| [L58](./docs/Y3S2/EMFT/EFMT%20Extra%201.md#L58) | `理想导体边界全反射` | `理想导体边界-全反射` |

### Y3S2/EPMF/Block 2/Lecture 7.md（3 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L28](./docs/Y3S2/EPMF/Block%202/Lecture%207.md#L28) | `_7-2-4-正交阵列示例-l934-orthogonal-array-example` | `_7-2-4-正交阵列示例-l9-3-4-orthogonal-array-example` |
| [L29](./docs/Y3S2/EPMF/Block%202/Lecture%207.md#L29) | `_7-2-5-交叉阵列-crossed-arrays-inner-outer-arrays` | `_7-2-5-交叉阵列-crossed-arrays-—-inner-outer-arrays` |
| [L31](./docs/Y3S2/EPMF/Block%202/Lecture%207.md#L31) | `_7-2-7-总结-summary-robust-design-process` | `_7-2-7-总结-summary-—-robust-design-process` |

### early/EP/Lecture3.md（3 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L234](./docs/early/EP/Lecture3.md#L234) | `bl-bx-分支链接分支交换` | `bl-bx-分支链接-分支交换` |
| [L627](./docs/early/EP/Lecture3.md#L627) | `adds-加法设置符号位` | `adds-加法-设置符号位` |
| [L627](./docs/early/EP/Lecture3.md#L627) | `subs-减法设置符号位` | `subs-减法-设置符号位` |

### Y3S1/CPS_N/Part 3/CPS Lecture 12 FM Bandwidth Analysis.md（2 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L21](./docs/Y3S1/CPS_N/Part%203/CPS%20Lecture%2012%20FM%20Bandwidth%20Analysis.md#L21) | `_12-5-宽带-fm-与-carson-法则-wideband-fm-and-carsons-rule` | `_12-5-宽带-fm-与-carson-法则-wideband-fm-and-carson-s-rule` |
| [L24](./docs/Y3S1/CPS_N/Part%203/CPS%20Lecture%2012%20FM%20Bandwidth%20Analysis.md#L24) | `_12-5-3-carson-法则-carsons-rule` | `_12-5-3-carson-法则-carson-s-rule` |

### Y3S2/EMFT/EMFT Chapter 2.md（2 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L41](./docs/Y3S2/EMFT/EMFT%20Chapter%202.md#L41) | `_2-5-4-斯托克斯公式-stokess-theorem` | `_2-5-4-斯托克斯公式-stokes-s-theorem` |
| [L48](./docs/Y3S2/EMFT/EMFT%20Chapter%202.md#L48) | `_2-8-亥姆霍兹定理-helmholtzs-theorem` | `_2-8-亥姆霍兹定理-helmholtz-s-theorem` |

### Y3S2/EMFT/EMFT Chapter 3 P I.md（2 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L36](./docs/Y3S2/EMFT/EMFT%20Chapter%203%20P%20I.md#L36) | `_3-3-库仑定律-coulombs-law` | `_3-3-库仑定律-coulomb-s-law` |
| [L39](./docs/Y3S2/EMFT/EMFT%20Chapter%203%20P%20I.md#L39) | `_3-4-高斯定理的应用-applications-of-gausss-law` | `_3-4-高斯定理的应用-applications-of-gauss-s-law` |

### Y3S2/EMFT/EMFT Chapter 5.md（2 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L35](./docs/Y3S2/EMFT/EMFT%20Chapter%205.md#L35) | `_5-2-电流密度与欧姆定律-current-density-ohms-law` | `_5-2-电流密度与欧姆定律-current-density-ohm-s-law` |
| [L43](./docs/Y3S2/EMFT/EMFT%20Chapter%205.md#L43) | `_5-5-功率损耗与焦耳定律-power-dissipation-joules-law` | `_5-5-功率损耗与焦耳定律-power-dissipation-joule-s-law` |

### Y3S2/EMFT/EMFT Chapter 6.md（2 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L33](./docs/Y3S2/EMFT/EMFT%20Chapter%206.md#L33) | `_6-1-3-安培环路定理-amperes-circuital-law` | `_6-1-3-安培环路定理-ampere-s-circuital-law` |
| [L51](./docs/Y3S2/EMFT/EMFT%20Chapter%206.md#L51) | `frac1mu-1nablatimesvec-a-1` | 公式行疑似被误收进目录，核对所属小节 |

### Y3S2/EMFT/EMFT Chapter 7.md（2 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L29](./docs/Y3S2/EMFT/EMFT%20Chapter%207.md#L29) | `_7-1-法拉第电磁感应定律-faradays-law-of-electromagnetic-induction` | `_7-1-法拉第电磁感应定律-faraday-s-law-of-electromagnetic-induction` |
| [L33](./docs/Y3S2/EMFT/EMFT%20Chapter%207.md#L33) | `_7-2-麦克斯韦方程组-maxwells-equations` | `_7-2-麦克斯韦方程组-maxwell-s-equations` |

### Y3S2/EPMF/Block 1/Lecture 1.md（2 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L24](./docs/Y3S2/EPMF/Block%201/Lecture%201.md#L24) | `_1-1-4-项目组合项目集与项目的关系-relationship-between-portfolio-program-and-project` | `_1-1-4-项目组合-项目集与项目的关系-relationship-between-portfolio-program-and-project` |
| [L25](./docs/Y3S2/EPMF/Block%201/Lecture%201.md#L25) | `_1-1-5-项目集-组合管理及运营管理-operation-management` | `_1-1-5-项目-集-组合-管理及运营管理-operation-management` |

### Y3S1/CPS_N/Part 1/CPS Lecture 1 Introduction.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L28](./docs/Y3S1/CPS_N/Part%201/CPS%20Lecture%201%20Introduction.md#L28) | `_1-6-基带载波与调制-baseband-carrier-and-modulation` | `_1-6-基带、载波与调制-baseband-carrier-and-modulation` |

### Y3S1/CPS_N/Part 4/CPS Lecture 18 Digital Modulation.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L26](./docs/Y3S1/CPS_N/Part%204/CPS%20Lecture%2018%20Digital%20Modulation.md#L26) | `_18-4-2-iq-分解-in-phase-and-quadrature-decomposition` | `_18-4-2-i-q-分解-in-phase-and-quadrature-decomposition` |

### Y3S1/CPS_N/Part 4/CPS Lecture 19 Noise in Digital Modulation.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L9](./docs/Y3S1/CPS_N/Part%204/CPS%20Lecture%2019%20Noise%20in%20Digital%20Modulation.md#L9) | `_19-1-bersnr-与-awgn-ber-snr-and-awgn` | `_19-1-ber、snr-与-awgn-ber-snr-and-awgn` |

### Y3S1/IT/IT-Lecture-10.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L34](./docs/Y3S1/IT/IT-Lecture-10.md#L34) | `_10-3-1-联合条件与互信息-joint-conditional-and-mutual-information` | `_10-3-1-联合、条件与互信息-joint-conditional-and-mutual-information` |

### Y3S1/IT/IT-Lecture-3.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L33](./docs/Y3S1/IT/IT-Lecture-3.md#L33) | `_3-3-1-非负性对称性与确定性-non-negative-symmetric-certainty` | `_3-3-1-非负性、对称性与确定性-non-negative-symmetric-certainty` |

### Y3S1/IT/IT-Lecture-6.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L28](./docs/Y3S1/IT/IT-Lecture-6.md#L28) | `_6-2-1-消息码元与信息率-message-code-element-and-rate` | `_6-2-1-消息、码元与信息率-message-code-element-and-rate` |

### Y3S1/IT/IT-Lecture-7.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L27](./docs/Y3S1/IT/IT-Lecture-7.md#L27) | `_7-1-3-先验后验与联合概率-prior-posterior-and-joint-probability` | `_7-1-3-先验、后验与联合概率-prior-posterior-and-joint-probability` |

### Y3S1/IT/IT-Lecture-9.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L25](./docs/Y3S1/IT/IT-Lecture-9.md#L25) | `_9-1-1-arqfec-与-hec` | `_9-1-1-arq、fec-与-hec` |

### Y3S2/CCD/Part 1/CCD Lecture 1 Introduction.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L23](./docs/Y3S2/CCD/Part%201/CCD%20Lecture%201%20Introduction.md#L23) | `_1-2-发射机信道与接收机-transmitter-channel-and-receiver` | `_1-2-发射机、信道与接收机-transmitter-channel-and-receiver` |

### Y3S2/CCD/Part 1/CCD Lecture 2b Semiconductors Basics.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L27](./docs/Y3S2/CCD/Part%201/CCD%20Lecture%202b%20Semiconductors%20Basics.md#L27) | `_2b-2-导体绝缘体与半导体-conductors-insulators-and-semiconductors` | `_2b-2-导体、绝缘体与半导体-conductors-insulators-and-semiconductors` |

### Y3S2/CCD/Part 1/CCD Lecture 5-6 Amplifiers.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L40](./docs/Y3S2/CCD/Part%201/CCD%20Lecture%205-6%20Amplifiers.md#L40) | `_6-3-电流增益功率增益与多级增益-current-power-and-multistage-gain` | `_6-3-电流增益、功率增益与多级增益-current-power-and-multistage-gain` |

### Y3S2/CCD/Part 2/CCD Lecture 8 LC Circuits and Matching Networks.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L35](./docs/Y3S2/CCD/Part%202/CCD%20Lecture%208%20LC%20Circuits%20and%20Matching%20Networks.md#L35) | `_8-2-3-反射系数回波损耗与失配损耗-reflection-coefficient-return-loss-and-mismatch-loss` | `_8-2-3-反射系数、回波损耗与失配损耗-reflection-coefficient-return-loss-and-mismatch-loss` |

### Y3S2/CCD/Part 3/CCD Lecture 13 Single-Sideband Communication SSB.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L31](./docs/Y3S2/CCD/Part%203/CCD%20Lecture%2013%20Single-Sideband%20Communication%20SSB.md#L31) | `_13-2-2-带宽功率与噪声-bandwidth-power-and-noise` | `_13-2-2-带宽、功率与噪声-bandwidth-power-and-noise` |

### Y3S2/CCD/Part 4/CCD Lecture 17 RF Receivers.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L56](./docs/Y3S2/CCD/Part%204/CCD%20Lecture%2017%20RF%20Receivers.md#L56) | `_17-7-噪声灵敏度与-friis-公式-noise-sensitivity-and-friis-formula` | `_17-7-噪声、灵敏度与-friis-公式-noise-sensitivity-and-friis-formula` |

### Y3S2/DSP/DSP Chapter 11.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L30](./docs/Y3S2/DSP/DSP%20Chapter%2011.md#L30) | `_11-7-matlab-中的-dftidft-matlab-dft-and-idft` | `_11-7-matlab-中的-dft-idft-matlab-dft-and-idft` |

### Y3S2/DSP/DSP Chapter 4.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L23](./docs/Y3S2/DSP/DSP%20Chapter%204.md#L23) | `_4-4-1-离散信号通过-lti-离散系统卷积和` | `_4-4-1-离散信号通过-lti-离散系统-卷积和` |

### Y3S2/DSP/DSP Chapter 5.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L29](./docs/Y3S2/DSP/DSP%20Chapter%205.md#L29) | `_5-3-4-dtft-vs-dfs-vs-dft` | `_5-3-4-dtft-v-s-dfs-v-s-dft` |

### Y3S2/EMFT/EMFT Chapter 3 P II.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L41](./docs/Y3S2/EMFT/EMFT%20Chapter%203%20P%20II.md#L41) | `_3-8-电通量密度电位移矢量与介电常数-electric-flux-density-dielectric-constant` | `_3-8-电通量密度-电位移矢量-与介电常数-electric-flux-density-dielectric-constant` |

## 附录二　搜索结果 19 处

8 条课程首页结果来自含换行标签的标题，3 条 EP 结果来自带尖括号的行内代码，3 条实验室结果来自嵌套围栏中的示例，另 5 条涉及 CPS 公式解析错误。不要为示例代码创建虚假标题。

### Y3S1/CPS/未命名思维导图.md（5 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L38](./docs/Y3S1/CPS/%E6%9C%AA%E5%91%BD%E5%90%8D%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.md#L38) | `ssb` | 修正第 21–23 行的公式，再重建索引 |
| [L69](./docs/Y3S1/CPS/%E6%9C%AA%E5%91%BD%E5%90%8D%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.md#L69) | `vsb` | 修正第 21–23 行的公式，再重建索引 |
| [L97](./docs/Y3S1/CPS/%E6%9C%AA%E5%91%BD%E5%90%8D%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.md#L97) | `fm-带宽` | 修正第 21–23 行的公式，再重建索引 |
| [L107](./docs/Y3S1/CPS/%E6%9C%AA%E5%91%BD%E5%90%8D%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.md#L107) | `fm-解调` | 修正第 21–23 行的公式，再重建索引 |
| [L129](./docs/Y3S1/CPS/%E6%9C%AA%E5%91%BD%E5%90%8D%E6%80%9D%E7%BB%B4%E5%AF%BC%E5%9B%BE.md#L129) | `fm-生成` | 修正第 21–23 行的公式，再重建索引 |

### early/EP/Lecture3.md（3 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L263](./docs/early/EP/Lecture3.md#L263) | `操作数` | `operands-操作数` |
| [L318](./docs/early/EP/Lecture3.md#L318) | `助记符-要执行的操作` | `mnemonic-助记符-要执行的操作` |
| [L871](./docs/early/EP/Lecture3.md#L871) | `标签` | `label-标签` |

### others/lab/mindmap.md（3 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L73](./docs/others/lab/mindmap.md#L73) | `一级分支` | 忽略外层代码围栏内的示例标题 |
| [L78](./docs/others/lab/mindmap.md#L78) | `另一个分支` | 忽略外层代码围栏内的示例标题 |
| [L89](./docs/others/lab/mindmap.md#L89) | `分支` | 忽略外层代码围栏内的示例标题 |

### Y3S1/IT/IT-README.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L6](./docs/Y3S1/IT/IT-README.md#L6) | `信息论基础-information-theory-uestc3021-uestchn3010` | `信息论基础information-theoryuestc3021-uestchn3010` |

### Y3S2/CCD/CCD-README.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L7](./docs/Y3S2/CCD/CCD-README.md#L7) | `通信电路设计-communication-circuit-design-uestc-3029-uestchn3004` | `通信电路设计communication-circuit-designuestc-3029-uestchn3004` |

### Y3S2/DSP/DSP-README.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L7](./docs/Y3S2/DSP/DSP-README.md#L7) | `数字信号处理-digital-signal-processing-uestc4005-uestchn4005` | `数字信号处理digital-signal-processinguestc4005-uestchn4005` |

### Y3S2/EMFT/EMFT-README.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L7](./docs/Y3S2/EMFT/EMFT-README.md#L7) | `电磁场与微波技术-electromagnetic-field-and-microwave-technology-uestc4002-uestchn4007` | `电磁场与微波技术electromagnetic-field-and-microwave-technologyuestc4002-uestchn4007` |

### Y3S2/EPMF/EPMF-README.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L7](./docs/Y3S2/EPMF/EPMF-README.md#L7) | `工程项目管理与财务-engineering-project-management-and-finance-uestc3031-uestchn3012` | `工程项目管理与财务engineering-project-management-and-financeuestc3031-uestchn3012` |

### Y4S1/ADC/ADC-README.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L6](./docs/Y4S1/ADC/ADC-README.md#L6) | `高阶数字通信-advanced-digital-communication-uestc4028-uestchn4001` | `高阶数字通信advanced-digital-communicationuestc4028-uestchn4001` |

### Y4S1/CC/CC-README.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L6](./docs/Y4S1/CC/CC-README.md#L6) | `纠错编码-correction-code-2208107021` | `纠错编码correction-code2208107021` |

### Y4S1/MC/MC-README.md（1 处）

| 源码 | 现有片段 | 实际标题 ID 或处理建议 |
|---|---|---|
| [L6](./docs/Y4S1/MC/MC-README.md#L6) | `移动通信-mobile-communication-uestc4017-uestchn4012` | `移动通信mobile-communicationuestc4017-uestchn4012` |
