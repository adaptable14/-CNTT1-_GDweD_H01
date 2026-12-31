# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 11
- **Họ tên:Hà Duy Mạnh**
- **Lớp:CNTT1**
- **Link repository:https://github.com/adaptable14/-CNTT1-_GDweD_H01/tree/main**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):chatgpt**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:https://chatgpt.com/share/6b360a3a-3824-83ec-809c-e49b0465e2e8**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file maytra/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 2 / 3 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |Dòng 8: align-items: center; |Dưới 768px, các phần tử Header bị căn giữa, không kéo hết chiều ngang. |Đổi thành align-items: stretch; |
| 2 |Dòng 46: flex-basis: 48%; |Từ 768px, chỉ hiển thị 2 thẻ mỗi hàng thay vì 3 thẻ. |Đổi thành flex-basis: 31%; |
| 3 |Dòng 57: flex-basis: 33.33%; |Từ 1024px, chỉ hiển thị 3 thẻ mỗi hàng thay vì 4 thẻ. |Đổi thành flex-basis: 23%; |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |2 |164.68px |Không |
| 768px |3 |228.16px|Không |
| 1280px |4 |276px |Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
