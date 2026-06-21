# Open Design UI Brief: PDF2MD PLUS

## 1. Project

Name: PDF2MD PLUS  
Type: Desktop app UI/UX prototype  
Design owner: Open Design  
Core/backend owner: Hermes/PDF2MD PLUS core pipeline

## 2. Product Definition

PDF2MD PLUS converts scanned Vietnamese PDFs into hybrid DOCX/Markdown documents. It must help users control quality, not just run conversion.

Primary user goal:

```text
Chọn một PDF scan dài, chạy thử vài trang, xem OCR/layout có ổn không, xử lý toàn bộ, xem trang lỗi, xử lý lại trang lỗi, xuất DOCX/Markdown có báo cáo chất lượng.
```

## 3. Design Goals

- Make long-document conversion feel controllable.
- Make quality warnings obvious.
- Make page-level review fast.
- Make cloud AI cost/fallback transparent.
- Avoid a “black box” conversion UI.
- Use Vietnamese labels by default.

## 4. Required Screens

### Screen 1 — Start / New Job

Purpose: select PDF and choose processing mode.

Required elements:

- PDF file picker.
- Display source PDF metadata: file name, size, page count, text layer/no text layer, scan-heavy warning.
- Page range selector: all pages / custom range / sample pages.
- Mode selector:
  - Local only
  - Local + Cloud fallback
  - Cloud layout + local OCR
  - Cloud full quality
- Output selector:
  - Hybrid DOCX safe
  - Hybrid DOCX review
  - Markdown for AI
  - Split DOCX
- Primary CTA: “Chạy thử 10 trang”.
- Secondary CTA: “Tạo job nhưng chưa chạy”.

### Screen 2 — Job Dashboard

Purpose: monitor long processing job.

Required elements:

- Progress by page count.
- Current stage: render/layout/OCR/correction/export/quality.
- Status counters:
  - done
  - warning
  - failed
  - needs review
  - cloud used
- Pause/cancel/resume controls.
- Error panel.
- Link to output folder.

### Screen 3 — Page Review

Purpose: inspect one page.

Layout suggestion:

- Left: PDF page scan preview.
- Center/right: detected blocks overlay and OCR text.
- Right sidebar: page status, warnings, OCR confidence, actions.

Required actions:

- Reprocess this page.
- Reprocess with cloud.
- Mark reviewed.
- Export this page preview.

Required tabs:

- Scan
- Layout blocks
- OCR raw
- OCR corrected
- Diff
- Quality

### Screen 4 — Failed/Warning Pages

Purpose: batch review problematic pages.

Required elements:

- Filter by status:
  - OCR rỗng
  - OCR yếu
  - Layout không chắc
  - AI sửa quá nhiều
  - Export lỗi
- Table/list with page number, thumbnail, reason, action.
- Batch actions:
  - Reprocess selected locally
  - Reprocess selected with cloud
  - Ignore warning
  - Mark reviewed

### Screen 5 — Cloud Estimate Modal

Purpose: prevent surprise API usage.

Required elements:

- Number of pages/regions to send.
- Reason for cloud fallback.
- Provider/model selector placeholder.
- Estimated cost placeholder.
- Privacy warning: page images/text may be sent to cloud provider.
- Confirm/cancel.

### Screen 6 — Export Settings

Purpose: choose output.

Required elements:

- DOCX mode:
  - Hybrid Safe
  - Hybrid Review
  - Reconstructed Layout experimental
  - AI Text only
- Markdown mode.
- Split every N pages.
- Include full-page scan image toggle.
- Include cropped image blocks toggle.
- Include quality warnings toggle.
- Compression options.

### Screen 7 — Quality Report

Purpose: replace vague success message.

Required elements:

- Final status badge:
  - Đạt chất lượng
  - Hoàn thành có cảnh báo
  - Không đạt chất lượng
  - Lỗi kỹ thuật
- Summary cards:
  - total pages
  - pages exported
  - OCR empty pages
  - low confidence pages
  - pages needing review
  - cloud pages used
  - output files
- CTA:
  - Open DOCX
  - Open Markdown
  - Open output folder
  - Review warning pages
  - Reprocess failed pages

## 5. Visual Direction

Style:

- Professional desktop productivity app.
- Clear information hierarchy.
- Calm neutral palette with clear status colors.
- Dense but not cluttered.
- Optimized for Mac desktop.

Avoid:

- Marketing landing page look.
- Overly playful UI.
- Hidden advanced settings.
- Success-only green UI.

## 6. Key Components

- PDF thumbnail list.
- Large page preview with zoom/pan.
- OCR text editor/preview panel.
- Block overlay toggle.
- Status badge system.
- Quality warning card.
- Page issue table.
- Progress timeline.
- Export mode selector.
- Cloud estimate modal.

## 7. Data Contracts UI Should Expect

UI reads from job artifacts:

- `job.json`
- `pages/page_XXXX/layout.json`
- `pages/page_XXXX/ocr.json`
- `pages/page_XXXX/correction.json`
- `pages/page_XXXX/quality.json`
- `quality/summary.json`
- `exports/export_manifest.json`

## 8. Prototype Deliverable Expected From Open Design

Open Design should output:

- One cohesive desktop app prototype.
- Main workflow screens listed above.
- Component states: empty, loading, running, warning, failed, completed.
- Responsive notes for common Mac screen sizes.
- Implementation checklist for Hermes.
- Artifact path/report path.

## 9. Open Design Dispatch Recommendation

Use Open Design skill: `web-prototype` or `dashboard`.  
Preferred skill: `dashboard` because the app is a document-processing workspace with status/reporting.  
Design system: `default` / clean neutral productivity app.

Do not patch production UI directly from Open Design. Open Design should create artifact/prototype/report first. Hermes integrates only after review.

## Provenance

Formalized by Open Design from candidate b65aabd0-b020-4999-a55b-ec104735b343.
