<div align="center">

# 🧾 FinAgent AI — Hệ Thống AI Agent Tự Động Hoá Kế Toán (Việt Nam)

**Tự động hoá nghiệp vụ kế toán đầu vào/đầu ra theo chuẩn Thông tư 78/2021/TT-BTC và Thông tư 200 / 133: đọc chứng từ Hybrid XML-first + Gemini 2.5 Flash Vision, kiểm tra chống ảo giác bằng Deterministic Rule Engine, định khoản tự học, đối soát 2–3 chiều và xuất đa phần mềm ERP (MISA, Fast, Odoo).**

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)
![Standards](https://img.shields.io/badge/VN%20Standards-TT78%20%7C%20TT200%20%7C%20TT133-1E3A8A)
![Vision AI](https://img.shields.io/badge/Fallback%20VLM-Gemini%202.5%20Flash-4285F4?logo=google&logoColor=white)
![Eval](https://img.shields.io/badge/Eval%20Harness-8%2F8%20KPI%20Passed-2EA44F)

[Kiến trúc pipeline](#-kiến-trúc-xử-lý) · [Tính năng nổi bật](#-tính-năng-nổi-bật) · [Kết quả Eval 8 KPI](#-kết-quả-đánh-giá-eval-harness) · [Cài đặt & Chạy nhanh](#-cài-đặt--chạy-nhanh) · [Hướng dẫn nhập thử](./HUONG_DAN_NHAP_THU.md)

</div>

---

## ✨ Tính năng nổi bật

| Phân hệ | Mô tả chi tiết |
| :--- | :--- |
| **1. Đọc chứng từ Hybrid (XML-first)** | Parse trực tiếp `.xml` Thông tư 78 (**100% chính xác, chi phí 0đ, chạy 100% offline**): hỗ trợ đa thuế suất (`0%`, `5%`, `8%`, `10%`, `KCT`, `KKKNT`), chiết khấu thương mại, ngoại tệ & tỷ giá, hoá đơn thay thế/điều chỉnh; tự động fallback sang **PDF text (`pypdf`)** hoặc **Gemini 2.5 Flash Vision** cho ảnh chụp / PDF scan (có highlight bounding box vùng trích xuất). |
| **2. Deterministic Rule Engine** | Kiểm tra cứng bằng luật kế toán để **chống ảo giác LLM**: đối chiếu toán học từng dòng & tổng cộng, kiểm tra checksum **MST Việt Nam (Mod-11)**, tỷ giá ngoại tệ, chữ ký số `XMLDSig` và phát hiện hoá đơn trùng lặp (`DUPLICATE_INVOICE`). |
| **3. Accounting Coding Agent + Feedback Loop** | Gợi ý bút toán Nợ/Có theo **TT200 / TT133**, tự quy đổi ngoại tệ sang VNĐ và **tự học quy tắc định khoản theo từng nhà cung cấp** sau mỗi lần kế toán bấm duyệt (`Alt+A`), ghi nhận đầy đủ **Audit Trail**. |
| **4. Đối soát 2 chiều / 3 chiều** | Tự động so khớp **Hoá đơn ↔ Đơn đặt hàng (PO) ↔ Phiếu nhập kho (GRN) ↔ Sao kê ngân hàng**; phân loại rõ `MATCHED`, `MINOR_DIFF`, `FLAGGED`; có màn hình riêng quản lý nhóm hoá đơn trùng lặp và xoá an toàn qua xác nhận 2 bước. |
| **5. Vận hành thực tế (RBAC, Batch, IMAP)** | Phân quyền 3 vai trò (`Kế toán viên`, `Kế toán trưởng`, `Quản trị viên`), upload hàng loạt nhiều chứng từ và kéo tự động hoá đơn đính kèm từ hòm thư **Email IMAP**. |
| **6. Xuất đa ERP & Telemetry Live** | Xuất file chuẩn nhập khẩu cho **MISA (`.xlsx` 21 cột)**, **Fast (`.xlsx`)**, **Odoo (`.csv`)**; tích hợp bộ **Eval Harness** chấm 8 KPI nghiệm thu và dashboard telemetry trực tiếp (`GET /api/metrics`). |

---

## 🏗️ Kiến trúc xử lý

```mermaid
flowchart LR
  SRC["Nguồn chứng từ<br/>XML TT78 · PDF · Ảnh · Email IMAP"] --> EXT["Hybrid Extractor<br/>XML Parser → PDF Text → Gemini 2.5 Vision"]
  EXT --> RULE["Deterministic Rule Engine<br/>Toán học · MST Mod-11 · XMLDSig · Trùng lặp"]
  RULE --> CODE["Coding Agent (TT200/TT133)<br/>Gợi ý Nợ/Có + Quy đổi VNĐ"]
  CODE --> REC["Reconciler (2–3 chiều)<br/>HĐ ↔ PO ↔ GRN ↔ Sao kê NH"]
  REC --> UI["Duyệt & Feedback Loop<br/>Tự học theo NCC + Audit Trail"]
  UI --> ERP["Xuất ERP<br/>MISA (.xlsx) · Fast (.xlsx) · Odoo (.csv)"]
```

---

## 📊 Kết quả đánh giá (Eval Harness)

Kết quả chạy thực tế trên bộ dữ liệu chuẩn [`eval/golden_dataset.json`](./eval/golden_dataset.json) (6 kịch bản: đa thuế suất + đối soát 3 chiều, lỗi toán học, hoá đơn thay thế TT78, chiết khấu & KCT, ngoại tệ USD, sai MST & thiếu tỷ giá — lưu tại [`eval/report.json`](./eval/report.json)):

| KPI nghiệm thu | Kết quả đo | Trạng thái |
| :--- | :---: | :---: |
| Độ chính xác trường tiêu đề (`header_field_accuracy`) | **`100%`** (`1.0`) | ✅ Đạt |
| Độ chính xác từng dòng hàng (`line_item_accuracy`) | **`100%`** (`1.0`) | ✅ Đạt |
| Độ phủ phát hiện lỗi Rule Engine (`rule_engine_recall`) | **`100%`** (`1.0`) | ✅ Đạt |
| Tỷ lệ báo động giả Rule Engine (`rule_engine_false_positive_rate`) | **`0%`** (`0.0`) | ✅ Đạt |
| Độ chính xác gợi ý định khoản Top-1 (`coding_top1_accuracy`) | **`100%`** (`1.0`) | ✅ Đạt |
| Tỷ lệ sai lệch giả khi đối soát (`recon_false_positive_rate`) | **`0%`** (`0.0`) | ✅ Đạt |
| Độ trễ phân vị P95 (`p95_latency_ms`) | **`7.05 ms`** | ✅ Đạt |
| Quy đổi ngoại tệ sang VNĐ (`fx_vnd_conversion_ok`) | **`true`** | ✅ Đạt |

---

## 🚀 Cài đặt & Chạy nhanh

### Cách 1: Chạy trực tiếp bằng Python (`3.11+`)

```bash
git clone https://github.com/SynDepTrai/finagent-ai-accounting.git
cd finagent-ai-accounting
python -m venv .venv
```

- **Windows (PowerShell):**
  ```powershell
  .\.venv\Scripts\pip.exe install -r requirements.txt
  .\.venv\Scripts\uvicorn.exe app.main:app --reload --port 8000
  ```
- **macOS / Linux:**
  ```bash
  source .venv/bin/activate
  pip install -r requirements.txt
  uvicorn app.main:app --reload --port 8000
  ```

Mở trình duyệt tại **http://localhost:8000** và bấm **"Nạp dữ liệu mẫu VN"** để trải nghiệm ngay toàn bộ luồng nghiệp vụ. Xem kịch bản thử nghiệm chi tiết 6 bước trong 10 phút tại **[`HUONG_DAN_NHAP_THU.md`](./HUONG_DAN_NHAP_THU.md)**.

### Cách 2: Chạy bằng Docker

```bash
docker build -t finagent-ai .
docker run -p 8000:8000 -e GEMINI_API_KEY="your-key-if-needed" finagent-ai
```

### Bật đọc ảnh chụp / PDF scan bằng Gemini 2.5 Flash Vision *(Tuỳ chọn)*

> File `.xml` Thông tư 78 và `.pdf` có lớp text chạy **100% offline không cần API key**.

Để đọc hoá đơn chụp điện thoại hoặc PDF scan, cấu hình biến môi trường `GEMINI_API_KEY` trước khi khởi động server:

- **Windows PowerShell:** `$env:GEMINI_API_KEY="AIza..."`
- **macOS / Linux:** `export GEMINI_API_KEY="AIza..."`

---

## 📂 Cấu trúc dự án

```text
finagent-ai-accounting/
├── app/
│   ├── main.py              # FastAPI server & 25+ REST API endpoints
│   ├── xml_parser.py        # Bộ parse hoá đơn điện tử XML chuẩn Thông tư 78
│   ├── vlm_extractor.py     # Fallback PDF text & Gemini 2.5 Flash Vision
│   ├── rule_engine.py       # Kiểm tra toán học, MST Mod-11, XMLDSig, trùng lặp
│   ├── coding_agent.py      # Định khoản tự động TT200/TT133 & Feedback Loop
│   ├── reconciler.py        # Đối soát 2 chiều / 3 chiều (HĐ ↔ PO ↔ GRN ↔ Bank)
│   ├── misa_exporter.py     # Xuất chuẩn nhập khẩu MISA, Fast, Odoo
│   ├── email_ingestor.py    # Kéo hoá đơn đính kèm tự động từ Email IMAP
│   ├── auth.py              # Phân quyền RBAC (3 vai trò)
│   ├── db.py                # Lưu trữ dữ liệu & Audit Trail
│   └── schemas.py           # Pydantic models
├── static/index.html        # Giao diện web quản trị kế toán (SPA)
├── samples/                 # 3 mẫu XML TT78 demo (đa thuế suất, lỗi toán, thay thế)
├── eval/                    # Golden dataset, 6 fixtures & script chấm 8 KPI
├── tests/test_pipeline.py   # Bộ kiểm thử Unit & End-to-End
├── Dockerfile & render.yaml # Đóng gói container & triển khai Render
└── HUONG_DAN_NHAP_THU.md    # Hướng dẫn trải nghiệm 6 kịch bản nghiệp vụ
```

---

## 🔌 API chính

<details>
<summary>📡 Xem danh sách các nhóm REST API của hệ thống</summary>

| Nhóm | Endpoints |
| :--- | :--- |
| **Chứng từ & Nạp dữ liệu** | `POST /api/invoices/upload`, `POST /api/invoices/upload-batch`, `POST /api/ingest/email-sync`, `POST /api/demo/seed` |
| **Quản lý & Duyệt hoá đơn** | `GET /api/invoices`, `GET /api/invoices/{id}`, `PATCH /api/invoices/{id}`, `POST /api/invoices/{id}/approve`, `POST /api/invoices/{id}/status/{new_status}`, `GET /api/invoices/duplicates`, `DELETE /api/invoices/{id}` |
| **Đối soát 2/3 chiều** | `POST /api/reference-docs`, `GET /api/reference-docs`, `POST /api/invoices/{id}/reconcile` |
| **Xuất ERP** | `GET /api/export/misa`, `GET /api/export/fast`, `GET /api/export/odoo` |
| **Đánh giá & Giám sát** | `GET /api/health`, `GET /api/metrics`, `GET /api/eval/report`, `POST /api/eval/run`, `GET/PATCH /api/settings` |

</details>

---

## 🧪 Kiểm thử tự động & Eval

```bash
# Chạy toàn bộ Unit & End-to-End tests
pytest -v

# Chạy Eval Harness trên Golden Dataset (cập nhật eval/report.json)
python eval/run_eval.py
```
