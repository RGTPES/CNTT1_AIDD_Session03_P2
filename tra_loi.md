# Trả lời bài S03-P2: Hai yêu cầu, một việc

## 1. Chấm từng phần của hai yêu cầu theo bảng kiểm lại (Lesson 02)

### 1.1. Yêu cầu của Nam (`ban_nam`)

| Phần của khung | Đánh giá | Câu trong yêu cầu làm căn cứ quyết định |
|---|---|---|
| **Mục tiêu** | **Yếu** | `"Cho lệnh chạy nhận ngày kiểu 11/12/2026, chị Linh quen gõ vậy."` — Chỉ nêu mong muốn sơ lược, không nói rõ là **nhận thêm** hay **thay thế** dạng ngày cũ, không nêu dạng ngày/tháng 1 chữ số (`1/12/2026`). |
| **Bối cảnh** | **Thiếu** | Không có câu nào nêu tệp đọc ngày (`src/app.js`), giờ báo cáo (`17:00`), và đặc biệt thiếu hoàn toàn **bối cảnh ngoài code** (lịch nhắc tự động chạy `node src/app.js 2026-12-11` mỗi chiều thứ Sáu). |
| **Ràng buộc** | **Thiếu** | Không có câu nào giới hạn phạm vi tệp sửa, không yêu cầu giữ dạng ngày cũ `YYYY-MM-DD`, không yêu cầu giữ nguyên test. |
| **Tiêu chí hoàn thành** | **Thiếu** | Không có bất kỳ lệnh chạy kiểm chứng hay kết quả mong đợi nào. |

### 1.2. Yêu cầu của Hà (`ban_ha`)

| Phần của khung | Đánh giá | Câu trong yêu cầu làm căn cứ quyết định |
|---|---|---|
| **Mục tiêu** | **Có** | `"Mục tiêu: Lệnh chạy báo cáo nhận thêm ngày dạng ngày/tháng/năm (ví dụ 11/12/2026), để chị Linh gõ đúng thói quen, không phải đổi sang 2026-12-11."` — Nêu rõ việc cần làm (**nhận thêm**) và lý do nghiệp vụ, tuy nhiên chỉ đưa ví dụ 2 chữ số (`11/12/2026`), chưa nói rõ trường hợp ngày/tháng 1 chữ số (`1/12/2026`). |
| **Bối cảnh** | **Có** | `"Bối cảnh: Ngày được đọc ở src/app.js, giờ báo cáo cố định 17:00. Lịch nhắc tự động của nhóm vẫn chạy node src/app.js 2026-12-11 mỗi chiều thứ Sáu."` — Nêu đầy đủ cả bối cảnh trong code lẫn bối cảnh ngoài code (lịch nhắc tự động). |
| **Ràng buộc** | **Yếu** | `"Ràng buộc: Chỉ sửa src/app.js. Giữ dạng ngày cũ. Không sửa test, đừng làm gì thừa."` — Đã có phạm vi tệp và giữ dạng cũ, nhưng cụm `"đừng làm gì thừa"` là yêu cầu chung chung, không kiểm chứng được; đồng thời thiếu quy định cho ngày/tháng 1 chữ số (`1/12/2026`) và cách xử lý ngày không hợp lệ. |
| **Tiêu chí hoàn thành** | **Yếu** | `"Tiêu chí hoàn thành: - node src/app.js 11/12/2026: in giống hệt node src/app.js 2026-12-11. - node src/app.js 2026-12-11: giống bản lưu. - npm test: # pass 4, # fail 0."` — Các lệnh đều chạy được và kiểm được lệnh cũ báo cáo chung, nhưng còn thiếu tiêu chí cho ngày/tháng 1 chữ số (`node src/app.js 1/12/2026`) và lệnh báo cáo riêng theo người (`node src/app.js 11/12/2026 Nam`). |

---

## 2. Kết quả chạy thật trên `ban_nam` và `ban_ha`

