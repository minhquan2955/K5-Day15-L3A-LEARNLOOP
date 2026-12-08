> Đây là khung repo nộp bài. Điền mọi chỗ `____`, giữ nguyên tên các mục. **Mục 0 xoá đi sau khi tạo repo xong.**
> Giờ, mốc, luật, rubric: xem `README.md`, `02-guide.md`, `03-rubric.md` trong repo đề (bộ đề BTC phát).

# Hẹn Hà Nội — Tìm điểm và lên lộ trình Hà Nội cho người lần đầu đến

*Sản phẩm của đội **LEARNLOOP** · Track C (Du lịch)*

**Thành viên, lớp, track:** xem [TEAMS.md](TEAMS.md). **Điền TEAMS.md đúng format**: khi chấm và đánh giá, BTC quét file này để ghép điểm cho từng người.

*Lát cắt = phần nhỏ nhất làm xong được trong hackathon: một người dùng · một việc · một quyết định AI · một kết quả.*

---

## Giới thiệu Hẹn Hà Nội

**Hẹn Hà Nội** là ứng dụng du lịch dùng AI giúp người lần đầu đến Hà Nội chọn nơi nên đi và sắp lộ trình từng ngày. Người dùng chỉ cần nói số ngày, số người, sở thích và ngân sách; ứng dụng trả về lộ trình có giờ đến, số phút di chuyển, tiền vé và lý do chọn từng điểm.

**Dành cho ai:** người 20–30 tuổi lần đầu đến Hà Nội, đi tự túc 2–3 ngày, một mình hoặc cùng 1–4 bạn.

**Vấn đề:** hiện nay họ đọc review, xem video rồi tự ghép lịch; bản đồ chỉ chỉ đường từng cặp điểm, còn chatbot chung hay sai giờ mở cửa. Khảo sát 14 người cho thấy trong 11 người đã đi trong 12 tháng qua, 9 người gặp trục trặc về lộ trình, 9 người chưa chốt được lịch từng ngày và 6 người mất từ 1 giờ trở lên để chuẩn bị (`evidence/summary.md`).

### Ứng dụng làm được gì

- Hiểu sở thích nói tự nhiên, ví dụ "thích di tích với ăn uống" hay "có bé nhỏ, đừng đi bộ nhiều".
- Chọn điểm vừa với số ngày, chia theo ngày và kèm một câu lý do cho mỗi điểm.
- **Số liệu do code tính và kiểm, không để mô hình tự ghi:** giờ mở cửa, thời gian di chuyển, tiền vé và ngân sách. Lộ trình có vi phạm thì được sửa tối đa 2 vòng; vẫn không xếp được thì ứng dụng nói rõ và gợi ý cách nới (bỏ điểm nào, thêm ngày, tăng ngân sách).
- Nút **Chỉ đường** mở Google Maps; hiện dự báo thời tiết khi người dùng nói ngày đi; có chế độ "đi lại ít nhất" khi người dùng nêu chỗ ở.
- Lưu chuyến và đánh dấu **Đã xong** cho từng điểm (khi chạy kèm PostgreSQL; người dùng ẩn danh và chỉ thu dữ liệu khi đồng ý).
- Giới hạn có chủ đích: chỉ Hà Nội, không đặt vé, đặt phòng hay thanh toán, không khẳng định độ đông và không gợi ý quán ăn cụ thể.

### Kết quả

- **24/24** câu đạt trên bộ 24 câu thử của nhóm ở lượt đánh giá cuối (tăng từ 17/24 ở lượt đầu); chi tiết ở `eval/report.md`.
- Chi phí khoảng **$0,0083 (≈ 211 ₫) cho mỗi lộ trình thành công** (mô phỏng 50 phiên, model `gemini-2.5-flash`); chi tiết ở `cost/cost-estimate.md`.
- Dữ liệu điểm tham quan là **dữ liệu dựng** gồm 14 điểm Hà Nội (`data/DATA_CARD.md`); giờ mở cửa và giá vé cần kiểm lại trước khi đi.

### Công nghệ

Flutter Web (giao diện ưu tiên điện thoại) · FastAPI · Gemini API · PostgreSQL + pgvector · Docker. Cách chạy xem các mục "Chạy trong 3 phút" và "Chạy web bằng Docker" bên dưới.

---

## Nhóm làm gì, khung làm gì

