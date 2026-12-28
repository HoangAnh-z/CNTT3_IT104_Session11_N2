### 1. Chiều cao phần đầu trang**

| Màn hình | Chiều cao |
| --- | --- |
| 390 px | 167.99 px |
| 768 px | 113.59 px |
| 1024 px | 72 px |
| 1280 px | 72 px |

### 2. Bề rộng nhỏ nhất để ba khối nằm một hàng (từ 768 px)

**Bề rộng nhỏ nhất:** 794 px

**Vì sao số đó khác 768 ?**
- Số này khác 768 vì 768 px chỉ là mốc chuyển header sang xếp hàng ngang, còn ba khối có vừa một hàng hay không phụ thuộc vào bề rộng nội dung của chúng
- Từ 768 đến 793 px không đủ chỗ cho tổng này, nên flex-wrap: wrap đẩy menu xuống dòng. Từ 794 px ba khối mới nằm gọn một hàng.