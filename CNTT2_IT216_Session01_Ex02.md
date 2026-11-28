# Bài 2: Thiết kế tính năng "Đặt lại đơn cũ"

## Bước 1: Tính tiền

- **Cơm gà:** 2 phần × 48.000đ = 96.000đ. Mình dùng giá mới hôm nay, không dùng giá cũ 45.000đ.
- **Nước cam:** 1 ly × 20.000đ = 20.000đ.
- **Trà đá:** hết hàng nên bị loại, không tính tiền.
- **Tiền món:** 96.000đ + 20.000đ = **116.000đ**.
- **Phí giao:** đặt lúc 14:00 là giờ thường nên không có phụ phí. Phí giao chuẩn là 22.000đ.
- **Giảm phí giao:** tiền món 116.000đ ≥ 100.000đ nên được giảm 15.000đ. Phí giao còn 22.000đ − 15.000đ = 7.000đ.
- **Tổng thanh toán:** 116.000đ + 7.000đ = **123.000đ**.

## Bước 2: User flow 
<img width="445" height="468" alt="image" src="https://github.com/user-attachments/assets/2e71d397-b790-4658-a170-964b4b1a80b1" />

## Bước 3: Wireframe màn hình "Xem lại giỏ" (đen, trắng, xám, chữ tiếng Việt)

```
┌──────────────────────────────────────┐
│  ←   Xem lại giỏ                     │
├──────────────────────────────────────┤
│  (!) Trà đá đã hết hàng và đã được   │
│      gỡ khỏi giỏ.                    │
├──────────────────────────────────────┤
│  [ ảnh X ]  Cơm gà                   │
│             45.000đ (gạch ngang)     │
│             48.000đ (giá mới)        │
│             Số lượng: 2              │
├──────────────────────────────────────┤
│  [ ảnh X ]  Nước cam        20.000đ  │
│             Số lượng: 1              │
├──────────────────────────────────────┤
│  Tiền món                 116.000đ   │
│  Phí giao hàng             22.000đ   │
│  Giảm phí giao hàng       −15.000đ   │
│  Tổng thanh toán          123.000đ   │
├──────────────────────────────────────┤
│  [        Thanh toán 123.000đ      ] │
│  [ Trợ giúp ]                        │
└──────────────────────────────────────┘
```

**Giải thích theo nguyên tắc:**
- **Heuristic #1 (Hệ thống cho biết trạng thái):** có thông báo rõ là trà đá đã hết hàng nên đã bị gỡ khỏi giỏ.
- **Heuristic #10 (Trợ giúp và tài liệu):** có nút "Trợ giúp" để khách hỏi khi không hiểu đơn của mình.
- Giá cũ được gạch ngang và giá mới được ghi rõ, để khách biết đã thay đổi.
