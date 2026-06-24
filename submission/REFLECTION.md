# Reflection — Lab 19

**Tên:** Lê Duy Hưng
**Cohort:** A20 · 2026
**Path đã chạy:** lite

---

## Câu hỏi (≤ 200 chữ)

> Trên golden set 50 queries, mode nào thắng ở loại query nào (`exact` /
> `paraphrase` / `mixed`), và tại sao? Khi nào bạn **không** dùng hybrid
> (i.e. khi nào pure BM25 hoặc pure vector là lựa chọn đúng)?

Kết quả Precision@10 của tôi (lite, `bge-small-en`):

| type | kw | sem | hyb |
|---|---|---|---|
| exact | 96.7% | 88.7% | 96.7% |
| paraphrase | 33.3% | 24.0% | 32.0% |
| mixed | 97.0% | 98.5% | **100%** |
| **avg** | 77.8% | 73.2% | **78.6%** |

- **`exact`**: BM25 thắng (hoặc hòa với hybrid). Query chứa từ kỹ thuật verbatim → lexical match đủ mạnh, vector chỉ thêm nhiễu.
- **`paraphrase`**: cả ba đều yếu; BM25 nhỉnh hơn vì embedding model là English-trained, semantic recall trên tiếng Việt kém. Đổi `bge-m3` (Docker path) thì semantic mới thắng nhóm này.
- **`mixed`**: hybrid thắng rõ (100%) — query vừa có từ exact vừa có ý paraphrase, RRF gộp tín hiệu của cả hai retriever.

Hybrid thắng **trung bình** nhờ robust trên mọi loại query — đó là lý do production default hybrid.

**Khi KHÔNG dùng hybrid:** (1) lookup chính xác theo ID/mã/từ khóa kỹ thuật → BM25 thuần nhanh hơn, rẻ hơn, đủ tốt; (2) latency/cost-critical, không kham nổi chạy 2 retriever + fusion; (3) embedding model lệch ngôn ngữ (VN + model English) khiến semantic thêm nhiễu → BM25 thuần an toàn hơn.

---

## Điều ngạc nhiên nhất khi làm lab này

Online lookup của Feast (SQLite local) cho P99 chỉ ~1–2ms, nhanh hơn nhiều so với threshold 10ms — và nhanh hơn cả semantic search server-side (~23ms). Feature store thật sự tách "feature freshness" khỏi "serving latency".

---

## Bonus challenge

- [ ] Đã làm bonus (xem `bonus/`)
- [ ] Pair work với: _<tên đồng đội nếu có>_
