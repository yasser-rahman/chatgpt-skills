# ChatGPT Skills

A collection of ChatGPT skills for data analytics, by Yasser. The Claude versions are in [claude-skills](https://github.com/yasser-rahman/claude-skills).

## Skills

| Skill | What it does | Output |
|---|---|---|
| [data-catalog](data-catalog/) | Builds a data catalog from an Excel, CSV or TXT file, with a description, quality statistics and a role (Measure or Dimension) for every column | Excel workbook |
| [metadata-generation](metadata-generation/) | Profiles a dataset and classifies each column as Measure, Dimension, ID or Flag, with a confidence level | Structured report, with optional CSV or Excel export |

**Which one to use:** choose `data-catalog` for a workbook to share or maintain, and `metadata-generation` for a written analysis of a dataset, including recommendations.

## Install

### ChatGPT

Skills are available on eligible ChatGPT plans, subject to workspace settings. See [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills).

1. Download this repository and zip the folder of the skill you want, such as `data-catalog`.
2. In ChatGPT, open **Plugins** in the sidebar and select the **Skills** tab.
3. Select **Add**, then **Upload from your computer**, and choose the zip file.

### Codex

```bash
git clone https://github.com/yasser-rahman/chatgpt-skills.git
mkdir -p ~/.agents/skills
cp -r chatgpt-skills/data-catalog ~/.agents/skills/
```

## Use

Attach a data file and ask, for example:

- "Create a data catalog for this file"
- "Which columns are measures and which are dimensions?"
- "Generate metadata for this dataset"

## Requirements

- `data-catalog`: Python 3.8+ with `openpyxl`, plus `xlrd` for old `.xls` files
- `metadata-generation`: Python with `pandas`

## License

Released under the [MIT License](LICENSE).
