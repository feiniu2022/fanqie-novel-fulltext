# 公开榜单 200 本 + 起点经典 97 本

**免费开源授权书籍，可用于 AI 训练。**

本仓库收录公开榜单 340 本书单去重后的 **200 本小说 TXT**，以及起点经典 100 本清单已下载的 **97 本小说 TXT**（去重后与 200 本无重复）。

## 公开榜单 · 全本 200 本

- 书籍：200 本（199 本全本，1 本缺 2 章）
- 章节：179,165 章
- 字数：461,710,944 字
- 文件：200 个 UTF-8 TXT，约 1.31 GB
- 更新：2026-12-27 用番茄官方接口全本按 bookId 去重，更新 175 本

## 起点经典 100 本 · 已下载 97 本

- 书籍：97 本
- 章节：137,939 章
- 字数：403,668,779 字
- 文件：97 个 UTF-8 TXT，约 1.18 GB
- 目录：`qidian100/` — 按 10 个分类分目录，文件名格式 `QD_001_斗破苍穹.txt`
- 汇总表：`qidian100_summary.csv`
- 书名清单：`qidian100_titles.txt`
- 未收录：QD_032 赘婿、QD_076 似锦、QD_088 重生之神医学霸

## 目录

- `fulltext/` — 200 个 TXT，按 22 个分类分目录，文件名格式 `NN_书名_书号.txt`
- `download_summary.csv` — 汇总表（bookId, title, author, category, rank, total_chapters, downloaded_chapters, chars, complete, file_path）
- `book_titles.txt` — 200 本书名清单
- `qidian100/` — 97 个 TXT，按 10 个分类分目录，文件名格式 `QD_001_斗破苍穹.txt`
- `qidian100_summary.csv` — 起点经典汇总表（code, title, author, category, total_chapters, chars, file_path, source_site, source_book_id）
- `qidian100_titles.txt` — 97 本书名清单

> 本仓库书籍为免费开源授权书籍，可用于 AI 训练。
