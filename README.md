# DNA 工具集

这是一个基于ASP的DNA序列处理工具集合，提供多种DNA序列分析功能。

## 功能列表

### 1. 查找靶标序列 (tool_czbb.asp)
- 在DNA序列中查找是否存在指定的靶标序列
- 显示匹配位置和次数
- 支持FASTA格式输入

### 2. 多行序列合并 (tool_dhby.asp)
- 将多行FASTA格式的DNA序列合并为单行
- 保留序列描述信息
- 适用于整理分散的多行序列

### 3. 获取互补链 (tool_hhbl.asp)
- 计算DNA序列的互补链
- 支持5'→3'和3'→5'方向
- 显示碱基配对情况

### 4. 获取特定序列 (tool_hqxx.asp)
- 根据染色体位置获取DNA序列
- 支持扩展获取上游/下游区域
- 示例输入格式: `Chr10:628000..678650`

### 5. 高级靶标查找 (result_xzbb.asp)
- 批量查找多个靶标在多个DNA序列中的存在情况
- 提供详细的匹配统计和位置信息
- 支持结果导出

## 输入格式要求

- DNA序列输入要求FASTA格式:
```
>示例序列1
ATGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAG
>示例序列2
TTTTTTTTTTGGGGGGGGGGCCCCCCCCCCAAAAAAAAAATTTTTTTTTT
```

- 靶标序列输入示例:
```
>靶标1
CTAGCTAG
>靶标2
GGGGGGGG
```
## 输出示例

### 查找靶标结果示例
```
>示例序列1
在位置: 5,15,25 找到靶标 CTAGCTAG (共3次)
>示例序列2
在位置: 11 找到靶标 GGGGGGGG (共1次)
```

### 互补链结果示例
```
>原始序列
ATGCTAGCTAG
>互补链(5'→3')
TACGATCGATC
```

### 多行合并结果示例
- 输入：
```
>基因1
ATGC
TAGCT
AGCTA
```

- 输出：
```
>基因1
ATGCTAGCTAGCTA
```


### 获取特定序列结果示例
- 输入：
```
Chr10:628000..628050
Chr5:123456..123500
```

- 输出：
```
>Chr10:628000..628050
ATGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAG
>Chr5:123456..123500
TTTTTTTTTTGGGGGGGGGGCCCCCCCCCCAAAAAAAAAATTTTTTTTTT
```

### 高级靶标查找结果示例
- 输入DNA序列：
```
>基因1
ATGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAGCTAG
>基因2
TTTTTTTTTTGGGGGGGGGGCCCCCCCCCCAAAAAAAAAATTTTTTTTTT
```

- 输入靶标序列：
```
>靶标1
CTAGCTAG
>靶标2
GGGGGGGG
```

- 输出：
```
>基因1
匹配结果:
  靶标1: 位置5(正向),15(正向),25(正向) 共3次
  靶标2: 未找到
>基因2
匹配结果:
  靶标1: 未找到
  靶标2: 位置11(正向) 共1次
```
