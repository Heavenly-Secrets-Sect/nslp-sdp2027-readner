# Learning plan: READNER 2027

> Status: DRAFT (2026-12-04). Kế hoạch tìm hiểu kiến thức **trước khi bắt đầu thí nghiệm**. Thời gian còn lại đến hạn nộp hệ thống (04/01/2027) khoảng 4 tuần, nên plan gói trong **5 ngày** (khoảng 3-4 giờ mỗi ngày); phần "đọc thêm" chỉ làm khi còn thời gian. Đọc kèm `task-rules-architecture.md`, `data.md`, `codabench.md` trong cùng thư mục.

## Cách dùng
- Mỗi chủ đề có: **kiến thức cần nắm**, **tài liệu**, **tự kiểm tra** (trả lời được thì qua), **đầu ra** (ghi chú hoặc notebook nhỏ).
- Tick `[x]` khi xong. Ghi câu hỏi chưa giải được vào mục "Câu hỏi mở" cuối file.
- Không chạy train trên máy cá nhân; thí nghiệm thật làm theo `PROTOCOL.md` và Kaggle runbook của repo.

## Ngày 0: kiến thức nền chung (bỏ qua nếu đã vững)
- [ ] **Transformer encoder và fine-tune** (BERT, DeBERTa): tokenization, `[CLS]`, fine-tune cho phân loại và gán nhãn token.
  - Tài liệu: Hugging Face LLM/NLP Course, chương 1-3 và 7 (https://huggingface.co/learn/llm-course); Devlin et al. 2019 (BERT, arXiv 1810.04805).
  - Tự kiểm tra: khác nhau giữa bi-encoder và cross-encoder; vì sao cần `offset_mapping` khi gán nhãn token.
- [ ] **Đánh giá thực nghiệm đúng cách:** precision/recall/F1, macro vs micro, grouped cross-validation (nhóm theo tài liệu hoặc claim để tránh rò rỉ), nhiều seed, khoảng tin cậy.
  - Tài liệu: `PROTOCOL.md` của repo; scikit-learn `GroupKFold` docs.
  - Tự kiểm tra: vì sao không chia fold theo dòng; vì sao không dùng leaderboard làm dev set.
- [ ] **LoRA / QLoRA và chạy model lớn trên GPU nhỏ** (2× T4, 16 GB mỗi cái): 4-bit, fp16 vs bf16 (T4 không hỗ trợ bf16), gradient accumulation.
  - Tài liệu: Hu et al. 2021 (LoRA, arXiv 2106.09685); Dettmers et al. 2023 (QLoRA, arXiv 2305.14314); PEFT docs.
  - Tự kiểm tra: ước lượng VRAM cho model 7B ở fp16 và 4-bit.

## Ngày 1: Text encoding và offset (làm trước tiên)
- [ ] **Unicode:** code point vs UTF-16 code unit vs byte; surrogate pair; emoji; vì sao offset UTF-16 lệch so với Python `str`.
  - Tài liệu: Python docs "Unicode HOWTO"; Joel Spolsky, "The Absolute Minimum Every Software Developer Must Know About Unicode".
  - Tự kiểm tra: viết hàm đổi offset UTF-16 → code point và test với chuỗi có emoji.
- [ ] **Định dạng WebAnno TSV 3.3:** câu, token, offset, cột nhãn, span nhiều token, nhãn lồng nhau.
  - Tài liệu: INCEpTION / WebAnno documentation (TSV 3 format).
  - Đầu ra: parser + unit test đọc một file mẫu và xuất `predictions.json` đúng định dạng.

## Ngày 2: NER và nested NER
- [ ] **NER như gán nhãn token và ký tự:** BIO, tokenizer với `offset_mapping`, chuyển nhãn token ↔ ký tự.
  - Tài liệu: HF course chương 7 (token classification).
- [ ] **Nested NER:** per-type BIO (cách của paper NERdME), layered BIO, span-based.
  - Tài liệu: Fu et al. 2021 (SpanNER, arXiv 2106.00641); Ju et al. 2018, layered nested NER (aclanthology.org/N18-1131).
  - Tự kiểm tra: biểu diễn "dataset trong URL" bằng từng cách.

## Ngày 3: Dataset NERdME và metric
- [ ] **Đọc kỹ paper NERdME** (arXiv 2603.05750): 10 loại, quy trình gán nhãn, kết quả từng loại (xem `task-rules-architecture.md`).
- [ ] **Annotation guideline** (PDF trên Zenodo 17571420) và ontology NFDI4DS: định nghĩa chính xác từng loại, nhất là PROJECT, EVALMETRIC, WORKSHOP.
- [ ] **Metric exact vs partial ở mức ký tự, micro-F1:** vì sao lỗi biên chiếm phần lớn khoảng cách.
  - Tự kiểm tra: tính tay exact và partial F1 cho một ví dụ có dấu câu thừa ở biên.

## Ngày 4: Đặc trưng markdown, gazetteer và LLM
- [ ] **Cấu trúc markdown:** link, code span/block, badge, heading, bảng, BibTeX; parser (`markdown-it-py`, `mistune`).
- [ ] **Gazetteer:** SPDX license list, GitHub Linguist (ngôn ngữ lập trình), danh sách hội nghị/workshop (DBLP).
- [ ] **LLM cho NER:** prompt chèn thẻ XML (như `prompt.md` của NERdME), vì sao lỗi biên; LLM làm bộ kiểm tra cho loại yếu.
  - Tự kiểm tra: loại nào nên dùng luật, loại nào dùng model, loại nào cần LLM.

## Ngày 5: Tổng hợp
- [ ] Đọc code `chenzongxiong/nerdme` (`run_ft.sh`, `src/`) để hiểu baseline per-type.
- [ ] Liệt kê câu hỏi gửi BTC: test 2027 có trùng test NERdME V1.1 không; luật LLM và dữ liệu ngoài.
- [ ] Viết giả thuyết C1 (model nested thống nhất + đặc trưng markdown so với per-type baseline) với tiêu chí dừng.

## Đọc thêm (nếu còn thời gian)
- Software mention extraction (SoMeSci, Schindler et al. 2021); research artifact NER trong GitHub/README; GLiNER (arXiv 2311.08526).

## Câu hỏi mở (điền trong lúc học)
- 

## Đầu ra mong đợi sau 5 ngày
- Ghi chú ngắn cho từng chủ đề (có thể đặt trong thư mục này, ví dụ `notes-<chu-de>.md`).
- Trả lời được các câu "tự kiểm tra".
- Một danh sách giả thuyết cho cycle C1 (một giả thuyết, một tiêu chí dừng) để đưa vào `cycles.md` khi bắt đầu thí nghiệm.