| Nhóm quyết định và viết | Khung làm sẵn (không cần sửa) |
|---|---|
| Người dùng, pain, bằng chứng, impact (`evidence/`, `spec.md` §1–§2) | — |
| Hình dạng giải pháp, công cụ, prompt, luồng (`spec.md` §4, `codebase/agent.py`, `tools.py`, `ai.py`) | Ghi mọi lần gọi model / công cụ vào trace, cộng token (`codebase/tracing.py`) |
| Bộ câu thử, metric, chuẩn "đạt" (`eval/benchmark.csv`, `eval/metric_spec.yaml`, `spec.md` §7) | Kiểm đủ cột, đủ câu `kho` / `tu_choi`, đủ ≥1/3 câu từ người dùng / data thật (`run.py check`) |
| Chấm cột `pass` theo metric spec | Chạy cả bộ một lệnh, có run ID, model, token từng câu (`run.py eval`) · tính % đạt (`run.py score`) |
| Persona, số người dùng thật, giá model (`cost/personas.yaml`) | Sinh ~50 phiên, chạy thật qua bản chạy thử, tính chi phí / phiên, / task thành công, / tháng 3 kịch bản (`run.py simulate`) |

*Ví dụ track A (ví dụ cỡ, không phải lời giải):* nhóm viết công cụ `search_lesson` tra bài pre-class đã đánh mã đoạn, luồng "tra đoạn → model trả lời kèm mã đoạn, không có thì nói không có", metric "mọi khẳng định có mã đoạn đúng", persona "ôn dồn trước kiểm tra". Khung chạy 25 câu thử ra `run-1.csv`, nhóm chấm `pass`, `score` in % đạt; `simulate` chạy 50 phiên ra chi phí / task thành công cho hai model.

## Chạy trong 3 phút

Bộ khung cần **Python 3.10 trở lên** (Python 3.9 có sẵn trên macOS vẫn chạy được, chỉ in một dòng nhắc). **Không cần `pip install`.**

**Bước 1 — Mở cửa sổ lệnh ngay trong thư mục repo**

| Windows (PowerShell) | macOS |
|---|---|
| Mở thư mục repo bằng File Explorer → bấm vào thanh địa chỉ → gõ `powershell` → Enter | Mở **Terminal** (Cmd + Space, gõ "Terminal") → gõ `cd ` (có dấu cách) → kéo thả thư mục repo vào → Enter |

Gõ `dir` (Windows) hoặc `ls` (macOS / Linux): thấy `run.py` và `README.md` là đang đứng đúng chỗ.

**Bước 2 — Kiểm Python và chạy thử**

| Việc | Windows (PowerShell) | macOS / Linux |
|---|---|---|
| Kiểm Python | `python --version` (không được thì `py --version`) | `python3 --version` |
| Chạy bản chạy thử (chế độ giả, chưa gọi model) | `python run.py` | `python3 run.py` |
| Kiểm bộ câu thử | `python run.py check` | `python3 run.py check` |
| Tạo file `.env` để nối model | `copy .env.example .env` | `cp .env.example .env` |

- Windows: gõ `python` mà mở Microsoft Store hoặc báo không có lệnh → dùng `py`. Chưa có Python: cài từ python.org, **tick "Add python.exe to PATH"**, mở lại PowerShell.
- macOS: báo `command not found: python` là bình thường → dùng `python3`.
- `python run.py` in ra "[câu trả lời giả — chưa nối model] …" là khung chạy đúng. Nối model thật: [docs/connect-model.md](docs/connect-model.md).

Trong README này lệnh viết là `python …`; máy nhóm cần `python3` hay `py` thì gõ thay.

## Chạy web bằng Docker

Bật Docker Desktop hoặc Docker Engine với Docker Compose 2.24 trở lên. Từ thư mục gốc của repo, chạy:

```sh
docker compose up --build -d --wait
```

