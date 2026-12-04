# READNER 2027: vấn đề, luật chơi, yêu cầu và kiến trúc model

> Status: DRAFT (2026-12-04). Nguồn: trang task, paper NERdME (arXiv 2603.05750, WWW'26), repo `chenzongxiong/nerdme` (`prompt.md`, `run_ft.sh`), Zenodo record 17571420. Trang Codabench không đọc được bằng công cụ tự động hôm nay; định dạng nộp và metric lấy từ `STATUS.md` (đọc Codabench ngày 2026-12-02). Mục nào chưa kiểm chứng được ghi rõ.

## 1. Vấn đề cần giải

### Bài toán
- **Input:** file README của repo GitHub đi kèm bài báo, viết bằng markdown, có code, link, badge, BibTeX.
- **Output:** tìm mọi entity, xác định **chính xác vị trí ký tự bắt đầu và kết thúc**, rồi gán một trong 10 loại.
- **Ứng dụng:** liên kết phần mềm nghiên cứu với dataset, bài báo, license và hội nghị liên quan, phục vụ knowledge graph theo NFDI4DS Ontology.

### 10 loại entity
CONFERENCE, DATASET, EVALMETRIC, LICENSE, ONTOLOGY, PROGLANG, PROJECT, PUBLICATION, SOFTWARE, WORKSHOP.

Định nghĩa diễn giải trong `prompt.md` của repo, chưa đối chiếu với guideline gốc. Ví dụ:
- DATASET: "tập dữ liệu có cấu trúc".
- SOFTWARE: "chương trình hoặc công cụ thực hiện tác vụ cụ thể".
- WORKSHOP: "buổi học hoặc thực hành theo chủ đề".

### Đặc điểm khó
- **Lồng nhau:** ví dụ tên SOFTWARE nằm trong tiêu đề PUBLICATION.
- **Không có dấu phân cách:** entity có thể dính liền, ví dụ tên DATASET nằm trong URL. Tách theo token thông thường sẽ hỏng.
- **Mỗi entity một nhãn** theo ngữ cảnh; entity lồng nhau được gán nhãn riêng.

### Dữ liệu (NERdME)
- **Nguồn:** 200 README lấy từ Papers with Code, chọn từ hơn 2,600 repo.
  - 150 file chọn có chủ đích (mỗi loại xuất hiện ít nhất 15 file), 50 file ngẫu nhiên.
- **Quy trình gán nhãn:**
  - 3 annotator mỗi file trên INCEpTION, chuyên gia duyệt lại, khoảng 1 giờ mỗi file.
  - Chỉ giữ span có ít nhất 2 annotator đồng ý.
  - Nếu trong một câu có span cùng loại vừa được đồng ý vừa bị tranh cãi, bỏ hết span loại đó trong câu.
  - Độ đồng thuận Krippendorff's alpha = 0.70 ± 0.19.
- **Quy mô:** 10,691 span (4,328 span khác nhau).
  - SOFTWARE 4,332; DATASET 1,596; PUBLICATION 1,461; EVALMETRIC 604; ONTOLOGY 112; WORKSHOP 79.
  - 4 loại còn lại (CONFERENCE, LICENSE, PROGLANG, PROJECT) cộng lại 2,507.
- **Split theo tài liệu** 70/10/20, tức 140 / 20 / 40 README.

## 2. Luật chơi
- **Đăng ký:** CodaBench 18427. API báo tự duyệt, dù trang task ghi phải chờ duyệt.
- **Mốc:** dữ liệu phát 01/12/2026; nộp hệ thống 04/01/2027; nộp paper 11/01/2027.
- **LLM và dữ liệu ngoài:** trang task không nêu luật. Cần hỏi BTC trước khi dựa vào LLM API hoặc dữ liệu ngoài.
- **Test 2027 mới hay cũ:** trang task chỉ ghi "dùng NERdME", không nói rõ. Bản NERdME V1.1 trên Zenodo (CC BY 4.0) có **thư mục test đã gán nhãn**. Nếu trùng thì gold đã công khai: tuyệt đối không dùng để train hay tune (xem `data.md`).

## 3. Yêu cầu đầu vào, đầu ra và chấm điểm
- **Input:** WebAnno TSV 3.3 với offset UTF-16 (theo `STATUS.md`). Phải đổi sang Unicode code point; emoji làm lệch mọi offset phía sau.
- **Output:** zip chứa `predictions.json` theo dạng `documents[].id` + `entities[].start/end/label`.
  - Offset code point tính từ 0, `end` exclusive.
  - Mỗi id tài liệu xuất hiện đúng một lần; cho phép entity lồng nhau và chồng lấn.
- **Metric:**
  - Paper NERdME chấm **ở mức ký tự**, cho từng loại riêng:
    - Exact match: biên phải trùng khít.
    - Partial match: chỉ cần chồng lấn ít nhất một ký tự.
  - Theo `STATUS.md`, Codabench **xếp hạng bằng exact-match micro-F1** (gộp mọi loại); partial-match micro-F1, precision và recall chỉ báo cáo thêm.
  - Vì thứ hạng dựa trên exact match, **biên entity quyết định điểm**.

## 4. Kiến trúc model đã công bố (paper NERdME)

### a) Fine-tune encoder
- **Model:** SciBERT và RoBERTa-base.
- **Cách train:** **mỗi loại entity một model riêng** (10 model), chỉ train trên câu chứa loại đó, gán nhãn BIO.
- **Siêu tham số:** lr 5e-5, batch 16, 10 epoch.
- **Mức xử lý:** `run_ft.sh` chạy ở chế độ `--mode char` (mức ký tự). Paper lại mô tả là token classifier; chưa rõ cái nào đúng.
- Cách tách loại này xử lý được entity lồng nhau khác loại, nhưng không chia sẻ tri thức giữa các loại và tốn 10 lần chi phí.

### b) LLM zero-shot
- **Model:** Mistral-7B-Instruct-v0.3, LLaMA3.1-8B, GPT-4o-mini, DeepSeek-Chat, Gemini-2.0-Flash. Temperature 0.
- **Prompt:** yêu cầu chèn thẻ XML quanh entity ngay trong văn bản gốc, trả về markdown. Sau đó lọc theo loại.

### Kết quả (F1 tốt nhất mỗi loại, paper Table 3)
| Loại | Fine-tune exact | Fine-tune partial | LLM exact | LLM partial |
|---|---|---|---|---|
| PUBLICATION | **82.12** | 90.16 | 64.95 | 70.42 |
| PROGLANG | **79.96** | 82.72 | 31.69 | 34.41 |
| LICENSE | 78.38 | 86.62 | **86.15** | 87.34 |
| ONTOLOGY | **73.13** | 79.43 | 18.52 | 45.98 |
| SOFTWARE | **72.46** | 77.25 | 23.12 | 29.96 |
| DATASET | **63.94** | 69.94 | 45.30 | 50.98 |
| CONFERENCE | **58.38** | 82.29 | 47.63 | 77.38 |
| EVALMETRIC | **44.78** | 60.18 | 33.94 | 37.07 |
| PROJECT | 34.22 | 47.36 | **53.72** | 56.23 |
| WORKSHOP | 0.00 | 13.27 | **20.68** | 20.68 |

- RoBERTa thường hơn SciBERT (PROGLANG 79.96 so với 70.99; LICENSE 78.38 so với 51.87), nhưng RoBERTa bằng 0 ở ONTOLOGY.

## 5. Bài học rút ra
- **Lỗi chính là biên entity, không phải nhầm loại.** Khoảng cách giữa partial và exact rất lớn (CONFERENCE 82 so với 58), nên mọi cải tiến về biên đều ăn điểm trực tiếp:
  - Đặc trưng markdown (link, code, badge, heading).
  - Xử lý ở mức ký tự.
  - Hậu xử lý cắt dấu câu thừa.
- **LLM chỉ mạnh ở LICENSE, PROJECT, WORKSHOP.** Hướng hợp lý là kết hợp: encoder fine-tune làm chính, LLM hoặc gazetteer bổ sung cho loại yếu.
- **Loại hiếm gần như bằng 0:** WORKSHOP (79 span), ONTOLOGY (112). Test chỉ 40 README nên điểm dao động mạnh.
- **Hướng có tính mới so với paper:**
  - Một model thống nhất xử lý nested (layered BIO hoặc span-based) thay cho 10 model riêng.
  - Đặc trưng cấu trúc markdown.
  - Gazetteer: SPDX cho LICENSE, GitHub Linguist cho PROGLANG, danh sách venue cho CONFERENCE và WORKSHOP.
- **Phải có unit test cho bộ đổi offset** trước mọi thí nghiệm: một lỗi offset làm hỏng toàn bộ exact match.
