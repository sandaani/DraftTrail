# DraftTrail · Offline writing history for Arabic and English

DraftTrail is a browser-based writing prototype for comparing consecutive drafts and sharing a printable revision history. It supports right-to-left Arabic and English. Writers can show a teacher or editor how a draft developed without sending every discarded paragraph.

**Version 0.1** · Rust and WebAssembly · No account or server required

This repository contains documentation and worked examples. The application and its source code are private.

## How does draft comparison work?

A writer reviewing a school library proposal might make this edit.

| Draft | Sentence |
| --- | --- |
| 2 | Our library should stay open longer. |
| 3 | Our library should stay open until six so students can study after practice. |

DraftTrail highlights the replacement of “longer” with a specific closing time and a reason. A teacher can ask what prompted the change. The comparison groups edits into one span, so separate changes can include unchanged words in between.

## How do I share a revision report?

1. Write in the editor. Save a draft manually or pause for 15 seconds after changing the text.
2. Select a saved draft to compare it with the preceding version. The current text stays in the editor.
3. Open the report and print or save as PDF. Review the current text and timeline before sharing. Turn off browser print headers and footers to avoid sharing a local file path.

The report includes the current text and revision statistics. Earlier draft bodies stay in the browser. Export a plain text copy separately to keep your work.

## Privacy and limits

- **Storage** — One document, up to 30 snapshots and 30,000 UTF-16 code units per text. Editing continues when the snapshot limit is reached, but no further snapshots are added.
- **Shared devices** — Local browser storage is unencrypted and can retain passages removed from later drafts. Clearing site data can erase history.
- **Authorship** — Timestamps and local records can change. The timeline cannot prove who wrote a text or detect AI use. A paste count records events, not their source.

## تتبّع المسودات العربية دون إنترنت

يساعد DraftTrail الكاتب على مقارنة مسودتين متتاليتين ومعرفة ما تغيّر قبل مشاركة تقرير المراجعة مع معلّم أو محرّر.

- قبل التعديل «نحتاج إلى مكتبة أكبر».
- بعد التعديل «نحتاج إلى مكتبة تتّسع لفصلين وقت المطالعة».

يستطيع المعلّم هنا أن يسأل الكاتب كيف حدّد السعة المطلوبة. يعرض التقرير النص الحالي وإحصاءات المراجعة، وتبقى المسودات السابقة محفوظة محليًا دون تشفير. لا يثبت السجل هوية الكاتب.

## Demo and acquisition

[Request a demo or ask a question](https://github.com/sandaani/DraftTrail/issues/new?title=DraftTrail%20demo%20request). Issues are public. Please omit personal details, offers and student writing.

The prototype is available for a one-time exclusive sale including private source code and build instructions. Modification, rebranding and resale rights are subject to the transfer agreement. Hosting and ongoing maintenance are excluded.
