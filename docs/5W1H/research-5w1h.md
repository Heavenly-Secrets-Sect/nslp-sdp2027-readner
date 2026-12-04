# Research draft (5W1H): READNER 2027

> Status: DRAFT for review (2026-12-04, updated with priorities and data check). Framework 5W1H: What, Why, Who, When, Where, How. Data availability: see `data.md` in this folder. Based on the task page, `STATUS.md` and `RESEARCH.md`. No code or experiment exists yet in this repo. Prior-work facts come from `RESEARCH.md` and are not re-verified here.

## Ưu tiên vấn đề (P0 = phải xử lý ngay, P1 = quyết định chất lượng, P2 = nếu còn thời gian)
| Mức | Vấn đề | Vì sao | Hành động |
|---|---|---|---|
| P0 | **NERdME V1.1 công khai trên Zenodo có thư mục `test` đã gán nhãn** (cùng kích thước split 140/20/40) | Nếu trùng test READNER thì gold đã lộ; dùng nhầm là vi phạm và làm hỏng kết quả | Không dùng nhãn test NERdME; so id file (không xem nhãn); hỏi BTC test 2027 có mới không |
| P0 | Đổi offset UTF-16 sang code point | Lỗi offset làm hỏng exact match toàn bộ | Viết bộ chuyển đổi có unit test trước tiên |
| P0 | Đăng ký CodaBench 18427 | Trang tự mâu thuẫn; API báo tự duyệt (`registration_auto_approve = True`) | Đăng ký ngay và tải 3 ZIP |
| P1 | Chưa có baseline | Cần mốc so sánh với paper NERdME | Token classifier có nested + CV nhóm theo README |
| P1 | Loại yếu: Workshop (0.0), Project (34.2), EvalMetric (44.8) | Nơi có nhiều điểm để cải thiện nhất | Gazetteer, đặc trưng markdown |
| P2 | Luật về LLM và dữ liệu ngoài chưa nêu | Có thể ảnh hưởng hướng LoRA 7B | Hỏi BTC; làm hướng encoder trước |
| P2 | Test chỉ 40 README | Phương sai lớn | Báo cáo CV nhiều seed, ghi trong Limitations |

## WHAT: bài toán
- **Task:** nhận diện entity (vị trí và loại) trong file README của GitHub. 10 loại theo NFDI4DS Ontology: Conference, Dataset, Evaluation Metric, License, Ontology, Programming Language, Project, Publication, Software, Workshop.
- Cho phép entity chồng lấn và lồng nhau (ví dụ tên dataset nằm trong một URL).
- **Metric:** exact-match micro-F1 để xếp hạng; partial-match micro-F1 (BIO mức ký tự), precision và recall được báo cáo thêm.
- **Dữ liệu (NERdME):** 140 README train, 20 validation (có nhãn + bản không nhãn), 40 test không nhãn. Định dạng WebAnno TSV 3.3 với offset UTF-16, cần đổi sang Unicode code point (emoji làm lệch offset phía sau).
- **Nộp:** file zip chứa `predictions.json` (`documents[].id`, `entities[].start/end/label`; offset code point tính từ 0, end exclusive; mỗi id tài liệu xuất hiện đúng một lần).

### Câu hỏi nghiên cứu
- **RQ1:** Một mô hình thống nhất xử lý nested NER (layered BIO hoặc span-based) có hơn cách của paper gốc (mỗi loại một mô hình riêng) không?
- **RQ2:** Đặc trưng cấu trúc markdown (code block, link text, URL, badge, heading) có giúp xác định ranh giới entity, vốn là nguồn lỗi chính không?
- **RQ3:** Gazetteer (SPDX license, danh sách ngôn ngữ lập trình, danh sách venue) và LLM verifier có cải thiện các loại yếu (Project, EvalMetric, Workshop) không?

## WHY: tại sao đáng làm
- Baseline của paper NERdME còn yếu ở nhiều loại (exact F1): Workshop 0.0, Project 34.2, EvalMetric 44.8, Dataset 63.9. Có nhiều chỗ để cải thiện.
- README là văn bản bán cấu trúc (markdown, code, link, badge), khác văn bản khoa học thông thường: đặc trưng cấu trúc có thể là đóng góp riêng.
- Ứng dụng: liên kết phần mềm nghiên cứu với dataset, publication và license, phục vụ knowledge graph và FAIR.
- Dữ liệu nhỏ nên chi phí tính toán thấp.