Mở [LEARNLOOP trên cổng 8080](http://127.0.0.1:8080). Có thể đặt `LEARNLOOP_PORT` trong `.env` để đổi cổng nếu cổng 8080 đang bận.

Container phục vụ API và bản Flutter Web đã build trong `server/static/`. Khi sửa giao diện hoặc muốn đổi chế độ chat, làm theo [hướng dẫn build Flutter Web](app/README.md) rồi chạy lại lệnh trên.

Giao diện mặc định dùng chat mẫu. Để dùng Gemini, build giao diện ở chế độ gọi FastAPI, chép `.env.example` thành `.env` nếu chưa có, điền cấu hình rồi chạy lại lệnh trên. Compose đọc `.env` khi tạo container, file này nằm ngoài image.

Xem log bằng `docker compose logs -f`. Dừng bằng `docker compose down`.

Để khởi tạo PostgreSQL và danh mục địa điểm mẫu, xem [schema và hướng dẫn chạy PostgreSQL](db/README.md).

## Lệnh

| Lệnh | Làm gì |
|---|---|
| `python run.py` | Chạy bản chạy thử (gõ đầu vào, nhận kết quả, kèm số lần gọi model / token) |
| `python run.py check` | Kiểm `eval/benchmark.csv` (6 cột, số câu, `kho` / `tu_choi`, mã `source`, ô trống, dòng mẫu) `eval/metric_spec.yaml` (≥3 metric điền đủ) và `TEAMS.md` (đúng format để BTC quét). Chỉ cảnh báo, không sửa file |
| `python run.py eval --try` | **Thử nối model:** chạy 3 câu đầu (`--try 5` = 5 câu) → `eval/run-try.csv`. Thấy "Nối model được" là xong. Không tính là một lượt |
| `python run.py eval` | Chạy cả bộ qua `codebase/agent.py` → `eval/run-1.csv` (lần sau `run-2.csv`…) + `traces/run-1.jsonl`. Mỗi dòng có run ID, model, số lần gọi model / công cụ, token. Model còn giả → chỉ ghi `run-mock.csv`; mọi câu lỗi → `run-error.csv`; Ctrl+C → `run-stopped.csv` — đều **không** được đánh số |
| `python run.py eval --fake` | Thử riêng bộ chạy, không gọi agent → `eval/run-fake.csv` |
| `python run.py score eval/run-1.csv` | Sau khi điền cột `pass` (1 / 0): in % đạt tổng và theo `type`. Còn ô trống → "CHƯA CHẤM XONG", không in % |
| `python run.py simulate --try` | Thử mô phỏng chi phí 10 phiên (làm trước CP3) → `cost/simulate-try.csv` |
| `python run.py simulate` | Mô phỏng chi phí khi dùng thật theo `cost/personas.yaml` (≥50 phiên) → `cost/simulate-N.csv` + `cost/simulate-N-summary.md` |
| `python run.py simulate --rate-from eval/run-2.csv` | Như trên, lấy tỉ lệ đạt từ đúng lượt chỉ định. Không ghi thì khung lấy lượt `run-N` mới nhất đã chấm, cùng model, và ghi rõ đã lấy lượt nào trong bản tóm tắt |

Gói miễn phí báo hết lượt: thêm `--wait 4` sau `eval` hoặc `simulate` (nghỉ 4 giây giữa hai lượt gọi). Sửa CSV bằng Excel: *File → Save As → CSV UTF-8*; Google Sheets: *Tệp → Tải xuống → CSV*.

**Lượt có lỗi kỹ thuật** (cột `error` có chữ): không sửa tay file đó, chạy lại thành lượt mới và ghi vào bảng các lượt ở `eval/README.md`. Không xoá file lượt nào.

Nhóm dùng stack khác (Node, Streamlit, notebook…): sửa hàm `run_app()` trong `run.py` để `python run.py` vẫn chạy được bản chạy thử, và giữ `answer()` trong `codebase/agent.py` để `eval`, `simulate` chạy được.

## Bản chạy thử — viết ở đâu

| File | Viết gì | Bước guide |
|---|---|---|
| `codebase/agent.py` | `answer(text)` — luồng chính, đúng hình dạng ở `spec.md` §4. Khung có sẵn một workflow 2 bước *ví dụ* | 3.2 |
| `codebase/tools.py` | Công cụ của bài toán, mỗi công cụ một hàm có `@tool` | 2.2, 3.2 |
| `codebase/ai.py` | `call_model(system, user)` — chỗ duy nhất gọi model. Chưa điền `.env` thì chạy **chế độ giả** | 3.3 |

- **Trước CP2:** để chế độ giả, công cụ trả dữ liệu giả — `python run.py` đi hết luồng là đủ.
- **Trước CP3:** nối model thật theo [docs/connect-model.md](docs/connect-model.md), `eval --try` thấy token > 0 rồi mới `eval`.
- Bộ chạy gửi **nguyên ô `input`** của câu thử vào `answer(text)`. Dữ liệu nền (bài học, thông báo, lịch…) để trong `data/`, đọc qua công cụ.

## Phần nào thật, phần nào giả

| Thành phần | Thật / Giả | Ghi chú |
|---|---|---|
| Lời gọi AI ở quyết định trung tâm | **Thật** (đã nối từ CP3) | Model: `gemini-2.5-flash` (Gemini API qua `urllib` trong `codebase/ai.py`) |
| 3 công cụ tính toán (`tim_diem`, `thoi_gian_di`, `kiem_lich_trinh`) | **Thật** (chỉ đọc) | Đọc và tính trực tiếp trên `data/hanoi_poi.json` |
| Dữ liệu điểm tham quan (`data/hanoi_poi.json`) | **Giả** (`synthetic`) | 14 điểm Hà Nội dựng sẵn cho bản chạy thử (`data/DATA_CARD.md`) |
| Dự báo thời tiết (`thoi_tiet`) | **Thật** (chỉ đọc API Open-Meteo) | Chỉ khi người dùng nói ngày đi, trong 16 ngày tới; dữ liệu CC BY 4.0 — Weather data by Open-Meteo.com |
| Chỉ đường | **Thật** (link Google Maps URLs, không cần key) | Mỗi điểm và mỗi ngày trong `itinerary`; app mở Google Maps |
| Chế độ "đi lại ít nhất" (`toi_uu_lo_trinh`, `tim_noi_o`) | **Thật** (code tính; chỗ ở tra Nominatim / OpenStreetMap) | Bật khi người dùng nói "đỡ đi lòng vòng" / nêu chỗ ở; thời gian đi vẫn theo công thức trong `data/DATA_CARD.md` |
| Lưu chuyến, check-in, thu thập cách dùng (P0) | **Thật** khi chạy kèm PostgreSQL (`docker compose --profile database up`) | Người dùng ẩn danh, chỉ thu khi đồng ý; không có DB thì chỉ lưu trong phiên. Chi tiết `db/README.md` |
| Đăng nhập tài khoản / Google | **Chưa làm** | P1: cần OAuth Client ID của nhóm; hiện dùng mã ẩn danh theo máy |
| Đặt vé, đặt phòng, thanh toán | **Không làm** | Ngoài phạm vi; người dùng tự thực hiện |

## Dùng AI vào việc gì

2–3 dòng (bắt buộc): nhóm dùng công cụ AI nào để làm gì, người kiểm lại phần nào. Chi tiết: [docs/ai-usage.md](docs/ai-usage.md). Coding agent đọc [AGENTS.md](AGENTS.md).

Nhóm dùng trợ lý coding AI hỗ trợ dựng khung code `codebase/tools.py`, `codebase/agent.py`, rà câu hỏi phỏng vấn/khảo sát tránh câu dẫn dắt và hoàn thiện hồ sơ CP2. Thành viên nhóm tự viết dữ liệu, bộ câu thử, tiêu chí chấm và kiểm lại toàn bộ code, tài liệu trước khi commit.

## File mẫu — điền ở bước nào

| File | Điền ở bước guide | Mốc |
|---|---|---|
| `TEAMS.md` | 1.0 | CP1 · **đúng format**, BTC quét khi chấm |
| `canvas.md` | 1.4 | CP1, cập nhật CP2 |
| `evidence/hypothesis.md` | 1.1 | trước khi tìm bằng chứng |
| `evidence/data-mining.md` · `evidence/interviews/TEMPLATE.md` → `P1.md`… · `evidence/survey/TEMPLATE.md` | 1.2 | bắt đầu sau Zoom, xong CP3 |
| `evidence/summary.md` | 1.2 | CP3 |
| `spec.md` | §0–§2: 1.1–1.3 · §3–§5: 2.1–2.3 · §7: 2.4 · §8: 4.2 · §10: suốt | §7 chốt CP2 · §0–§7 CP3 · đủ CP4 |
| `data/DATA_CARD.md` | 2.4 | bản đầu CP2 |
| `eval/benchmark.csv` · `eval/metric_spec.yaml` | 2.4 | ≥10 câu + metric chốt CP2 · 20–30 câu CP3 |
| `codebase/` | 3.2, 3.3 | khung CP2 · AI thật CP3 |
| `eval/report.md` · `eval/README.md` | 4.1 (README mục 1–4 từ 2.4) | CP4 |
| `cost/personas.yaml` · `cost/cost-estimate.md` | 4.2 | thử 10 phiên CP3 · đủ CP4 |
| `validation/log.md` *(bonus)* | 4.3 | CP4 |
| `slides/outline.md` → `demo-slides.pdf` | 5.1 | CP4 |
| `reflection/TEMPLATE.md` → `reflection/<ten>.md` | 5.3 | 23:59 Thứ Bảy 28/11 |
| `AGENTS.md` · `docs/ai-usage.md` | khi dùng coding agent / AI | suốt |

## Bảy hạng mục bắt buộc — nằm ở file nào

| # | Hạng mục | File |
|---|---|---|
| 1 | Bằng chứng pain | `evidence/` (tổng hợp ở `evidence/summary.md`) |
| 2 | Impact có số | `spec.md` §2 |
| 3 | Thiết kế giải pháp | `spec.md` §4 |
| 4 | Bản chạy thử làm trọn lát cắt | `codebase/` · lệnh ở mục "Lệnh" |
| 5 | Định nghĩa "tốt" + bộ câu thử | `data/DATA_CARD.md` · `eval/` |
| 6 | Mô phỏng chi phí khi dùng thật | `cost/` |
| 7 | Slide + demo + video dự phòng | `demo-slides.pdf` ở thư mục gốc · link video: ____ |
| + | *Bonus:* người dùng thử | `validation/log.md` |
