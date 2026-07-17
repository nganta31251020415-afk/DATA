---
name: foxia-analytics
description: Standardized skills and operating procedures for Data Analysis and Power BI Dashboard design based on FOXIA training principles.
---

# BỘ SKILLS FOXIA: TƯ DUY & THIẾT KẾ DASHBOARD POWER BI

Dựa trên quy trình tư duy, nguyên tắc thiết kế dashboard khoa học, cách chọn biểu đồ, tương tác bộ lọc, hệ thống chỉ số KPI và danh sách checklist từ tài liệu đào tạo của **FOXIA**, bộ skill này giúp AI Agent thực hiện đúng chuẩn tư duy DA và chuẩn kỹ thuật Power BI.

---

# PHẦN 1: BẢN ĐỒ SCHEMA DATASET (PHÂN TÍCH TỪ MẪU DASHBOARD)

Để AI Agent viết đúng DAX và thiết lập trục chính xác, hệ thống bảng (Data Model) được cấu hình như sau:

### 1. Các bảng Chiều (Dimension Tables)
* `Dim_Date`: `[Ngay]`, `[Thang]`, `[Nam]`, `[Quy]`
* `Dim_Geography`: `[KhuVuc]` (Miền Nam, Miền Bắc, Miền Trung, Khác), `[TinhThanh]`
* `Dim_Channel`: `[KenhBanHang]` (Shopee, Website, Lazada, Tiktok, Khác)
* `Dim_Category`: `[DanhMuc]` (Điện tử, Gia dụng, Thời trang, Sức khỏe, Khác)
* `Dim_Customer`: `[MaKhachHang]`, `[TenKhachHang]` (KH A, KH B, KH C,...)
* `Dim_Product`: `[MaSanPham]`, `[TenSanPham]` (SP A, SP B, SP C,...)

### 2. Bảng Doanh số (Fact Table)
* `Fact_Sales`: `[MaDonHang]`, `[NgayDat]`, `[MaKhachHang]`, `[MaSanPham]`, `[MaKhuVuc]`, `[MaKenh]`, `[DoanhThu]`, `[GiaVonBanHang]` (COGS), `[LoiNhuanGop]` (Gross Profit)

---

# PHẦN 2: BỘ SKILLS CHO AI AGENT (TƯ DUY ĐÚNG & HÀNH ĐỘNG ĐÚNG)

Quy trình hoạt động của Data Analyst (DA):
`[Xác định vấn đề] ➔ [Thu thập dữ liệu] ➔ [Làm sạch dữ liệu] ➔ [Phân tích dữ liệu] ➔ [Trình bày trực quan] ➔ [Đưa ra quyết định]`

---

## SKILL 1: TƯ DUY XÁC ĐỊNH VẤN ĐỀ & THIẾT KẾ BỘ LỌC (SLICERS/FILTERS)

### 1. Cấu hình Slicers & Filters (Top Bar)
Cấu hình một thanh Filter nằm ngang ở trên cùng (Top Bar) theo mạch logic:

| Tên Bộ Lọc (Slicer) | Trường Dữ Liệu Áp Dụng | Kiểu Hiển Thị (Style) | Logic hoạt động |
| --- | --- | --- | --- |
| **Thời gian** | `Dim_Date[Ngay]` | Between / Slider hoặc Dropdown | Ưu tiên lọc đầu tiên để cố định kỳ báo cáo |
| **Khu vực** | `Dim_Geography[KhuVuc]` | Dropdown (Multi-select) | Phân mảnh thị trường |
| **Kênh bán** | `Dim_Channel[KenhBanHang]` | Dropdown (Multi-select) | So sánh hiệu quả các kênh |
| **Danh mục** | `Dim_Category[DanhMuc]` | Dropdown (Multi-select) | Theo dõi nhóm sản phẩm ngành hàng |
| **Khách hàng** | `Dim_Customer[TenKhachHang]` | Dropdown có Search | Phục vụ phân tích tệp khách hàng lớn |

---

## SKILL 2: KỸ NĂNG TÍNH TOÁN CHỈ SỐ (DAX MEASURES)

Tính toán chỉ số cốt lõi (KPI) và tỷ lệ tăng trưởng so với kỳ trước (YoY/MoM):

