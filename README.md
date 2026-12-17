# LabelCheck · 标注抽检看板

An offline dashboard for annotation quality checks. Open **LabelCheck.html** in a browser, paste three columns (worker ID, inspected items, failed items), and export the per-worker results as CSV. No installation or server required.

## 快速试用

1. 从仓库的 **Code → Download ZIP** 下载并解压，双击 [LabelCheck.html](./LabelCheck.html)。
2. 页面自动加载模拟数据。点击「清空」，从 Excel 复制下列三列，不含表头。也可以直接复制下方四行。
3. 设置合格率目标，点击「计算结果」。需要保存时，点击「导出汇总 CSV」。

```text
A01,100,3
B02,80,8
A01,50,3
C03,20,1
```

按 95% 目标，250 件中有 15 件不合格，整体合格率为 **94%**。A01 两批合并为 150 件，合格率 96%。B02 有 72 件合格，需再有 4 件修正并通过复核才能达到 76/80。C03 恰好达标。

## 统计口径

- 每行依次为人员代号、抽检数、不合格数。抽检数为正整数，不合格数为 0 到抽检数之间的整数。每件最多计一次不合格。
- 整体合格率按总件数计算。同一代号的批次自动合并，重复粘贴会重复计数。
- 达标还需修正数按抽检总数保持不变计算。结果只描述抽检样本，比较时请结合样本量和任务难度。

## 数据与反馈

页面在浏览器本地计算，不上传输入内容。请使用脱敏代号，妥善保管导出的 CSV。反馈问题时请在 Issues 中提供模拟输入、预期结果和实际结果，避免上传真实业务数据。

## License

[MIT](./LICENSE)
