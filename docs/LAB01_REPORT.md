# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** Hoang Duy Hieu 
**Lớp:** CNTT18-04 
**Mã sinh viên:** 1871020241  
**Dữ liệu:** `transactions_demo.csv` (dữ liệu giả lập)

## 1. Làm sạch và tạo giỏ hàng

- Số dòng trước/sau làm sạch: **152 / 149**; loại **3 dòng**. Một dòng thuộc hóa đơn hủy `C600041` và có số lượng âm; một dòng có đơn giá bằng 0; một dòng thuộc France, ngoài phạm vi United Kingdom đã chọn. Hóa đơn hủy và số lượng/đơn giá không dương không đại diện cho giao dịch bán hợp lệ; lọc quốc gia giúp giữ phạm vi phân tích nhất quán.
- Sau lọc còn **40 hóa đơn**. Ma trận basket có kích thước **40 × 9** (hóa đơn × sản phẩm).
- Mỗi hàng là một hóa đơn; mỗi cột là một sản phẩm. `1` nghĩa là sản phẩm xuất hiện trong hóa đơn, `0` nghĩa là không xuất hiện. Số lượng mua không được giữ trong ma trận nhị phân.

Năm hàng đầu của basket:

| InvoiceNo | Apples | Bread | Butter | Coffee | Cookies | Eggs | Milk | Rice | Tea |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 600001 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| 600002 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 |
| 600003 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| 600004 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 600005 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Ví dụ, hóa đơn `600002` có Bread, Butter, Cookies và Tea; các mặt hàng còn lại không xuất hiện.

## 2. Năm luật kết hợp đáng chú ý

Các luật lấy từ lần chạy `MIN_SUPPORT = 0.10`, `MIN_CONFIDENCE = 0.30`, `MAX_LEN = 3`.

| STT | Nếu mua | Thì thường mua | Support | Confidence | Lift |
|---:|---|---|---:|---:|---:|
| 1 | Coffee | Milk | 0.250 | 1.000 | 3.077 |
| 2 | Rice | Eggs | 0.200 | 0.800 | 4.000 |
| 3 | Butter | Bread | 0.350 | 1.000 | 2.000 |
| 4 | Tea | Cookies | 0.700 | 0.875 | 1.250 |
| 5 | Bread và Tea | Eggs | 0.200 | 0.500 | 2.500 |

## 3. Thử thay đổi min_support

| min_support | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | 70 | 211 |
| 0.20 | 35 | 84 |

**Nhận xét:** tăng `min_support` khiến các tập xuất hiện trong ít hóa đơn hơn bị loại. Vì luật được sinh từ các tập mục phổ biến, số tập đủ điều kiện giảm từ 70 còn 35 và số luật giảm từ 211 còn 84. Mẫu chỉ có 40 hóa đơn nên một hóa đơn tương ứng 2.5% support; kết quả nhạy với dữ liệu nhỏ.

Luật **Tea → Cookies** có confidence **0.875** nhưng lift chỉ **1.25**. Cookies vốn đã xuất hiện trong 70% hóa đơn, nên confidence cao không đồng nghĩa với mức liên hệ vượt trội; cần xem lift cùng support và confidence.

## 4. Diễn giải 2 luật

- **Coffee → Milk:** trong mẫu này, các hóa đơn có Coffee đều có Milk (confidence 1.00); hai mặt hàng cùng xuất hiện trong 25% hóa đơn. Lift 3.077 cho thấy mức đồng xuất hiện cao hơn nền độc lập trong mẫu, không chứng minh Coffee làm khách mua Milk.
- **Rice → Eggs:** 80% hóa đơn có Rice cũng có Eggs; cặp này xuất hiện trong 20% hóa đơn và lift bằng 4.00. Đây là quan hệ đồng xuất hiện quan sát được, không phải quan hệ nhân quả.

## 5. Đề xuất và giới hạn

- **Đề xuất:** thử trưng bày Bread cạnh Butter hoặc gợi ý Butter khi khách chọn Bread; luật Butter → Bread có support 0.35, confidence 1.00 và lift 2.00 trong mẫu.
- **Điều kiện áp dụng:** xem đây là thử nghiệm nhỏ trên nhóm cửa hàng/thời gian giới hạn, theo dõi doanh số và biên lợi nhuận trước khi mở rộng; kiểm tra lại bằng dữ liệu bán hàng thực tế.
- **Hạn chế:** dữ liệu demo giả lập và chỉ có 40 hóa đơn, nên luật có thể không phản ánh khách hàng thực. Basket không chứa thông tin định danh/đặc điểm khách hàng; luật kết hợp chỉ phản ánh đồng xuất hiện, không chứng minh nguyên nhân.

**Tệp kết quả:** `data/processed/cleaned_transactions.csv`, `data/processed/basket_bool.csv`, `data/processed/association_rules.csv`.