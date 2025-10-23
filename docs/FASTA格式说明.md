## FASTA格式说明

FASTA是一种简单的文本格式，用于存储核苷酸序列或氨基酸序列。其基本规则如下：

1. **描述行**：
   - 以`>`符号开头，后跟序列标识符和描述信息（可选）
   - 示例：`>gene1 人类血红蛋白α链`

2. **序列数据**：
   - 描述行之后的一行或多行是序列本身
   - 可以包含以下字符：
     - DNA: A,T,C,G (不区分大小写)
     - 蛋白质: 20种标准氨基酸字母
     - 特殊字符: N(未知碱基), -(间隔符), *(终止符)

3. **格式要求**：
   - 每个序列必须有且只有一个描述行
   - 序列可以跨越多行，工具会自动合并
   - 允许空行，但会被忽略
   - 序列中不应包含数字或空格

### 有效FASTA示例：
```
>gene1 示例基因1
ATGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAG
>gene2 示例基因2
TTTTTTTTTTGGGGGGGGGGCCCCCCCCCCAAAAAAAAAATTTTTTTTTT
```

### 无效FASTA示例：
```
>gene1 示例基因1
ATGCTAGCT 123 AGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAG
(错误原因：包含数字)

>gene2
TTT TTT TTT TGG GGG GGG GGC CCC CCC CCA AAA AAA AAT TTT TTT TTT
(错误原因：包含空格)
```

[... 保留现有其他内容 ...]
```

添加的内容包括：
1. FASTA格式的基本结构说明
2. 有效的字符集说明
3. 格式要求的具体规则
4. 正确和错误的示例对比
5. 与现有内容保持一致的格式风格

这段补充可以帮助用户更好地理解如何准备输入数据，避免常见错误。