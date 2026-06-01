---
name: pdf-software-extractor
description: "Use this skill to extract software and analysis tools from PDF research papers. Triggers on: scanning PDF folders for software lists, creating CSV tables of tools per paper, comparing software across papers for literature review, identifying statistical/analysis packages in methods sections. Works for Chinese (从PDF提取软件/工具/分析软件/统计软件，汇总方法学软件) and English (extract software/tools from PDF papers, list software mentioned in research papers). Do NOT use for: PDF conversion/translation/editing, extracting non-software data (figures, emails, text), or comparing specific software tools."
---

# PDF 软件提取器

从用户指定的目录读取 PDF 格式的学术论文，提取每篇论文中使用的软件名称，并以 **CSV 格式**（可直接用 Excel 打开）输出到指定目录。

## 工作流程

### 1. 确认路径

询问用户两个路径：
- **输入目录**：存放 PDF 论文的文件夹
- **输出目录**：生成的 CSV 文件保存位置（默认与输入目录相同）

如果用户没有明确说明，主动询问。不要假设默认路径。

### 2. 扫描 PDF 文件

使用 Glob 工具列出输入目录下所有 `.pdf` 文件：

```
Glob pattern: "*.pdf", path: <输入目录>
```

### 3. 逐篇读取论文并提取标题

**先尝试**使用 Read 工具直接读取 PDF。

**如果 Read 工具失败**（报错 "pdftoppm failed" 或内容无法提取），则改用 Python + PyPDF2 提取文本：

```bash
pip install PyPDF2 -q    # 如果没有安装
```

```python
import PyPDF2
reader = PyPDF2.PdfReader("论文路径")
for page in reader.pages:
    text = page.extract_text()
    # 输出或保存 text
```

**Windows 注意事项**：打印中文 PDF 内容时可能遇到 GBK 编码错误，需设置环境变量：
```bash
PYTHONIOENCODING=utf-8 python -c "..."
```

#### 提取论文标题

读取每篇论文后，首先从**第一页（首页）** 提取论文标题。标题通常位于页面最顶部，字体最大，一般在作者列表和摘要之前。英文论文标题通常每个实词首字母大写。

将提取的标题记录下来，用于最终输出。

#### 识别软件名称

然后重点扫描以下区域：
- **Methods / Materials and Methods / 方法 / 材料与方法** 章节
- **Statistical Analysis / 统计分析** 章节
- **Acknowledgments / 致谢**（有时会提到软件）

不需要逐字精读全文，重点关注上述章节中提到的软件名称。

### 4. 识别软件名称

以下信号通常表示文中提到了软件：

- 专有名词 + 版本号，如 `SPSS 26.0`、`R 4.2.1`
- "used" / "performed with" / "analyzed using" / "采用" / "使用" 后的专有名词
- 括号中的软件引用，如 `(ImageJ, NIH, USA)`
- 统计/绘图/模拟/图像处理相关的知名工具

常见的学术软件示例：SPSS, R, SAS, Stata, MATLAB, Python, ImageJ, Fiji, GraphPad Prism, Origin, MEGA, BEAST, MrBayes, Photoshop, Illustrator, Excel, Nvivo, EndNote, Zotero, COMSOL, ANSYS, ABAQUS, etc.

对于每篇论文，去重后列出所有识别到的软件名称。如果论文没有提及任何软件（纯理论推导等），填写"无"。

### 5. 生成输出文件

使用 **CSV 格式**输出（Excel 可直接双击打开）。文件名使用 `软件使用汇总_<日期>.csv`。

**CSV 格式：**

```csv
序号,论文标题,使用的软件
1,"Convergent and lineage-specific genomic changes shape adaptations in sugar-consuming birds","SPSS 26.0, R 4.2.1, ImageJ"
2,"Genomic adaptations for tail-length evolution in arboreal snakes","MATLAB, GraphPad Prism"
3,"A purely theoretical paper",无
```

注意：
- **使用论文标题而非文件名**，标题从 PDF 首页提取
- 标题和软件列均用双引号包裹（因为内部含有逗号）
- 软件列表用 `, `（逗号+空格）连接

使用 Write 工具将 CSV 内容写入输出目录。

### 6. 完成汇报

向用户报告：
- 共处理了多少篇论文
- 其中多少篇识别到了软件
- 输出文件的完整路径
