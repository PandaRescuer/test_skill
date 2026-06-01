# PDF Software Extractor

Extract software and analysis tools from PDF research papers. Reads all PDF files in a directory, identifies the software mentioned in each paper (from Methods sections, Statistical Analysis, etc.), and outputs a CSV file that can be opened directly in Excel.

## Features

- Batch scans all PDF files in a directory
- Extracts paper titles from the first page
- Identifies software from Methods/Materials sections
- Outputs CSV format (Excel-compatible)
- Handles both English and Chinese PDFs
- Falls back to PyPDF2 if the built-in PDF reader fails

## Installation

### Via .skill file
Download `pdf-software-extractor.skill` and install it in Claude Code:
```bash
claude skills install pdf-software-extractor.skill
```

### Manual installation
Copy the `pdf-software-extractor` folder to `~/.claude/skills/`

## Usage

Just ask Claude naturally:
- "帮我看下这个文件夹里的论文都用了哪些软件"
- "Extract all software tools from these PDFs"
- "汇总一下这些论文里用到的分析工具，输出CSV"

The skill will ask for:
1. Input directory (where the PDFs are)
2. Output directory (where to save the CSV, defaults to input directory)

## Output format

CSV file with columns:
| 序号 | 论文标题 | 使用的软件 |
|------|---------|-----------|
| 1 | Paper title here | SPSS 26.0, R 4.2.1, ImageJ |

## Requirements

- Python with PyPDF2 (auto-installed if needed)
- Works on Windows, macOS, and Linux
