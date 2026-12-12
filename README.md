# GiảiPick · Ứng dụng tổ chức giải Pickleball all-in-one

Trang tĩnh (không cần build), dùng chung Firebase Realtime Database + Auth của project **tamdiephub**, dữ liệu tách riêng ở các nhánh `aio_*`.

| Tệp | Vai trò |
| --- | --- |
| `index.html` | Trang chủ: tài khoản (đăng ký / đăng nhập), **Tạo giải**, danh sách giải, "Giải của tôi", bảng xếp hạng & chấm trình |
| `giai.html?giai=<mã>` | Trang riêng của từng giải (lấy từ trang MLP): thư mời, đăng ký, xét duyệt, chia đội, thể thức, lịch, nhánh đấu, tỷ số trực tiếp, thẻ VĐV, livestream |
| `formats.js` | Các thể thức: MLP cuộn sóng, MLP chuẩn, đôi cố định, chia cặp theo trình, đơn, xoay cặp, vua sân, Thụy Sĩ, loại kép + vòng loại trực tiếp |
| `overlay.html` | Bảng tỷ số trong suốt cho Larix / PRISM |
| `database.rules.json` | Đoạn Rules cần dán vào Firebase |

## Quyền

- **Ai cũng** tạo được tài khoản và tạo giải. Người tạo giải (`aio_events/<mã>/ownerUid`) là **BTC** của giải đó.
- **Trọng tài**: BTC đặt *Mã trọng tài* ở tab Điều hành; trọng tài đăng nhập tài khoản của mình, chọn Trọng tài và nhập mã.
- **Quản trị hệ thống** = `tam_diep_admins/<uid>` (như cũ): duyệt hồ sơ VĐV, điểm trình chung, sửa mọi giải.

## Cài đặt một lần (Firebase Console, project tamdiephub)

1. **Realtime Database → Rules**: dán các nhánh trong `database.rules.json` (từ `aio_events` tới `aio_giai`) vào trong khối `"rules"` hiện có, cạnh các nhánh cũ. Không xóa nhánh cũ. Bấm **Publish**.
2. **Authentication → Sign-in method**: bật **Email/Password** (đã bật cho tài khoản BTC cũ).
3. **Authentication → Settings → Authorized domains**: có sẵn `vehicles.github.io`.

## Dữ liệu

```
aio_events/<mã giải>        thông tin giải (tên, ngày, địa điểm, logo, banner/backdrop, BTC, thể thức, trình tối đa, số suất, hạn ĐK)
aio_giai/<mã giải>/cup       trạng thái giải (đội, trận, tỷ số, thể thức)
aio_giai/<mã giải>/registrations, athlete_edits, edit_proofs, private/athlete_phones
aio_giai/<mã giải>/referees, ref_proofs, private/ref_code
aio_players, aio_edit_requests, aio_private     bảng xếp hạng & chấm trình chung
```
