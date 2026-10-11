# Kho ảnh Bách khoa thư Sinh giới

Chỉ chứa **ảnh poster đã nén cho web**, phục vụ qua GitHub Pages tại:

```
https://bsykienv2.github.io/bachkhoasinhvat-anh/<mã loài>-<cỡ>.webp
```

## Ba cỡ ảnh

| Hậu tố | Kích thước | Dùng ở đâu |
|---|---|---|
| `-grid` | 260 px | Lưới loài nhúng trong bài học LMS KHTN |
| `-thumb` | 560 px | Thẻ loài trên trang Bách khoa thư |
| `-full` | 1400 px | Khung phóng to của cả hai trang |

## Kho này sinh ra từ đâu

Ảnh được tạo bởi `tools/build-image-assets.js` trong kho mã nguồn chính
[bachkhoasinhvat](https://github.com/bsykienv2/bachkhoasinhvat), từ poster gốc
PNG trên máy. **Không sửa ảnh trực tiếp ở đây** — sửa poster gốc rồi chạy lại
công cụ.

## Vì sao tách riêng

Vercel tính dung lượng theo từng bản triển khai và giữ 3 bản mỗi dự án. Để ảnh
chung với mã nguồn khiến mỗi lần đăng tốn thêm ~300 MB, làm đầy hạn mức 10 GB
của cả tài khoản. Tách ra đây thì thư viện phình bao nhiêu cũng không ảnh hưởng
Vercel.

## Lưu ý

- Kho phải để **Public** — GitHub Pages miễn phí không chạy với kho riêng tư.
- Tệp `.nojekyll` là **bắt buộc**, không được xoá.
- Mã loài (phần trước dấu gạch cuối) **không bao giờ đổi** — hai trang web và
  các liên kết đã chia sẻ cho học sinh đều dựa vào nó.