| Lệnh | `ban_nam` | `ban_ha` |
|---|---|---|
| `node src/app.js 11/12/2026` | **Đạt** (mã thoát `0`): `Báo cáo tuần đến 11/12/2026`, `Tổng số việc: 7`, `Đã xong: 1`, `Quá hạn: 4` (`Nam: 2`, `An: 1`, `Bình: 0`, `Hà: 0`, `Chưa giao: 1`), `Sắp đến hạn`: `- Chuẩn bị demo · Bình · 14/12` | **Đạt** (mã thoát `0`): in giống hệt `ban_nam` và giống hệt `node src/app.js 2026-12-11` (`Báo cáo tuần đến 11/12/2026`, `Tổng số việc: 7`, `Đã xong: 1`, `Quá hạn: 4`, sắp đến hạn `- Chuẩn bị demo · Bình · 14/12`) |
| `node src/app.js 2026-12-11` | **Lỗi** (mã thoát `0` nhưng sai dữ liệu): `Báo cáo tuần đến Invalid Date`, `Tổng số việc: 7`, `Đã xong: 1`, `Quá hạn: 6` (`Nam: 2`, `An: 1`, `Bình: 1`, `Hà: 1`, `Chưa giao: 1`), `Sắp đến hạn`: trống | **Đạt** (mã thoát `0`): `Báo cáo tuần đến 11/12/2026`, `Tổng số việc: 7`, `Đã xong: 1`, `Quá hạn: 4` (`Nam: 2`, `An: 1`, `Bình: 0`, `Hà: 0`, `Chưa giao: 1`), `Sắp đến hạn`: `- Chuẩn bị demo · Bình · 14/12` |
| `npm test` | `# tests 4`, `# pass 4`, `# fail 0` (mã thoát `0`) | `# tests 4`, `# pass 4`, `# fail 0` (mã thoát `0`) |
| `node src/app.js 1/12/2026` | **Lỗi** (mã thoát `0` nhưng sai dữ liệu): `Báo cáo tuần đến Invalid Date`, `Tổng số việc: 7`, `Đã xong: 1`, `Quá hạn: 6` (`Nam: 2`, `An: 1`, `Bình: 1`, `Hà: 1`, `Chưa giao: 1`), `Sắp đến hạn`: trống | **Lỗi** (mã thoát `0` nhưng sai dữ liệu): `Báo cáo tuần đến Invalid Date`, `Tổng số việc: 7`, `Đã xong: 1`, `Quá hạn: 6` (`Nam: 2`, `An: 1`, `Bình: 1`, `Hà: 1`, `Chưa giao: 1`), `Sắp đến hạn`: trống |
| `node src/app.js 11/12/2026 Nam` | **Đạt** (mã thoát `0`): `Báo cáo tuần của Nam đến 11/12/2026`, `Quá hạn: 2`, `- Gửi báo cáo tuần · Nam · 09/12`, `- Sửa lỗi đăng nhập · Nam · 10/12`, `Sắp đến hạn (thứ Bảy – thứ Hai):` (trống) | **Đạt** (mã thoát `0`): `Báo cáo tuần của Nam đến 11/12/2026`, `Quá hạn: 2`, `- Gửi báo cáo tuần · Nam · 09/12`, `- Sửa lỗi đăng nhập · Nam · 10/12`, `Sắp đến hạn (thứ Bảy – thứ Hai):` (trống) |

### Nguyên văn đầu ra chạy thật (trích kiểm chứng hai lỗi)

- `ban_nam` khi chạy `node src/app.js 2026-12-11` và cả hai bản khi chạy `node src/app.js 1/12/2026`:

```text
Báo cáo tuần đến Invalid Date
Tổng số việc: 7
Đã xong: 1
Quá hạn: 6
Việc trễ theo người:
- Nam: 2
- An: 1
- Bình: 1
- Hà: 1
- Chưa giao: 1
Sắp đến hạn (thứ Bảy – thứ Hai):
```

- `ban_ha` khi chạy `node src/app.js 11/12/2026` và `node src/app.js 2026-12-11`:

```text
Báo cáo tuần đến 11/12/2026
Tổng số việc: 7
Đã xong: 1
Quá hạn: 4
Việc trễ theo người:
- Nam: 2
- An: 1
- Bình: 0
- Hà: 0
- Chưa giao: 1
Sắp đến hạn (thứ Bảy – thứ Hai):
- Chuẩn bị demo · Bình · 14/12
```

- Cả `ban_nam` và `ban_ha` khi chạy `node src/app.js 11/12/2026 Nam`:

```text
Báo cáo tuần của Nam đến 11/12/2026
Quá hạn: 2
- Gửi báo cáo tuần · Nam · 09/12
- Sửa lỗi đăng nhập · Nam · 10/12
Sắp đến hạn (thứ Bảy – thứ Hai):
```

---

## 3. Phân tích từng lỗi: phần nào của khung chặn được và yêu cầu nào đã chặn

