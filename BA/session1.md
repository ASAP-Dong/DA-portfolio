
# BA - Buổi 1 (Session 1)

Tên: Đông  
Mục tiêu học: Làm BA song song với DA, chuẩn bị cho ECBA/CBAP

Case: Cửa hàng e-commerce muốn giảm tỷ lệ trả hàng (return rate) trong 3 tháng tới.

## 1) Stakeholder analysis
- Business Owner / Product Owner — quan tâm: giảm cost, tăng retention
- Operations / Fulfillment Manager — quan tâm: quy trình trả hàng, chi phí logistics
- Customer Support Manager — quan tâm: lý do trả hàng, feedback khách
- Data Analyst / BI — quan tâm: cung cấp dữ liệu, phân tích nguyên nhân
- Marketing Manager — quan tâm: chiến dịch, mô tả sản phẩm

## 2) 8 câu hỏi phỏng vấn stakeholder (dùng khi phỏng vấn PO / BO)
1. Hiện return rate là bao nhiêu (%) và mục tiêu mong muốn là bao nhiêu trong 3 tháng?
2. Giả sử giảm return rate 10%, KPI tài chính nào thay đổi (ví dụ giảm cost, tăng profit)?
3. Các category có tỉ lệ trả hàng cao nhất? Có dữ liệu lịch sử để phân tích không?
4. Quy trình xử lý trả hàng hiện tại như thế nào? Ai chịu trách nhiệm các bước chính?
5. Những nguyên nhân trả hàng đã được ghi nhận (ví dụ: sai kích cỡ, mô tả sai, hư hỏng)?
6. Dữ liệu khách/đơn hàng lưu ở đâu? Có thể truy vấn bằng SQL không?
7. Có ràng buộc về thời gian/chi phí cho giải pháp không (ngân sách, timeline)?
8. Ai là người quyết định phê duyệt các thay đổi?

## 3) KPI đề xuất (3–5 KPI)
- Return rate (%) theo tuần/tháng
- Refund cost per order
- % orders returned due to size/description issues
- Repeat purchase rate
- Time to refund (thời gian xử lý)

## 4) 3 User Stories + Acceptance Criteria
Story 1:
- As a Customer, I want clear product size charts so that I can choose the correct size and avoid returns.
- Acceptance Criteria: Size chart is displayed on product page for all apparel items; % returns due to sizing decreases vs baseline.

Story 2:
- As a Customer Support Agent, I want a standardized return reason form so that reasons are captured uniformly.
- Acceptance Criteria: New return form is used in ≥95% of returns within 2 weeks; data contains standardized reason codes.

Story 3:
- As a Product Manager, I want weekly reports of top 10 products by return rate so that I can prioritize fixes.
- Acceptance Criteria: Weekly automated report available to PM including product_id, return_rate, orders_count.

## 5) Mini-BRD (one-page)
- Problem statement: Return rate hiện là X% (baseline), gây tốn Y VND/tháng. Mục tiêu giảm X phần trăm trong 3 tháng.
- Scope IN: Thay đổi mô tả sản phẩm, bổ sung size chart, tiêu chuẩn hóa form trả hàng, báo cáo analytics.
- Scope OUT: Thay đổi hệ thống logistics vật lý (chỉ khuyến nghị nếu cần).
- Constraints: Ngân sách tối đa Z; triển khai trong ≤3 sprint.
- Next steps: 1) Thu thập data & phân tích (DA); 2) Workshop với Ops & Support; 3) Triển khai quick-win (size chart + form); 4) Giám sát KPI hàng tuần.

## 6) Ghi chú kỹ thuật (dành cho Data Analyst)
- Cần datasets: orders(order_id, product_id, customer_id, order_date, return_flag, return_reason), products(product_id, category, size_info), feedback.
- Query gợi ý: return rate by product, distribution of return reasons, cohort retention after returns.

---
Hoàn thiện: commit `BA/session1.md` và `notebooks/01_setup.ipynb` lên repo, rồi gửi link repo cho thầy để review.

