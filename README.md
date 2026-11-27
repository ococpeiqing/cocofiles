# Hello College · Dennis 数据交付

2026-11-27 CSV 数据快照，覆盖 27 校事实库和 2 个通用事实库。

## 下载完整资料包

请打开 [Releases 下载页](https://github.com/ococpeiqing/cocofiles/releases)，下载附件中的最终交付 ZIP。

- 包内：240 个 CSV（238 份数据、文件清单、交付说明）＋1 份 TXT 导入说明。
- 文件：`Dennis_HelloCollege_最终交付包_20261127.zip`
- 大小：443,495,972 字节，约 443 MB。
- SHA256：`63b82c7a840f0cb9859b284db959796d7ca409ab08f4f9d62d6686e0c5963d9a`
- 解压后先读 `00_README_Dennis_资料与导入说明.txt`，再看 `00_文件清单.csv`。

## 导入要点

1. 总资料库与各校事实分库内容重叠，选择一套导入。
2. `知识库_App版.csv` 是合集；`facts.csv` 与 `course_catalog.csv` 是拆分导出。`facts_slim.csv` 是 facts 清空 Detail 后的轻量版，不是新增数据。不要将四份文件叠加到同一索引。
3. 学院与考试学分政策的汇总表与各校同名表选择一套；通过原事实 ID 关联主库。
4. 现有问答库覆盖 26 校，UIUC 文件是其中的单校样例。使用 qa_id 区分问答，以源记录 ID 关联事实。
5. 补充、核查、统计和测试 CSV 按用途单独处理，不要自动全部追加到正式知识库。
6. 保留学校、适用年份、来源和核实状态。打包日期不代表所有内容当天重新核验。使用标准 CSV 解析器，保留字段内逗号、换行及 Detail JSON。

App 通用卡按学校复制，Source ID 用于溯源，不能只按 Source ID 跨校去重。完整说明包含在 ZIP 内。
