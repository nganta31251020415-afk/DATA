# [TÊN BÁO CÁO PHÂN TÍCH: VIẾT IN HOA - VÍ DỤ: PHÂN TÍCH HIỆU QUẢ KINH DOANH Q2/2026]

## THÔNG TIN CHUNG (METADATA)
* **Tác giả:** Senior Data Analyst
* **Ngày lập:** [DD/MM/YYYY]
* **Phiên bản:** v1.0 (Bản gốc)
* **Đối tượng người đọc:** Ban Giám Đốc (Board of Directors), Trưởng bộ phận Sales/Marketing/Ops

---

## 1. TÓM TẮT ĐIỀU HÀNH (EXECUTIVE SUMMARY)
> *Hướng dẫn dành cho DA:* Phần này được viết cuối cùng nhưng đặt ở đầu tiên. Nội dung cần tóm tắt cực kỳ ngắn gọn bối cảnh kinh doanh, mục tiêu phân tích, số liệu điểm sáng nổi bật và thông điệp quan trọng nhất (Core Takeaway). CEO thường chỉ đọc phần này để ra quyết định nhanh.

* **Bối cảnh & Mục tiêu:** [Bối cảnh dự án/công ty là gì? Câu hỏi kinh doanh cốt lõi cần giải quyết là gì? Ví dụ: Đánh giá sự sụt giảm doanh số tháng 6 và tìm kiếm cơ hội tăng trưởng cho Q3.]
* **Điểm sáng Số liệu (Key Highlights):**
  * **Doanh thu:** đạt `[Số liệu]` (Tăng/Giảm `[X%]` so với kỳ trước).
  * **Lợi nhuận gộp:** đạt `[Số liệu]` (Tỉ suất lợi nhuận gộp: `[Y%]`).
  * **Hiệu suất vận hành:** `[Chỉ số chính khác, ví dụ: AOV, Tái mua hàng, Hoàn hàng...]`.
* **Thông điệp cốt lõi (Core Takeaway):** 
  > [!IMPORTANT]
  > [Viết 1-2 câu kết luận quan trọng nhất dựa trên dữ liệu. Ví dụ: Sự sụt giảm doanh số tháng 6 không đến từ suy giảm nhu cầu thị trường, mà do đứt gãy nguồn cung tại kho Miền Nam và hiệu quả quảng cáo kênh Shopee giảm 30%. Cần tái bổ sung tồn kho ngay lập tức và phân bổ ngân sách sang kênh TikTok Shop.]

---

## 2. PHÂN TÍCH HIỆU SUẤT KINH DOANH TỔNG QUAN (OVERVIEW PERFORMANCE)
> *Hướng dẫn dành cho DA:* So sánh các chỉ số cốt lõi (KPIs) giữa kỳ này với kỳ trước (YoY hoặc MoM) để làm nổi bật xu hướng và tốc độ tăng trưởng.

| Chỉ số KPI cốt lõi | Kỳ này (Current) | Kỳ trước (Prior) | Biến động (% +/-) | Nhận xét chuyên môn (DA Assessment) |
| :--- | :---: | :---: | :---: | :--- |
| **Doanh thu (Revenue)** | `[Số]` | `[Số]` | `[+X% / -X%]` | [Nhận định xu hướng chung] |
| **Số đơn hàng (Orders)** | `[Số]` | `[Số]` | `[+X% / -X%]` | [Đánh giá lượng đơn hàng tăng/giảm do đâu] |
| **Giá trị đơn hàng TB (AOV)**| `[Số]` | `[Số]` | `[+X% / -X%]` | [Cho biết khách hàng đang mua nhiều hơn hay ít hơn trên mỗi đơn] |
| **Lợi nhuận gộp (Gross Profit)**| `[Số]` | `[Số]` | `[+X% / -X%]` | [Phản ánh hiệu quả quản lý giá vốn] |
| **Tỷ suất LNG (GP Margin)** | `[Y%]` | `[Y%]` | `[+Z% / -Z%]` | [Biên lợi nhuận tăng/giảm phản ánh sức khỏe tài chính] |

### Nhận định Xu hướng Thời gian (Trend Analysis)
* **Phân tích Biểu đồ Đường (Trend Line):** [Mô tả xu hướng doanh thu theo tháng/ngày. Xác định điểm đạt đỉnh (Peak) và chạm đáy (Trough). Giải thích ngắn gọn yếu tố mùa vụ (Seasonality) hoặc chu kỳ kinh doanh.]
* **Xu hướng biên lợi nhuận:** [Biên lợi nhuận có đồng biến với doanh thu không? Nếu doanh thu tăng mà biên lợi nhuận giảm, đó là dấu hiệu của việc lạm dụng khuyến mãi hoặc giá vốn tăng cao.]

---

## 3. PHÂN TÍCH LÁT CẮT CHUYÊN SÂU (DEEP-DIVE SEGMENTATION)
> *Hướng dẫn dành cho DA:* Sử dụng nguyên lý MECE (Mutually Exclusive, Collectively Exhaustive) để chia nhỏ dữ liệu thành các chiều khác nhau nhằm định vị chính xác vấn đề phát sinh từ phân khúc nào.