## WHO: ai liên quan
- Ban tổ chức task: Genet Asefa Gesese, Mary Ann Tan (FIZ Karlsruhe); Zongxiong Chen, Sonja Schimmler (Fraunhofer FOKUS). Email trên trang task.
- Tham chiếu: NERdME (WWW'26): 200 README từ Papers with Code, 10,691 span, inter-annotator alpha 0.70. Baseline ở mức ký tự, mỗi loại một mô hình SciBERT/RoBERTa (exact/partial F1):
  - Publication 82.1/90.2, ProgLang 80.0/82.7, License 78.4/86.6
  - Ontology 73.1/79.4, Software 72.5/77.3, Dataset 63.9/69.9
  - Conference 58.4/82.3, EvalMetric 44.8/60.2, Project 34.2/47.4, Workshop 0.0/13.3
  - LLM zero-shot thấp hơn, trừ License và Project.
- Code và dữ liệu: github.com/chenzongxiong/nerdme, zenodo.org/records/17571420.

## WHEN: mốc thời gian
| Mốc | Ngày |
|---|---|
| Dataset và CodaBench | đã mở (01/12/2026) |
| Nộp hệ thống (CodaBench) | 04/01/2027 |
| Nộp paper | 11/01/2027 |
| Thông báo / camera-ready | 08/02 / 16/02/2027 |

Kế hoạch đề xuất:
- Tuần 1: đăng ký, tải dữ liệu, viết và unit test bộ đổi offset UTF-16 sang code point, dựng CV.
- Tuần 2: token classifier có nested + đặc trưng markdown.
- Tuần 3: gazetteer và LLM verifier cho loại yếu.
- Khoảng 24/12: đóng băng, chạy test, viết paper.

## WHERE: dữ liệu, tính toán, nộp bài
- Dữ liệu: tab Files của CodaBench 18427 (cần đăng nhập), tải vào `data/` (gitignored).
- Tính toán: Kaggle 2×T4; phần lớn phương pháp dưới 15 GPU-h.
- Nộp: CodaBench 18427; paper qua OpenReview.

## HOW: phương pháp
### Hiện trạng
- Chưa bắt đầu: `src/`, `scripts/`, `tests/` còn trống. Chưa có cycle nào.

### Phương pháp ứng viên (ước lượng trên 2×T4, chưa kiểm chứng)
1. **Token classifier SciBERT/DeBERTa có nhánh nested** (per-type hoặc layered BIO) + đặc trưng đoạn markdown: 8-12 GPU-h. Dự phòng: tái lập cách per-type SciBERT của paper.
2. **Span-based** (biaffine hoặc kiểu PL-Marker), xử lý nested tự nhiên: 10-15 GPU-h.
3. **LoRA 7B** sinh BIO hoặc JSON: 20-30 GPU-h; mạnh hơn ở Project và Software nhưng rủi ro về ranh giới.
4. **Gazetteer + luật** (SPDX, GitHub Linguist, danh sách venue, BibTeX, badge) + LLM verifier cho Project, EvalMetric, Workshop: khoảng 10 GPU-h.

### Thiết kế đánh giá đề xuất
- 5-fold CV nhóm theo README trên train + validation (160 tài liệu), cố định seed của fold.
- Bộ đổi offset phải có unit test.
- Kill criterion: bỏ hướng LLM nếu không hơn phương pháp 1 quá 1 SD trên exact micro-F1.

### Đóng góp dự kiến cho paper
- Mô hình nested NER thống nhất cho README, so với baseline per-type.
- Ablation đặc trưng markdown và gazetteer, phân tích theo loại entity.

## Rủi ro và câu hỏi mở
- Đăng ký: trang task tự mâu thuẫn, nhưng Codabench API báo tự duyệt.
- NERdME V1.1 công khai có test đã gán nhãn: nguy cơ lộ gold (xem `data.md`).
- Luật về LLM và dữ liệu ngoài chưa được nêu.
- Test chỉ có 40 README: phương sai lớn, thứ hạng dễ dao động.
- Workshop gần như bằng 0 (chỉ 79 span trong toàn bộ dữ liệu).
- Lỗi offset (UTF-16, emoji) có thể làm hỏng exact match.
