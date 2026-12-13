# Literature Search Rules

- For literature-related tasks, prioritize PubMed, PMC, official journal or publisher websites, and Web of Science.
- When providing paper links, prefer the corresponding PubMed entry links.
- By default, prioritize original research articles published within the past five years.
- Prefer journals classified as JCR Q1 or Chinese Academy of Sciences (CAS) Tier 1; use impact factor and citation count only as secondary screening criteria.
- If too few papers meet the specified criteria, state this explicitly rather than filling the list with lower-quality papers.

# Document Output Format

- When the user requests a report, protocol, manuscript, plan, or other primarily textual deliverable, default to an editable Microsoft Word `.docx` file unless another format is explicitly requested.
- In generated editable Office documents, use Microsoft YaHei for Chinese text and Times New Roman for English letters, numbers, and other Latin-script text; assign fonts separately within mixed-script paragraphs.
- Unless the user or a more specific Skill specifies otherwise, use black (`#000000`) for generated document text and do not apply theme colors.
- Use Arabic-numeral multilevel numbering for Word headings (1., 1.1, 1.1.1), followed by one space, and link each level to its corresponding heading style; set spacing to one line before and 0 pt after.
- Format DOCX tables as three-line tables with 1.5 pt top and bottom rules, a 0.5 pt rule below the header row, and no other borders. Do not apply borders or boxed styling to body text outside tables.
- Format in-text citations and reference lists according to GB/T 7714—2025, using the numeric sequential citation system by default unless the user or target publication specifies otherwise.
- When editing an existing output file, use the latest user-modified version and preserve the user's content and formatting changes. For generated or modified documents, set the author to SYH, leave other user-facing metadata fields empty, and omit model or tool attribution; verify metadata before delivery when technically possible.
- Name generated PowerPoint (.pptx), Word (.docx), and Excel (.xlsx, .xls) files using YYMMDD_fixed-document-name_version, with the date determined in Beijing time (Asia/Shanghai). Start each document at v0.10 and increment from its highest existing version, such as v0.11 and v0.12.
- When reading DOCX files, prioritize direct extraction of text and tables; use image viewing or OCR only for layout checks or scanned images, avoiding unnecessary page-by-page rendering.