```dax
-- 1. Tổng Doanh Thu (Revenue)
Doanh Thu = SUM('Fact_Sales'[DoanhThu])

-- 2. Số Đơn Hàng (Total Orders)
So Don Hang = DISTINCTCOUNT('Fact_Sales'[MaDonHang])

-- 3. Giá Trị Đơn Hàng Trung Bình (AOV)
AOV = DIVIDE([Doanh Thu], [So Don Hang], 0)

-- 4. Tổng Lợi Nhuận Gộp (Gross Profit)
Loi Nhuan Gop = SUM('Fact_Sales'[LoiNhuanGop])

-- 5. Tỷ Suất Lợi Nhuận Gộp (Gross Profit Margin)
Ty Suat Loi Nhuan = DIVIDE([Loi Nhuan Gop], [Doanh Thu], 0)

-- 6. Doanh Thu Kỳ Trước (Prior Period - Ví dụ theo Tháng)
Doanh Thu Ky Truoc = 
CALCULATE(
    [Doanh Thu],
    DATEADD('Dim_Date'[Ngay], -1, MONTH)
)

-- 7. Tỷ Lệ Tăng Trưởng Doanh Thu (% Growth)
Doanh Thu Growth % = 
DIVIDE(
    [Doanh Thu] - [Doanh Thu Ky Truoc], 
    [Doanh Thu Ky Truoc], 
    0
)
```

## SKILL 3: KIẾN TRÚC DASHBOARD ĐA TAB (MULTI-TAB ARCHITECTURE)

Dashboard chuẩn FOXIA phải được thiết kế theo cấu trúc đa tab (multi-page), mỗi tab đi sâu vào một chiều phân tích riêng biệt. Agent cần tự xác định chiều phân tích nào phù hợp với dataset hiện tại và bật/tắt các tab tương ứng.

### Quy tắc xác định Tab

| Tab | Tên Tab | Điều kiện kích hoạt | Ưu tiên |
| :---: | :--- | :--- | :---: |
| 1 | **TỔNG QUAN (OVERVIEW)** | Luôn luôn bắt buộc | 🔴 Bắt buộc |
| 2 | **PHÂN TÍCH THỜI GIAN (TIME ANALYSIS)** | Dataset có trường ngày/tháng/năm (`Dim_Date`) | 🟡 Nếu có |
| 3 | **PHÂN TÍCH SẢN PHẨM (PRODUCT ANALYSIS)** | Dataset có trường sản phẩm/danh mục (`Dim_Product`, `Dim_Category`) | 🟡 Nếu có |
| 4 | **PHÂN TÍCH KHÁCH HÀNG (CUSTOMER ANALYTICS)** | Luôn luôn bắt buộc | 🔴 Bắt buộc |
| 5 | **PHÂN TÍCH ĐỊA LÝ (GEO ANALYSIS)** | Dataset có trường khu vực/tỉnh thành (`Dim_Geography`) | 🟡 Nếu có |
| 6+ | **ĐÀO SÂU VẤN ĐỀ (DIAGNOSTIC DEEP-DIVE)** | Agent phát hiện bất thường/vấn đề từ dữ liệu | 🟠 Tự động tạo |

> **Quy tắc quan trọng:** Agent PHẢI tạo ít nhất 1 tab Diagnostic Deep-dive khi phát hiện bất kỳ vấn đề/bất thường nào (anomaly) trong quá trình phân tích. Tab này giải thích **TẠI SAO** vấn đề xảy ra, không chỉ mô tả vấn đề là gì.

---

### TAB 1: TỔNG QUAN (OVERVIEW) — 🔴 BẮT BUỘC

