# Gold Trading System XAUUSD (Pine Script v6)

Chỉ báo TradingView Pine Script v6 bám sát bộ quy tắc trong `GoldTradingSystem.txt` dành cho XAUUSD (khuyến nghị khung **M30** hoặc **H1**).

## Cấu trúc thư mục

- `XAUUSD_GoldTradingSystem.pine` — Chỉ báo TradingView chính (VGT + RSI + Setup 9.1/9.2/9.3)
- `XAUUSD_RSI_Sideway.pine` — Chỉ báo giao dịch theo **RSI M30 cho thị trường sideway 50–60 giá/ngày** (xem [docs/RSI_Sideway_M30.md](docs/RSI_Sideway_M30.md))
- `GoldTradingSystem.txt` — Tài liệu quy tắc hệ thống giao dịch gốc
- `docs/RSI_Sideway_M30.md` — Quy tắc chi tiết chiến lược RSI Sideway khung M30

## Tính năng chính

- **3 setup vào lệnh (Mục 9)**:
  - **9.1 Thuận xu hướng**: H4/D1 cùng chiều, sóng H1 ≥ 50 giá, hồi 38%–62% về vùng VGT kèm nến xác nhận lực / pin bar.
  - **9.2 Ngược xu hướng**: RSI H1 quá mua/quá bán + mẫu 3 nến H1 chững lại (`c3` chững, `c2` không phá đỉnh/đáy quá 1.0 giá, `c1` không vượt đỉnh/đáy và đổi màu rõ).
  - **9.3 Sideway sau biến động mạnh**: sau nhịp sập/tăng ≥ 100 giá (phiên Âu–Mỹ từ 14h UTC+7), vùng biên hẹp `min(25%, 30 giá)`, nến H1 ổn định và mặc định chờ nến đảo chiều (`inp93ConfirmReversal = true`).
- **Vùng Giá Trị (VGT - Mục 8.2)**: lưu 8 mốc pivot đỉnh/đáy mỗi phía và hỗ trợ thêm vùng 3 nến dằn co biên độ hẹp (`inpUseConsolVgt = true`).
- **Lịch & quản lý rủi ro (UTC+7)**:
  - T2/T3 từ 14:00, T4/T5 từ 07:00, T6 từ 07:00–18:00, đóng lệnh cuối ngày từ 23:00.
  - Dừng giao dịch sau **2 setup SL / ngày** (Mục 6), tối đa **2 lệnh / ngày**, nghỉ tối thiểu **4 nến** sau khi đóng lệnh.
  - Tùy chọn chặn và **tự đóng lệnh trước tin mạnh 1 giờ** (`inpUseNewsBlock`).
- **Hiển thị tối giản mặc định**: chỉ bật nhãn lệnh vào (`inpShowEntryLabels = true`: `BUY` / `SELL` + `E`, `SL`, `TP`). Toàn bộ hiển thị phụ (`inpShowZones`, `inpShowLevels`, `inpShowBg`, `inpShowDash`, `inpShowExitLabels`, `inpShowBEInLabel`) mặc định `false` và có thể bật/tắt bất kỳ lúc nào trong **Cài đặt → Inputs**.

## Cách cài đặt trên TradingView

1. Mở biểu đồ **XAUUSD** khung **M30** hoặc **H1**.
2. Mở **Pine Editor**, dán toàn bộ nội dung `XAUUSD_GoldTradingSystem.pine` rồi bấm **Save** → **Add to chart**.
3. Khi cập nhật code mới: xóa chỉ báo cũ rồi thêm lại (hoặc mở **Settings → Defaults → Reset settings**) để áp dụng đúng các mặc định mới.

## Lưu ý

- Dữ liệu H1/H4/D1 dùng `lookahead_on` kết hợp nến đã đóng `[1]` và kiểm tra `barstate.isconfirmed` để tránh repaint.
- Chỉ báo phục vụ theo dõi tín hiệu theo quy tắc cá nhân, không phải khuyến nghị tài chính.
