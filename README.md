# download-paper-collection

<!-- techdou-show:begin -->

[English](README.en.md)

![Download Paper Collection 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

从 Excel 文献清单批量下载、校验和归档论文 PDF。先识别工作表与列，再按公开来源或已授权的机构访问渠道处理，并列出失败原因和待人工补齐的记录。

## 它能做什么

- 读取 `.xlsx` 或 `.xlsm` 中的标题、DOI、来源链接及其他字段，识别表头和包含论文的工作表。映射不明确时先校对工作簿结构。
- 原工作簿保持原样。下载结果按 `<worksheet>/<journal-or-conference>/<paper title>.pdf` 归档，支持续跑。
- 核对 PDF 文件头、结束标记、大小、页数以及标题和 DOI（有 DOI 时）。生成结构识别报告、下载清单、运行日志和下载报告，保存文件的 SHA-256。下载结果可独立复核。

## 快速开始

### 安装

该技能可由支持 Agent Skills 的宿主加载，入口见 [SKILL.md](SKILL.md)。基础流程需要 Python 3.10+、可写的本地目录，下载时需要网络。依赖包含 `openpyxl>=3.1` 和 `PyYAML>=6`。深入校验需要 Poppler 的 `pdfinfo` 与 `pdftotext`。

~~~bash
pip install -r requirements.txt
~~~

机构代理的浏览器流程还需要 Node.js 18+、已连接浏览器扩展的 Kimi WebBridge。WebBridge 默认位于 `127.0.0.1:10086`。原项目提供的可选 Windows 安装命令会下载并执行安装脚本，在获准安装后按需执行。

~~~powershell
irm https://cdn.kimi.com/webbridge/install.ps1 | iex
~~~

### 基本用法

在仓库根目录执行。示例输入为 `papers.xlsx`，输出为 `./collection`。

~~~bash
python scripts/download_papers.py --input papers.xlsx --inspect-only
python scripts/download_papers.py --input papers.xlsx --output ./collection --resume
~~~

先看识别报告。工作表或列有歧义时，按[字段映射示例](references/schema-config.example.json)准备配置，再用 `--schema-config` 指定。`--resume` 可复用有效结果。`--force` 会尝试重新下载，下载失败时应保留原有的有效 PDF。

## 下载路径

1. 先尝试开放获取的正式论文来源。
2. 需要订阅且用户具备机构访问权时，使用获授权的 EZproxy、CARSI 或所在机构提供的访问渠道。浏览器流程由已登录的 WebBridge 会话处理。
3. 遇到 CAPTCHA、Cloudflare、Arkose、单点登录或验证码时，停止对该页面的自动化，交由用户在浏览器中处理，再校验人工下载的文件。其他合法来源或记录可以继续。
4. 没有可用的合法全文时，记录为 `manual_needed`。

机构代理批量示例，需先准备 `ieee_queue.json` 和已有授权的浏览器会话：

~~~bash
node scripts/institutional_proxy_batch.mjs --queue ieee_queue.json --session paper-ieee
~~~

## 安全边界

只使用用户已获授权的访问渠道，串行访问同一站点，论文之间间隔 8–15 秒。禁止规避安全挑战、伪造浏览器指纹或轮换代理。会话由用户所在环境提供，代理流程不得读取、导出或展示密码、Cookie、会话令牌或 Authorization 请求头。

直接下载脚本可接收获授权的自定义请求头 `--header`，也支持 `--cookie` 和 `--cookie-file` 供用户配置。仅通过私下配置传入有权使用的值，避免写入 README、命令示例、清单和日志。校验时拒绝将登录页、错误页或补充材料当作论文正文。

## 支持的来源

| 来源 | 路径与边界 |
|---|---|
| arXiv、CVF（CVPR / ICCV / WACV）、NeurIPS、AAAI（OJS）、PMLR（ICML）、ESSD（Copernicus） | 优先尝试公开 PDF。 |
| MDPI | 公开 PDF，遇到挑战时转人工。 |
| IEEE Xplore、ACM DL | 在已授权的机构代理会话中处理。 |
| ScienceDirect（Elsevier）、Wiley | 机构代理受会话和站点限制，可能需要人工下载。 |

## 校验

有单篇 PDF 时可核对标题和 DOI。整个集合可另行检查清单、路径、文件大小和散列。将示例中的论文标题和 DOI 替换成目标论文信息。

~~~bash
python scripts/validate_pdf_deep.py --pdf paper.pdf --title "[EN] Some Title" --doi "10.xxx/yyy"
python scripts/validate_collection.py --collection ./collection --strict
~~~

技能结构、流程与挑战检测自测：

~~~bash
python scripts/validate_skill.py .
python scripts/smoke_test.py --verbose
node scripts/lib/challenge_detect.mjs --test
~~~

## 文档

- [技能入口与完整工作流](SKILL.md)
- [工作簿结构识别](references/workbook-schema.md)
- [字段映射示例](references/schema-config.example.json)
- [来源排序与重试](references/source-resolution.md)
- [Agent 路由](references/agent-routing.md)
- [机构代理说明](references/institutional-proxy.md)
- [出版平台 PDF 路径](references/publisher-pdf-endpoints.md)
- [浏览器下载与人工接手](references/browser-download-playbook.md)
- [变更记录](CHANGELOG.md)

## 许可证

[MIT](LICENSE)。