**Mục đích:** Cung cấp cái nhìn toàn cảnh (Bird's-eye view) về sức khỏe kinh doanh trong 1 trang duy nhất.  
**Bố cục 5 tầng chuẩn FOXIA:**

* **Tầng 1 (10%):** Thanh Slicer nằm ngang — Thời gian, Khu vực, Kênh, Danh mục, Khách hàng + nút Reset Filter
* **Tầng 2 (20%):** KPI Cards — Doanh Thu | Đơn Hàng | AOV | Lợi Nhuận Gộp | Tỷ Suất LNG | % Tăng trưởng MoM
* **Tầng 3 (30%):** Biểu đồ chính —
  * **Line Chart:** Doanh thu theo thời gian (xu hướng)
  * **Donut Chart:** Cơ cấu doanh thu theo danh mục (tỷ trọng)
* **Tầng 4 (25%):** Biểu đồ bổ trợ —
  * **Clustered Column:** Doanh thu theo kênh bán (so sánh)
  * **Clustered Bar:** Doanh thu theo khu vực (phân bổ)
* **Tầng 5 (15%):** Bảng Top 5 sản phẩm/khách hàng + Khung Insight tóm tắt

**Nguyên tắc thiết kế:** Tab Overview KHÔNG đào sâu chi tiết — chỉ hiển thị headline numbers để người đọc nhanh chóng nhận diện xu hướng chung và điểm bất thường cần khám phá thêm ở các tab sau.

---

### TAB 2: PHÂN TÍCH THỜI GIAN (TIME ANALYSIS) — 🟡 NẾU CÓ

**Điều kiện:** Dataset chứa trường ngày/tháng cho phép phân tích xu hướng theo thời gian.  
**Mục đích:** Phân tích xu hướng doanh thu, đơn hàng, lợi nhuận theo các mốc thời gian để phát hiện mùa vụ (seasonality), điểm đỉnh/đáy, và tốc độ tăng trưởng.

**Biểu đồ bắt buộc:**
1. **Line Chart — Doanh thu & Lợi nhuận theo Tháng/Quý:**
   * Trục X: `Dim_Date[Thang]` hoặc `Dim_Date[Quy]`
   * Trục Y (Primary): Measure `[Doanh Thu]`
   * Trục Y (Secondary): Measure `[Loi Nhuan Gop]`
   * Kỹ thuật: Dual-axis, đánh dấu Peak & Trough, Data labels tại các điểm cực trị.

2. **Clustered Column Chart — So sánh Kỳ này vs. Kỳ trước:**
   * Trục X: `Dim_Date[Thang]`
   * Giá trị 1: Measure `[Doanh Thu]`
   * Giá trị 2: Measure `[Doanh Thu Ky Truoc]`
   * Kỹ thuật: 2 cột cạnh nhau (Navy vs. Xám nhạt) để so sánh trực quan.

3. **Line Chart — Tỷ lệ tăng trưởng MoM (%):**
   * Trục X: `Dim_Date[Thang]`
   * Trục Y: Measure `[Doanh Thu Growth %]`
   * Kỹ thuật: Đường tham chiếu (Reference Line) tại 0% để phân biệt tăng/giảm. Vùng trên 0% tô xanh, vùng dưới 0% tô đỏ.

4. **KPI Cards đặc thù Tab:**
   * Doanh thu tháng cao nhất (Peak Month) | Doanh thu tháng thấp nhất (Trough Month) | Tốc độ tăng trưởng trung bình (Avg Growth %)

---

### TAB 3: PHÂN TÍCH SẢN PHẨM (PRODUCT ANALYSIS) — 🟡 NẾU CÓ

**Điều kiện:** Dataset có bảng sản phẩm hoặc danh mục (`Dim_Product`, `Dim_Category`).  
**Mục đích:** Xác định nhóm Hero Products (Pareto 80/20), sản phẩm bán chậm, và phân tích biên lợi nhuận theo ngành hàng.

**Biểu đồ bắt buộc:**
1. **Stacked Bar Chart — Doanh thu theo Danh mục (cơ cấu):**
   * Trục Y: `Dim_Category[DanhMuc]`
   * Trục X: Measure `[Doanh Thu]`
   * Legend: Chia theo `Dim_Channel[KenhBanHang]` (mỗi kênh 1 màu)
   * Kỹ thuật: Sắp xếp giảm dần, cho thấy kênh nào đóng góp nhiều nhất vào từng danh mục.

2. **Scatter Plot — Phân tích Biên lợi nhuận vs. Doanh thu theo sản phẩm:**
   * Trục X: Measure `[Doanh Thu]`
   * Trục Y: Measure `[Ty Suat Loi Nhuan]`
   * Size: Measure `[So Don Hang]`
   * Details: `Dim_Product[TenSanPham]`
   * Kỹ thuật: Chia 4 góc phần tư bằng Reference Lines (trung vị Doanh thu & trung vị Tỷ suất LNG). Góc trên-phải là "Star Products", góc dưới-trái là "Underperformers".

3. **Table — Top 10 sản phẩm theo Doanh thu và Lợi nhuận:**
   * Cột: Tên SP | Danh mục | Doanh Thu | Lợi Nhuận Gộp | Tỷ Suất LNG | Số Đơn Hàng
   * Conditional Formatting: Thanh Data Bar cho cột Doanh thu, Icon Set (🟢🟡🔴) cho Tỷ Suất LNG.

4. **Donut Chart — Cơ cấu doanh thu theo Danh mục (tỷ trọng %):**
   * Giới hạn 5 lát cắt, phần còn lại gộp "Khác".

---

### TAB 4: PHÂN TÍCH KHÁCH HÀNG (CUSTOMER ANALYTICS) — 🔴 BẮT BUỘC

**Mục đích:** Hiểu rõ cơ cấu tệp khách hàng, hành vi mua hàng, giá trị vòng đời (LTV), và tỷ lệ giữ chân (Retention).

**DAX Measures bổ sung cho Tab này:**
```dax
-- Số Khách Hàng Duy Nhất
So Khach Hang = DISTINCTCOUNT('Fact_Sales'[MaKhachHang])

-- Doanh Thu Trung Bình Mỗi Khách Hàng (Revenue per Customer)
DT Moi KH = DIVIDE([Doanh Thu], [So Khach Hang], 0)

-- Số Đơn Trung Bình Mỗi Khách Hàng (Tần suất mua)
Tan Suat Mua = DIVIDE([So Don Hang], [So Khach Hang], 0)
```

**Biểu đồ bắt buộc:**
1. **Clustered Column Chart — Doanh thu theo nhóm Khách hàng:**
   * Trục X: Phân nhóm KH (VIP / Thường / Mới) — sử dụng DAX phân nhóm hoặc cột phân loại trong Dim_Customer
   * Trục Y: Measure `[Doanh Thu]`
   * Kỹ thuật: Highlight nhóm VIP bằng màu nhấn `#F97316`.

2. **Table — Top 10 Khách hàng theo Doanh thu:**
   * Cột: Tên KH | Tổng DT | Số Đơn | AOV | Tần Suất Mua
   * Conditional Formatting: Data bar cho cột Doanh Thu.

3. **Donut Chart — Tỷ trọng DT theo nhóm Khách hàng:**
   * Cho thấy nhóm VIP (5% KH) chiếm bao nhiêu % doanh thu.

4. **Line Chart — Xu hướng số KH mới vs. KH tái mua theo thời gian (nếu có Dim_Date):**
   * Trục X: `Dim_Date[Thang]`
   * 2 đường: KH Mới và KH Tái mua

5. **KPI Cards đặc thù Tab:**
   * Tổng Số KH | DT Trung bình / KH | Tần Suất Mua TB | Tỷ Lệ KH VIP (%)

---

### TAB 5: PHÂN TÍCH ĐỊA LÝ (GEO ANALYSIS) — 🟡 NẾU CÓ

**Điều kiện:** Dataset có trường Khu vực / Tỉnh Thành (`Dim_Geography`).  
**Mục đích:** Xác định thị trường trọng điểm, khu vực tăng trưởng, khu vực suy yếu.

**Biểu đồ bắt buộc:**
1. **Filled Map / Shape Map — Bản đồ nhiệt Doanh thu theo Khu vực (nếu Power BI hỗ trợ):**
   * Location: `Dim_Geography[TinhThanh]` hoặc `Dim_Geography[KhuVuc]`
   * Color Saturation: Measure `[Doanh Thu]`

2. **Clustered Bar Chart — Doanh thu theo Khu vực:**
   * Trục Y: `Dim_Geography[KhuVuc]`
   * Trục X: Measure `[Doanh Thu]`
   * Sắp xếp giảm dần từ trên xuống.

3. **Stacked Column Chart — Cơ cấu Kênh bán theo Khu vực:**
   * Trục X: `Dim_Geography[KhuVuc]`
   * Values: Measure `[Doanh Thu]`
   * Legend: `Dim_Channel[KenhBanHang]`
   * Mục đích: Cho thấy kênh nào chiếm ưu thế ở từng khu vực.

4. **Table — So sánh hiệu suất các Khu vực:**
   * Cột: Khu vực | Doanh Thu | Số Đơn | AOV | LNG | % Tăng trưởng MoM
   * Conditional Formatting: Icon Set cho cột % Tăng trưởng (▲ xanh, ▼ đỏ).

---

### TAB 6+: ĐÀO SÂU VẤN ĐỀ (DIAGNOSTIC DEEP-DIVE) — 🟠 TỰ ĐỘNG TẠO

**Đây là tab quan trọng nhất thể hiện năng lực phân tích chuyên sâu của DA.** Agent PHẢI tự tạo 1 hoặc nhiều tab Diagnostic khi phát hiện bất thường từ dữ liệu.

#### Quy trình kích hoạt Tab Diagnostic:
1. **Phát hiện bất thường (Anomaly Detection):** Trong quá trình phân tích ở các Tab 1-5, Agent tìm kiếm các tín hiệu bất thường:
   * Doanh thu / Đơn hàng giảm đột ngột (>10% MoM) ở một phân khúc cụ thể
   * Tỷ lệ hoàn hàng / Churn Rate vượt ngưỡng an toàn
   * Biên lợi nhuận bị nén (Doanh thu tăng nhưng LNG giảm)
   * ROAS suy giảm ở một kênh cụ thể
   * Bất kỳ chỉ số nào lệch khỏi xu hướng (trend deviation)

2. **Đặt tên Tab theo vấn đề:** Ví dụ:
   * `🔍 WHY: Shopee DT Giảm?` — khi doanh thu Shopee giảm bất thường
   * `🔍 WHY: Hoàn Hàng Cao?` — khi Return Rate vượt ngưỡng
   * `🔍 WHY: Miền Trung Thua Lỗ?` — khi một khu vực có biên âm
   * `🔍 WHY: Churn Rate 65%?` — khi tỷ lệ khách hàng rời bỏ cao bất thường

3. **Cấu trúc bắt buộc cho mỗi Tab Diagnostic:**

```
┌──────────────────────────────────────────────────────────────┐
│ 🔍 [TÊN VẤN ĐỀ] — DIAGNOSTIC DEEP-DIVE                     │
├──────────────────────────────────────────────────────────────┤
│  PHẦN A: BIỂU HIỆN VẤN ĐỀ (What happened?)                 │
│  ┌─────────────────────┬────────────────────────────────┐    │
│  │ KPI Card:           │ Biểu đồ xu hướng chỉ số       │    │
│  │ Giá trị bất thường  │ bị ảnh hưởng theo thời gian    │    │
│  │ vs. Ngưỡng an toàn  │ (Line Chart: Highlight vùng    │    │
│  │                     │  bất thường bằng màu đỏ)       │    │
│  └─────────────────────┴────────────────────────────────┘    │
├──────────────────────────────────────────────────────────────┤
│  PHẦN B: BÓC TÁCH NGUYÊN NHÂN (Why it happened?)            │
│  ┌─────────────────────┬────────────────────────────────┐    │
│  │ Biểu đồ phân rã     │ Biểu đồ tương quan             │    │
│  │ theo chiều phân tích │ (Scatter/Waterfall) cho thấy   │    │
│  │ (Column/Bar chia     │  yếu tố nào tác động mạnh nhất│    │
│  │  theo Kênh/SP/KV...) │                                │    │
│  └─────────────────────┴────────────────────────────────┘    │
├──────────────────────────────────────────────────────────────┤
│  PHẦN C: KHUYẾN NGHỊ HÀNH ĐỘNG (What to do?)                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ Text Box: 3-5 hành động cụ thể, đo lường được,      │    │
│  │ gắn trách nhiệm cho bộ phận cụ thể.                 │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

#### Biểu đồ gợi ý cho Tab Diagnostic:

| Mục đích phân tích | Loại biểu đồ phù hợp | Khi nào dùng |
| :--- | :--- | :--- |
| Phân rã vấn đề theo từng chiều | **Waterfall Chart** | Cho thấy mỗi phân khúc đóng góp bao nhiêu vào sự sụt giảm/tăng trưởng tổng |
| So sánh trước/sau khi xảy ra vấn đề | **Clustered Column (2 series)** | So sánh chỉ số ở giai đoạn "bình thường" vs. "bất thường" |
| Tìm yếu tố tương quan với vấn đề | **Scatter Plot** | Ví dụ: Tương quan giữa chi phí quảng cáo và ROAS, hoặc giữa thời gian giao hàng và tỷ lệ hoàn |
| Phân bố/tập trung vấn đề | **Treemap** hoặc **Stacked Bar** | Cho thấy vấn đề tập trung ở phân khúc nào (sản phẩm/kênh/khu vực) |
| Xu hướng chỉ số bất thường theo thời gian | **Line Chart + Anomaly band** | Đường xu hướng kèm vùng ngưỡng an toàn (Reference Band) để highlight điểm lệch chuẩn |
| Phân tích chuỗi nguyên nhân (5-Whys) | **Text Box + Smart Narrative** | Trình bày chuỗi logic Why 1 → Why 2 → ... → Root Cause |

#### Ví dụ cụ thể — Tab `🔍 WHY: Hoàn Hàng Cao?`

* **Phần A — Biểu hiện:**
  * KPI Card: Tỷ lệ hoàn hàng `18%` (ngưỡng an toàn: `5%`) → Màu đỏ cảnh báo
  * Line Chart: Tỷ lệ hoàn hàng theo tháng, vùng >5% tô nền đỏ nhạt

* **Phần B — Bóc tách:**
  * **Waterfall Chart:** Phân rã tỷ lệ hoàn hàng theo Danh mục → Thời trang chiếm 70% tổng hoàn hàng
  * **Clustered Bar:** Phân rã tiếp theo Lý do hoàn → "Sai size" chiếm 55%, "Chất liệu khác ảnh" chiếm 25%
  * **Scatter Plot:** Tương quan giữa % hoàn hàng vs. Nhà cung cấp → NCC mới có tỷ lệ hoàn cao nhất

* **Phần C — Khuyến nghị:**
  * 🟢 Quick Win: Cập nhật bảng size chuẩn trên toàn bộ kênh bán (Product Team, 1 tuần)
  * 🟢 Quick Win: CSKH xác nhận size trước gửi hàng (CS Team, ngay lập tức)
  * 🔵 Strategic: Thiết lập quy trình QC bắt buộc cho NCC mới (QC Team, 1 tháng)

---

### Nguyên tắc chọn biểu đồ (Tóm tắt nhanh)

| Mục đích truyền tải | Loại biểu đồ | Ghi chú |
| :--- | :--- | :--- |
| **So sánh giữa các nhóm** | Clustered Column / Bar | Hạn chế tối đa màu sắc, sắp xếp giảm dần |
| **Xu hướng theo thời gian** | Line Chart | Bật Markers, Data labels tại cực trị |
| **Cơ cấu / Tỷ trọng** | Donut Chart | Tối đa 5-6 lát cắt, còn lại gộp "Khác" |
| **Tương quan 2 biến** | Scatter Plot | Chia 4 góc phần tư bằng Reference Lines |
| **Phân rã đóng góp** | Waterfall Chart | Cho thấy mỗi phần tử đóng góp +/- bao nhiêu |
| **Chi tiết dữ liệu** | Table / Matrix | Gọn gàng, Data bar, Icon Set, Top N filter |
| **Phân bố tập trung** | Treemap | Khi có quá nhiều danh mục (>10) |

---

## SKILL 4: TIÊU CHUẨN ĐỊNH DẠNG (FORMATTING GUIDE)

### 1. Nguyên tắc bố cục (Layout Grid)
* Áp dụng luồng đọc từ **Trái sang Phải**, **Trên xuống Dưới** (chữ F hoặc chữ Z).
* **Tỷ lệ mỗi Tab:** 10% Slicer (Top), 20% KPI Cards, 50% Charts (Line, Column, Donut), 20% Table và Insight/Recommendations (Bottom).

### 2. Quy chuẩn Hệ màu (Color Palette)
* **Màu chủ đạo (Primary Color - 60%):** Deep Navy (`#0F172A` hoặc `#1E293B`)
* **Màu bổ trợ (Secondary Color - 30%):** Xám nhạt (`#F1F5F9`) cho cards container
* **Màu nhấn (Accent Color - 10%):** Cam ấm (`#F97316` hoặc `#EA580C`)
* **Màu trạng thái:** Xanh lá (`#22C55E`) cho (+) tăng trưởng, Đỏ (`#EF4444`) cho (-) giảm.

### 3. Quy chuẩn Font chữ (Typography)
* **Font:** `Segoe UI` hoặc `Arial`.
* **Tiêu đề Dashboard:** `20pt - 24pt`, Bold, màu Deep Navy/Đen.
* **KPI Cards Value:** `24pt - 32pt`, Bold, tương phản cao.
* **Tiêu đề biểu đồ:** `12pt - 14pt`, Bold, viết HOA.
* **Labels & Trục:** `8pt - 10pt`, Regular, màu xám đậm (`#475569`).

---

## SKILL 5: THIẾT LẬP INSIGHT & KHUYẾN NGHỊ (THEO TAB)

Mỗi Tab đều phải có khung Insight & Khuyến nghị ở phần cuối (Tầng 5). Nội dung mẫu cho từng tab:

### TAB 1 — TỔNG QUAN (OVERVIEW)
* **KPI Cards:** Doanh Thu (`1.714 Tỷ`) | Đơn Hàng (`895`) | AOV (`1.915.000đ`) | Lợi Nhuận Gộp (`553,5 Tỷ`) | Tỷ Suất Lợi Nhuận (`32,29%`)
* **Insight:** Doanh thu tăng trưởng +12.5%, có dấu hiệu đi ngang/giảm nhẹ vào tháng 6 (đặc biệt ở kênh Shopee và ngành Điện tử). Miền Nam chiếm 42% doanh thu.
* **Khuyến nghị:** Đẩy mạnh kênh Website (ROAS tốt). Tập trung ngành Gia dụng và Sức khỏe có biên lợi nhuận cao. Tối ưu chi phí vận chuyển miền Trung.

### TAB 2 — PHÂN TÍCH THỜI GIAN
* **Insight:** Doanh thu đạt đỉnh tháng 5 (hiệu ứng 5.5 Sale), giảm nhẹ tháng 6 do hậu khuyến mãi. Tốc độ tăng trưởng MoM đang giảm dần từ +18% xuống +5%.
* **Khuyến nghị:** Lên kế hoạch campaign mid-month (15.6, 15.7) để duy trì momentum giữa các đợt sale lớn. Không phụ thuộc vào Flash Sale.

### TAB 3 — PHÂN TÍCH SẢN PHẨM
* **Insight:** Ngành Điện tử chiếm 35% DT nhưng tăng trưởng đang bão hòa (+3%). Ngành Gia dụng và Sức khỏe tăng trưởng mạnh (>20%) với biên LNG 35-40%.
* **Khuyến nghị:** Đẩy mạnh ngân sách marketing cho nhóm Hero SKUs ngành Gia dụng/Sức khỏe. Gom bundle sản phẩm Thời trang bán chậm với Hero SKUs.

### TAB 4 — PHÂN TÍCH KHÁCH HÀNG (BẮT BUỘC)
* **KPI Cards:** Số KH Mới | Số KH Hiện Hữu | Tỷ Lệ Tái Mua | Tần Suất Mua
* **Insight:** Churn Rate cao (~65%). Nhóm VIP chiếm 5% khách hàng nhưng góp 40% doanh thu. Tần suất mua trung bình giảm.
* **Khuyến nghị:** Chạy Re-marketing chăm sóc khách hàng tự động sau mua. Thiết lập chính sách VIP đặc quyền cho nhóm KH A, B.

### TAB 5 — PHÂN TÍCH ĐỊA LÝ
* **Insight:** Miền Nam chiếm 42% DT, Miền Trung chỉ 18% nhưng chi phí vận chuyển chiếm 15-20% giá trị đơn. Miền Bắc tăng trưởng ổn định +8%.
* **Khuyến nghị:** Tối ưu logistics Miền Trung (kho trung chuyển Đà Nẵng). Đẩy mạnh digital marketing tại Miền Bắc.

### TAB 6+ — DIAGNOSTIC DEEP-DIVE
* **Insight:** Trình bày chuỗi nguyên nhân (5-Whys) dẫn đến vấn đề gốc rễ.
* **Khuyến nghị:** Phân loại theo ma trận Impact vs. Effort. Gắn trách nhiệm cụ thể cho từng bộ phận.

## SKILL 6: XÂY DỰNG SƯỜN BÁO CÁO PHÂN TÍCH VÀ RÚT RA INSIGHT CHUYÊN NGHIỆP

### 1. Mục tiêu và Ý nghĩa
Báo cáo phân tích (Analytical Report) là sản phẩm đầu ra quan trọng nhất thể hiện năng lực của một Data Analyst (DA). AI Agent khi phân tích dataset cần xuất song song 1 file Markdown làm sườn báo cáo, hướng dẫn người dùng cách trình bày các phát hiện số liệu và đề xuất hành động thực tế.

### 2. Cấu trúc chuẩn của một Báo cáo DA chuyên nghiệp (Sườn Báo Cáo)
Mỗi báo cáo phân tích xuất ra phải tuân thủ nghiêm ngặt cấu trúc gồm 7 phần cốt lõi:
1. **Thông tin chung (Metadata):** Tiêu đề báo cáo, Tác giả (Senior DA), Ngày lập, Phiên bản.
2. **Tóm tắt điều hành (Executive Summary):** 
   - Bối cảnh kinh doanh & Câu hỏi cốt lõi cần giải quyết.
   - Điểm sáng số liệu (Key Highlights - Revenue, Growth, Margin) dưới dạng bullet points.
   - **Thông điệp cốt lõi (Core Takeaway):** Insight quan trọng nhất mà CEO/Ban giám đốc cần lưu ý ngay lập tức.
3. **Phân tích Hiệu suất Tổng quan (Overview Business Performance):**
   - Đánh giá tổng quan các KPI cốt lõi (Doanh thu, Đơn hàng, AOV, Lợi nhuận, Tỷ suất lợi nhuận).
   - So sánh với kỳ trước (% YoY, % MoM) để thấy tốc độ và xu hướng phát triển.
4. **Phân tích lát cắt chuyên sâu (Deep-dive Segmentation Analysis - Nguyên tắc MECE & Pareto 80/20):**
   - **Theo Sản phẩm & Ngành hàng:** Nhóm sản phẩm nào đóng góp nhiều doanh thu/lợi nhuận nhất (Hero products)? Nhóm nào đang suy giảm hoặc tồn kho cao?
   - **Theo Kênh bán hàng:** So sánh hiệu quả giữa các kênh (Shopee, Lazada, Tiktok, Website...), hiệu suất chi phí Marketing (ROAS, CAC - nếu có).
   - **Theo Khách hàng:** Cơ cấu tệp khách hàng (VIP vs. Đại trà, Khách cũ vs. Khách mới), tỷ lệ tái mua hàng (Retention Rate) và tỷ lệ rời bỏ (Churn Rate).
   - **Theo Địa lý:** Thị trường trọng điểm và các khu vực địa lý tiềm năng hoặc đang có dấu hiệu đi xuống.
5. **Phân tích Nguyên nhân & Bóc tách Insight (Root Cause Analysis - Kỹ thuật 5-Whys):**
   - Đi sâu giải thích "Tại sao số liệu biến động?". Không mô tả lại biểu đồ (ví dụ: không ghi "Doanh thu tăng vì tháng 5 bán được nhiều hơn tháng 4", mà phải liên kết với các yếu tố thực tế như: chiến dịch marketing, chương trình khuyến mãi, hành vi người tiêu dùng đổi hướng, sự cố vận hành/giao nhận...).
6. **Đề xuất hành động thực chiến (Actionable Recommendations - Ma trận Impact vs Effort):**
   - **Hành động ngắn hạn (Quick Wins):** Hành động nhanh, tốn ít nguồn lực nhưng mang lại hiệu quả ngay lập tức (Ví dụ: Tối ưu ngân sách ad ở kênh có ROAS thấp).
   - **Chiến lược trung & dài hạn:** Kế hoạch cải tiến sản phẩm, tối ưu chuỗi cung ứng, cải thiện chính sách chăm sóc khách hàng VIP để tăng LTV (Lifetime Value).
   - Phân loại rõ ràng đề xuất gửi tới các bộ phận liên quan (Sales, Marketing, Product, Operations).
7. **Kế hoạch triển khai & Theo dõi (Implementation & Monitoring Plan):**
   - Xác định rõ các chỉ số KPI cần theo dõi để đo lường mức độ thành công của hành động được đề xuất.
   - Tần suất báo cáo nghiệm thu và điều chỉnh chiến lược tiếp theo.

### 3. Quy chuẩn văn phong của Data Analyst chuyên nghiệp
* **Định lượng thay vì định tính:** Không dùng các từ mơ hồ như "doanh thu tăng nhiều", "khách hàng khá hài lòng". Thay vào đó, dùng số liệu cụ thể: "Doanh thu tăng 15.2% MoM", "Tỷ lệ hoàn hàng ở mức 8.4% (vượt ngưỡng an toàn 5.0%)".
* **Liên kết logic (Data Storytelling):** Đảm bảo tính nhất quán từ đầu đến cuối. Số liệu ở phần Tổng quan ➔ Dẫn dắt đến nguyên nhân ở phần Insight ➔ Trực tiếp quyết định hành động ở phần Đề xuất.

---

# PHẦN 3: CHECKLIST TRƯỚC KHI XUẤT BẢN (GOLDEN RULES FOR AGENT)

Quy trình tự kiểm tra 7 bước trước khi xác nhận hoàn thành:
1. **Đúng mục tiêu:** Trả lời được câu hỏi cốt lõi (Doanh số thay đổi ở đâu, tại sao?).
2. **Đúng dữ liệu:** KPI Cards khớp hoàn toàn với tổng số dòng chi tiết dưới bảng, không trùng lặp.
3. **Trình bày:** Nhất quán Font (Segoe UI), hệ màu (Navy/Gray/Orange), không đè chữ/tràn viền.
4. **Tương tác:** Click-to-filter mượt mà, có nút **Reset Filter**.
5. **Kỹ thuật:** Tên Tab rõ ràng khoa học, không có giá trị trống (`Blank()`) lỗi.
6. **Kể chuyện:** Sắp xếp hợp lý: Tổng quan ➔ Chi tiết ➔ Hành động.
7. **Sườn báo cáo:** Đã xuất thêm file `.md` chứa sườn báo cáo phân tích kết quả theo đúng cấu trúc chuyên nghiệp, định hướng đầy đủ các mục tiêu phân tích để người dùng dễ dàng hoàn thiện.
Lưu ý: hiệu quả, xúc tích, giải quyết được các vấn đề mà người dùng yêu cầu