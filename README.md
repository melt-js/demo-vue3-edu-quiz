# demo-vue3-edu-quiz

前端刷题站示例：把 `comps-vue3-edu` 的答题卡**按源码本地引入**（不走 HEL 远程注册），覆盖单选 / 多选 / 判断 / 简答四类题型，内置 154 道前端题，支持浏览器里导入 Excel 扩充题库。

- 题库概览：`#/`（总量、已答、正确率、知识点分布）
- 刷题：`#/practice`（题型筛选、随机、限量、题号跳转、即时判分与解析）
- 错题本：`#/wrong`（答错自动收录，重做答对自动移出；支持一屏一题的上下/左右滑动、滚轮、↑↓ 切题，也可切列表视图）
- 导入题库：`#/import`（xlsx / xls / csv，按 sheet 名识别题型，题干指纹去重）
- 本地端口：30430（见 `.env` 的 `DEV_PORT`）
- 远程组件：只有 `libs-vue3-leva` 外壳走 HEL，地址由 `REMOTE_TARGET` 在 local / sftp / github / unpkg 间切换

```bash
pnpm --filter @melt-js/demo-vue3-edu-quiz run dev
pnpm --filter @melt-js/demo-vue3-edu-quiz run build
pnpm --filter @melt-js/demo-vue3-edu-quiz run gen:bank   # 重新从 Excel 生成本地题库
```

## 组件引入方式

`@melt-js/comps-vue3-edu` 的包入口是 hel-lib-proxy 命名代理，没有 `preloadHelLibs` 时导出是 `undefined`；
所以这里直接从源码组件入口引入，见 `src/lib/cards.ts`：

```ts
import Cards from '@melt-js/comps-vue3-edu/src/components/index.ts'
```

简答题没有专用卡片，复用 `EduQuizCardShell`（`type="short"`）装文本域，保留统一的题型标签与「已答」状态。

## 题库格式

四张子表，表名含「单选 / 多选 / 判断 / 简答」即可识别；表头必须有「题干内容」：

| 列 | 说明 |
| --- | --- |
| 序号 | 可选，仅作阅读用 |
| 题干内容 | 必填 |
| 选项 A-D | 客观题使用；判断题固定「对 / 错」 |
| 正确答案 | 单选 `A`、多选 `ABD`、判断 `A`（对）/ `B`（错）、简答为参考答案文本 |
| 题目解析 / 题目难度 / 知识点 / 题库 | 可选 |

题目 id 是「题型 + 题干指纹（FNV-1a）」，同一份 Excel 导两次不会翻倍；改题干即视为新题。
`scripts/build-bank.py` 生成内置题库时用同一套指纹算法，因此内置题与导入题的去重口径一致。

## 数据落点

题库与作答进度都存在浏览器 `localStorage`（`hel-quiz-bank-v1` / `hel-quiz-answers-v1`），刷新不丢；
「恢复内置题库」只重置题库，作答记录按题目 id 保留。
