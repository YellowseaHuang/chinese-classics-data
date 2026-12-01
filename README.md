# 中文古籍结构化数据（二十四史 / 诗经 / 唐诗 / 藏书楼 / 修撰年表）

五份可直接使用的结构化数据，来自 [流行书站 popbook.com](https://popbook.com) 的整理成果。
均为公有领域文本的**元数据**（书名、卷数、篇目、体裁、地点等），可自由使用。

## 文件

| 文件 | 内容 | 条数 |
|---|---|---|
| `ershisi.json` / `ershisi.csv` | 二十四史：书名、作者、卷数、记事范围、成书年代、在线阅读链接 | 24 |
| `shijing.json` / `shijing.csv` | 诗经：序号、部（风/雅/颂）、分组（周南等）、篇名、首句、行数、链接 | 305 |
| `tangshi.json` / `tangshi.csv` | 唐诗三百首：序号、篇名、作者、体裁、链接 | 320 |
| `cangshulou.json` / `cangshulou.csv` | 中国藏书楼名录：名称、类别（私家/四库七阁/近代）、年代、地点、主人、今存、说明 | 20 |
| `xiuzhuan.json` / `xiuzhuan.csv` | 二十四史修撰年表：书名、撰者、起止年份、官修/私修、卷数、说明、链接 | 25 |

CSV 为 UTF-8 BOM 编码，可直接用 Excel 打开。

## 字段示例

`ershisi.json`：

```json
{
  "book": "宋史",
  "author": "脱脱等",
  "volumes": 496,
  "span": "宋",
  "completed": "1345",
  "url": "https://popbook.com/mz/songshi/"
}
```

## 数据说明

- **卷数**依中华书局点校本通行说法；个别书（如《宋史》）本站整理本按页拆分，与通行本卷数略有差异。
- **成书年代**为大致系年，学界对个别书有不同表述。
- **首句**与**行数**来自本站电子本，行数依断句方式不同会有差异。

## 相关资源

- [二十四史对照表](https://popbook.com/mz/ershisi/)（网页版，含引用格式）
- [二十四史修撰年表](https://popbook.com/mz/ershisi/xiuzhuan.html)
- [诗经篇目表](https://popbook.com/mz/shijing/mulu.html)
- [唐诗体裁表](https://popbook.com/mz/tangshi/geju.html)
- [中国藏书楼名录](https://popbook.com/library/cangshulou.html)
- [二十四史全文在线阅读](https://popbook.com/mz/)

## 许可

元数据（书名、作者、卷数等事实性信息）不受著作权保护，可自由使用。
引用时欢迎注明来源：`流行书站 popbook.com`。

## 反馈

发现错误请提 Issue，或邮件 server@popbook.com。