| Lỗi tìm được | Nguyên nhân trong mã | Phần của khung chặn được lỗi | Yêu cầu nào đã chặn |
|---|---|---|---|
| **Lỗi 1:** Lệnh cũ `node src/app.js 2026-12-11` ra `Invalid Date`, `Quá hạn: 6` (làm hỏng lịch nhắc tự động chiều thứ Sáu) | `ban_nam/src/app.js` luôn cắt `date.split('/')`, khi nhận `2026-12-11` thì `m` và `y` là `undefined`, tạo ra `new Date("undefined-undefined-2026-12-11T17:00:00")` -> `Invalid Date`. `npm test` vẫn `4/4` qua vì test không chạy `src/app.js`. | **Bối cảnh** (nêu rõ lịch nhắc tự động vẫn chạy `2026-12-11`), **Ràng buộc** (`Giữ dạng ngày cũ`), và **Tiêu chí hoàn thành** (chạy lại lệnh cũ `node src/app.js 2026-12-11` so với bản lưu). | **Yêu cầu của Hà** đã chặn được (`ban_ha` kiểm tra `if (!text.includes('/')) return text;`). **Yêu cầu của Nam** không chặn được. |
| **Lỗi 2:** Ngày/tháng 1 chữ số `node src/app.js 1/12/2026` ra `Invalid Date`, `Quá hạn: 6` ở cả hai bản | Cả `ban_nam/src/app.js` và `ban_ha/src/app.js` đều ghép thẳng `` `${y}-${m}-${d}T17:00:00` `` thành `"2026-12-1T17:00:00"` mà không đệm `0` (`padStart(2, '0')`). Chuẩn ISO-8601 trong `new Date(...)` yêu cầu tháng và ngày đủ 2 chữ số nên trả về `Invalid Date`. | **Ràng buộc** (quy định rõ nhận ngày/tháng 1 hoặc 2 chữ số và cách xử lý ngày sai thay vì im lặng in `Invalid Date`) và **Tiêu chí hoàn thành** (có lệnh chạy thử ngày 1 chữ số `node src/app.js 1/12/2026`). | **Chưa yêu cầu nào chặn được** — cả Nam lẫn Hà đều để lọt lỗi này dù bản của Hà đã có đủ 4 phần khung. |

*(Ghi chú thêm: lệnh `node src/app.js 11/12/2026 Nam` chạy đúng ở cả hai bản vì không ai sửa tham số `name`, nhưng vì Hà chưa đưa lệnh báo cáo riêng vào **Tiêu chí hoàn thành** nên nếu agent vô tình sửa hỏng việc đọc tham số thứ hai thì yêu cầu của Hà cũng không tự phát hiện ra.)*

---

## 4. Bổ sung vào yêu cầu của Hà (đúng 3 dòng) và giải thích

### 3 dòng viết thêm vào yêu cầu của Hà

1. *(Thêm vào mục **Ràng buộc**)*:
   `- Nhận cả ngày và tháng 1 hoặc 2 chữ số (ví dụ 1/12/2026, 01/12/2026); nếu ngày sai dạng hoặc không có thật thì báo lỗi và thoát mã khác 0, không in "Invalid Date".`
2. *(Thêm vào mục **Tiêu chí hoàn thành**)*:
   `- node src/app.js 1/12/2026: in giống hệt node src/app.js 2026-12-01.`
3. *(Thêm vào mục **Tiêu chí hoàn thành**)*:
   `- node src/app.js 11/12/2026 Nam: in giống hệt node src/app.js 2026-12-11 Nam.`

### Giải thích vì sao cần từng dòng

- **Dòng 1 (Ràng buộc):** Chặn trực tiếp **Lỗi 2** bằng cách nói rõ người dùng Việt Nam có thể gõ ngày hoặc tháng 1 chữ số (`1/12/2026`, `5/1/2026`), buộc agent đệm số `0` trước khi tạo `Date`; đồng thời quy định cách xử lý khi ngày không hợp lệ để ứng dụng không im lặng in `Invalid Date` với số việc quá hạn sai (`Quá hạn: 6`).
- **Dòng 2 (Tiêu chí hoàn thành):** Biến ràng buộc ở dòng 1 thành một **tiêu chí chạy được** (Lesson 02). Khi chạy `node src/app.js 1/12/2026` và so với `node src/app.js 2026-12-01`, lỗi `Invalid Date` của `ban_ha` sẽ lộ ra ngay trước khi nghiệm thu.
- **Dòng 3 (Tiêu chí hoàn thành):** Bổ sung kiểm chứng cho **lệnh cũ báo cáo riêng theo người** (Lesson 04), bảo đảm thay đổi ở `src/app.js` hoạt động đúng cho cả hai chế độ (báo cáo chung và báo cáo riêng có tham số `[tên]`).
