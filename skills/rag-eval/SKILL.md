---
name: rag-eval
description: Kiểm tra, gỡ lỗi và tối ưu độ chính xác của hệ thống tìm kiếm Elasticsearch và luồng RAG (Chunking, Retrieval, Reranking, Prompt).
---

# Quy trình Kiểm định & Tối ưu RAG Pipeline

Khi người dùng gọi `/rag-eval`, hãy rà soát toàn bộ luồng dữ liệu từ lúc nạp tài liệu đến lúc LLM sinh câu trả lời:

## 1. Kiểm tra Ingestion & Chunking
- Kiểm tra kích thước chunk (`chunk_size`) và độ chồng lấn (`overlap`): có bị cắt ngang câu/bảng biểu làm mất ngữ cảnh không?
- Kiểm tra tính toàn vẹn của **Metadata** (`doc_id`, `source_url`, `updated_at`, `tenant_id`) khi lưu vào Vector DB / Elasticsearch.

## 2. Kiểm tra Retrieval & Hybrid Search
- Kiểm tra tỷ trọng kết hợp giữa **BM25 (Keyword)** và **kNN (Vector)**: nếu chỉ dùng Vector thuần, cảnh báo nguy cơ trượt các từ khóa chính xác (mã sản phẩm, tên riêng, thuật ngữ chuyên ngành).
- Kiểm tra **Pre-filtering**: điều kiện phân quyền (`tenant_id`, `role`, `status: published`) đã được đặt trong `filter` trước khi tính điểm similarity chưa?
- Kiểm tra ngưỡng điểm cắt (`min_score` / `score_threshold`) và bước **Reranking** trước khi nhồi context vào LLM.

## 3. Kiểm tra Prompt & Chống Hallucination
- Rà soát System Prompt xem đã có chỉ thị ép LLM **chỉ trả lời dựa trên `<context>`** và từ chối trả lời khi thiếu dữ liệu chưa.
- Kiểm tra cơ chế trích dẫn nguồn (`citation`) và giới hạn token của context để tránh tràn context window.

## 4. Sinh bộ Test Case Đánh giá (Evaluation Suite)
Tự động đề xuất **5 câu hỏi test thực tế** cho domain hiện tại gồm:
1. *Exact-match query* (chứa mã số/tên riêng).
2. *Semantic query* (hỏi đồng nghĩa, không trùng từ khóa).
3. *Multi-hop query* (cần tổng hợp thông tin từ 2 chunks khác nhau).
4. *Out-of-domain / Adversarial query* (câu hỏi không có trong tài liệu để test khả năng từ chối bịa đặt).
5. *Permission boundary query* (test rò rỉ dữ liệu giữa các user/tenant).