### A. Phân tích Cơ cấu theo Ngành hàng & Sản phẩm (Product Analytics)
* **Áp dụng nguyên lý Pareto (Quy luật 80/20):** 
  * Xác định nhóm **Hero SKUs (Top 20% sản phẩm mang lại 80% doanh thu)**: `[Tên sản phẩm/ngành hàng]`. Chiến lược: Đảm bảo không bao giờ hết hàng (Out of stock), tối ưu hiển thị.
  * Xác định nhóm **Slow-moving SKUs (Sản phẩm bán chậm/tồn kho cao)**: `[Tên sản phẩm/ngành hàng]`. Chiến lược: Lên kế hoạch xả kho, gom bundle (combo) với Hero SKUs.
* **Cơ cấu Danh mục (Donut Chart analysis):** Ngành hàng `[Tên]` đóng góp tỷ trọng lớn nhất với `[X%]`, tiếp theo là `[Tên]` với `[Y%]`.

### B. Phân tích Hiệu quả Kênh bán hàng (Channel Performance)
* **Xếp hạng hiệu quả kênh:** 
  1. **Kênh A (ví dụ: Website):** Đóng góp `[X%]` Doanh thu, Biên lợi nhuận đạt `[Y%]`. Hiệu quả đầu tư (ROAS) cao nhất.
  2. **Kênh B (ví dụ: Shopee):** Đóng góp `[X%]` Doanh thu, nhưng Biên lợi nhuận thấp do phí sàn và cạnh tranh giá.
  3. **Kênh C (ví dụ: TikTok Shop):** Kênh tăng trưởng nhanh nhất (`[Z%]` MoM) nhưng chi phí vận hành còn cao.
* **Đánh giá:** [Kênh nào đang gánh vác doanh thu? Kênh nào tiềm năng cần tập trung đầu tư ngân sách?]

### C. Phân tích Tệp khách hàng (Customer Insights)
* **Cơ cấu tệp khách hàng:**
  * **Khách hàng mới (New Customers):** Chiếm `[X%]` tổng lượng khách, đóng góp `[Y%]` doanh thu. Chi phí thu hút khách hàng mới (CAC) đang ở mức `[Số]`.
  * **Khách hàng cũ tái mua (Returning Customers):** Tỷ lệ tái mua (Retention Rate) đạt `[Z%]`. Nhóm VIP (Top 5% khách hàng đóng góp 40% doanh thu) có tần suất mua hàng là `[Số]` lần/tháng.
* **Nhận định:** [Tỷ lệ Churn Rate (rời bỏ) có cao không? Doanh nghiệp đang phụ thuộc vào việc chạy quảng cáo tìm khách mới hay đang khai thác tốt tệp khách cũ?]

### D. Phân tích Địa lý & Vùng miền (Geographical Analysis)
* **Khu vực trọng điểm:** `[Tên khu vực, ví dụ: Miền Nam]` là thị trường lớn nhất chiếm `[X%]` doanh thu, tăng trưởng `[Y%]`.
* **Khu vực suy yếu/Tiềm năng chưa khai phá:** `[Tên khu vực]` có doanh thu giảm mạnh `[Z%]`. Nguyên nhân sơ bộ: `[Địch thủ cạnh tranh mạnh / Thiếu nhân sự thị trường / Chi phí ship cao]`.

---

## 4. PHÂN TÍCH NGUYÊN NHÂN GỐC RỄ & INSIGHT (ROOT CAUSE ANALYSIS)
> *Hướng dẫn dành cho DA:* Đây là phần phân biệt giữa một DA học việc và một DA chuyên nghiệp. DA học việc chỉ nói "tháng này doanh thu giảm 10% ở miền Bắc". DA chuyên nghiệp sử dụng phương pháp **5 Whys** để bóc tách lý do cốt lõi từ số liệu.

### Sơ đồ bóc tách nguyên nhân (5 Whys Framework):
* *Vấn đề:* Doanh thu tháng 6 giảm 12% MoM.
  * *Why 1:* Số lượng đơn hàng thành công giảm 15%.
  * *Why 2:* Tỷ lệ hoàn hàng (Return Rate) tăng đột biến lên 18% ở ngành Thời trang.
  * *Why 3:* Khách hàng phản hồi size thực tế nhỏ hơn bảng size công bố trên sàn.
  * *Why 4:* Nhà cung cấp mới thay đổi form may để tiết kiệm vải nhưng không thông báo cho bộ phận thiết kế/nhập hàng.
  * *➔ Nguyên nhân gốc rễ (Root Cause):* Quy trình kiểm định chất lượng sản phẩm đầu vào (QC) đối với nhà cung cấp mới bị lỗi và thiếu cập nhật thông tin sản phẩm trên kênh bán.

