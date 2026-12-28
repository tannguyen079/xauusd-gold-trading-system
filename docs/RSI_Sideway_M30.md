# Chiến lược giao dịch XAUUSD theo RSI — Thị trường Sideway (50–60 giá/ngày)

Tệp chỉ báo: `XAUUSD_RSI_Sideway.pine` (Pine Script v6 — **mở trên khung M30**).

> **Nguyên tắc**: Chỉ sử dụng duy nhất chỉ báo **RSI sẵn có** (khung M30) kết hợp **dữ liệu giá thuần (OHLC)** — **không** thêm ADX, EMA, MA, ATR hay bất kỳ chỉ báo kỹ thuật nào khác.

## 1. Điều kiện thị trường (giá thuần H4 / H1 & biên độ ngày)

Chỉ xét tín hiệu khi **đồng thời** thỏa mãn (có nút `inpUseSidewayFilter` để bật/tắt nhanh):
- **H4 đi ngang**: trong `12` nến H4 gần nhất (48h), biên độ `≤ 100 giá` và độ lệch ròng `|Close - Open| ≤ 65% × Range` (giá không chạy thẳng 1 chiều).
- **H1 đi ngang**: trong `24` nến H1 gần nhất (24h), biên độ `≤ 75 giá` và độ lệch ròng `|Close - Open| ≤ 65% × Range`.
- **Biên độ ngày**: ngày hiện tại chưa vượt `60 giá` (`inpDayRangeMax = 60.0`). Tùy chọn lọc thêm ngày hôm trước (`inpUsePrevDayRange`) mặc định `false` để tránh khóa cả ngày chỉ vì hôm qua vượt 60 giá.

## 2. Quy tắc vào lệnh (RSI tính theo khung M30)

- **BUY**:
  1. Đợi nến M30 đóng có **`20 < RSI(14) < 30`**.
  2. Chờ **2–3 nến M30 xanh ổn định** (mặc định `inpConfirmBars = 2`, biên độ mỗi nến `≤ 25 giá`, không phá sâu dưới đáy chờ quá `8.0 giá`).
  3. Nếu RSI rơi xuống `≤ 20` (đà xả quá mạnh) hoặc quá `6` nến M30 chưa xác nhận → hủy chờ.
- **SELL**:
  1. Đợi nến M30 đóng có **`70 < RSI(14) < 80`**.
  2. Chờ **2–3 nến M30 đỏ ổn định** (biên độ mỗi nến `≤ 25 giá`, không phá vượt đỉnh chờ quá `8.0 giá`).
  3. Nếu RSI vọt lên `≥ 80` (đà tăng phá mạnh) hoặc quá `6` nến M30 chưa xác nhận → hủy chờ.

> **Lý do dùng cơ chế "chờ xác nhận" (state machine)**: khi 2–3 nến M30 đảo màu hoàn tất, RSI thực tế thường đã bật lên trên 30 (hoặc hạ xuống dưới 70). Code ghi nhớ trạng thái từ lúc RSI chạm đúng vùng `20–30` / `70–80`, tránh bỏ lỡ đúng điểm đảo chiều theo quy tắc giao dịch thực tế.

## 3. SL / TP / BE & quản lý vốn (giữ như hệ thống cũ)

- **SL**: `35 giá` (khuyến nghị 30–40).
- **TP**: `55 giá` (khuyến nghị 50–60).
- **BE (dời SL về Entry)**: khi giá chạy lãi `35 giá` (30–40).
- **Giới hạn**: tối đa `2 setup SL / ngày`, tối đa `2 lệnh / ngày`, nghỉ `4 nến` sau khi đóng lệnh.
- **Lịch giao dịch (UTC+7)**: T2/T3 từ `14:00`, T4/T5 từ `07:00`, T6 `07:00–18:00`, đóng lệnh cuối ngày từ `23:00`, tùy chọn chặn & thoát lệnh trước tin mạnh 1 giờ (`inpUseNewsBlock`).

## 4. Hiển thị mặc định & cách cài

- Mặc định chỉ hiển thị **nhãn lệnh vào** (`BUY RSI (26.4)` / `SELL RSI (74.2)` kèm `E`, `SL`, `TP`). Đường Entry/SL/TP/BE, đường đỉnh/đáy ngày, nền trạng thái, Dashboard và nhãn thoát lệnh đều tắt mặc định (`false`), có thể bật lại trong **Cài đặt → Inputs**.
- Khi dùng trên TradingView: **khuyến nghị mở trực tiếp khung M30** để RSI và nến xác nhận khớp chính xác nhất (nếu mở khung lớn hơn M30, Dashboard sẽ cảnh báo).