### Các Insights cốt lõi rút ra từ dữ liệu:
1. **Insight 1 (Về sản phẩm/vận hành):** `[Mô tả insight định lượng cụ thể. Ví dụ: Tỷ lệ hoàn hàng tăng cao ở khu vực Miền Trung do đối tác vận chuyển X có thời gian giao hàng trung bình là 5.2 ngày, vượt ngưỡng kỳ vọng của khách hàng là 3 ngày khiến khách hủy đơn trước khi nhận.]`
2. **Insight 2 (Về hành vi khách hàng/marketing):** `[Ví dụ: Chiến dịch khuyến mãi giảm giá 20% giúp tăng đơn hàng 40% nhưng AOV giảm 25% và tỷ suất lợi nhuận gộp giảm từ 35% xuống còn 22%, cho thấy chiến dịch khuyến mãi đang pha loãng lợi nhuận và thu hút tệp khách hàng nhạy cảm về giá, không có tính trung thành.]`

---

## 5. ĐỀ XUẤT HÀNH ĐỘNG THỰC CHIẾN (ACTIONABLE RECOMMENDATIONS)
> *Hướng dẫn dành cho DA:* Khuyến nghị phải cụ thể, đo lường được (Actionable) và phân loại rõ ràng theo ma trận **Tác động (Impact) vs. Nỗ lực thực hiện (Effort)** để Ban giám đốc dễ dàng ưu tiên thực hiện.

```
                  CAO   ┌───────────────────────┬───────────────────────┐
                        │    Tập Trung Lớn      │     Dự Án Lớn         │
                        │   (Major Projects)    │    (Strategic Wins)   │
                        │                       │                       │
     Mức độ TÁC ĐỘNG    ├───────────────────────┼───────────────────────┤
                        │     Làm Ngay          │    Việc Lặt Vặt       │
                        │    (Quick Wins)       │    (Fill-ins)         │
                        │                       │                       │
                  THẤP  └───────────────────────┴───────────────────────┘
                        THẤP                    CAO
                                Mức độ NỖ LỰC / CHI PHÍ
```

### A. Hành động nhanh (Quick Wins - Tác động Cao, Nỗ lực Thấp - THỰC HIỆN NGAY)
1. **Tối ưu Vận hành:** `[Ví dụ: Ngừng sử dụng đối tác vận chuyển X tại Miền Trung, chuyển toàn bộ sang đối tác Y có cam kết thời gian giao hàng dưới 3 ngày để giảm tỷ lệ hoàn hàng.]`
2. **Tối ưu Marketing:** `[Ví dụ: Tắt ngay các nhóm quảng cáo có ROAS < 1.2 trên kênh Shopee, phân bổ 15% ngân sách dư thừa sang chiến dịch Retargeting khách hàng VIP trên Website.]`

### B. Chiến lược dài hạn (Strategic Wins - Tác động Cao, Nỗ lực Cao - LÊN KẾ HOẠCH CHI TIẾT)
1. **Cải tiến Sản phẩm:** `[Ví dụ: Thiết lập quy trình kiểm tra mẫu thử (QC) bắt buộc đối với mọi nhà cung cấp trước khi nhập kho hàng loạt; cập nhật lại bảng size chuẩn trên toàn bộ các kênh bán hàng trực tuyến.]`
2. **Chăm sóc Khách hàng:** `[Ví dụ: Xây dựng chương trình Loyalty Program (Khách hàng thân thiết) tự động gửi mã giảm giá cá nhân hóa vào ngày sinh nhật cho nhóm khách hàng VIP để tăng tỷ lệ tái mua từ 25% lên 35% trong 6 tháng tới.]`

### C. Phân công trách nhiệm triển khai:
* **Bộ phận Marketing:** Chịu trách nhiệm tối ưu hóa chi phí ad và chạy campaign tái tiếp cận.
* **Bộ phận Vận hành (Operations/Supply Chain):** Rà soát đối tác giao hàng và tối ưu tồn kho Hero SKUs.
* **Bộ phận Phát triển sản phẩm (Product/QC):** Làm việc lại với nhà cung cấp về quy chuẩn chất lượng.

---

## 6. KẾ HOẠCH THEO DÕI & GIÁM SÁT (MONITORING & NEXT STEPS)
> *Hướng dẫn dành cho DA:* Báo cáo phân tích không dừng lại ở đề xuất. DA cần thiết lập các chỉ số đo lường hiệu quả (Metric/KPI) của các hành động này và đặt lịch đánh giá lại.

* **Các chỉ số giám sát chính (Key Metrics to Track):**
  * Tỷ lệ hoàn hàng (Target: `< 5%` ở ngành Thời trang).
  * Tỷ lệ khách tái mua MoM (Target: Tăng từ `[X%]` lên `[Y%]`).
  * Chi phí thu hút khách hàng mới CAC (Target: Giảm `[Z%]`).
* **Lịch trình đánh giá tiếp theo:**
  * Họp rà soát tiến độ (Weekly review) with các bộ phận liên quan vào sáng Thứ Hai hàng tuần.
  * Nghiệm thu hiệu quả chiến dịch và báo cáo lại Ban Giám Đốc vào ngày `[DD/MM/YYYY]`.
