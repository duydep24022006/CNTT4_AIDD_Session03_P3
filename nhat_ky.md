# Nhật ký phản biện bản agent giao (P3)

Việc giao: (a) phần `Việc chưa giao:` cuối báo cáo chung, mỗi việc chưa xong và chưa có người một dòng `- tên việc · ngày hạn`; (b) báo cáo riêng, phần trống ghi `- Không có việc nào`. Ràng buộc: chỉ sửa `src/report.js`, giữ mọi dòng cũ, không sửa test.

Commit `2857248` là bản agent giao (chưa sửa), `220bf02` thêm `test/giang_vien.test.js`. Số dòng bên dưới tính theo `src/report.js` ở bản agent giao (`git diff HEAD~1` trên commit `2857248`), trừ khi ghi khác.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `package.json` dòng 3: `"test": "node --test test/report.test.js"` | Loại bỏ | Ngoài phạm vi (chỉ được sửa `src/report.js`). Đổi lệnh test để chỉ chạy `report.test.js`, làm bỏ qua `filters.test.js` và test của giảng viên, nên "test đều qua" chỉ là 3/3 | `npm test` → `tests 3, pass 3`; `node --test` → `tests 7, pass 5, fail 2`. Đã trả về `"node --test"` (`git checkout 73f5642 -- package.json`) |
| `src/report.js` dòng 21–22: comment và `dm` thêm `/${s.slice(0, 4)}` (ghi năm) | Loại bỏ | Ngoài phạm vi, làm đổi dòng cũ của cả hai báo cáo (`14/12` → `14/12/2026`), vi phạm "giữ mọi dòng cũ"; còn làm hỏng định dạng `- tên việc · ngày hạn` mà test đòi | `node src/app.js 2026-12-11 \| diff ban_luu.txt -` → `< - Chuẩn bị demo · Bình · 14/12` / `> ... 14/12/2026`; báo cáo riêng của Nam: `09/12` → `09/12/2026`. Test `phần Việc chưa giao ở cuối` fail |
| `src/report.js` dòng 27: `const free = tasks.filter(t => !t.owner)...` | Sửa | Thiếu điều kiện "chưa xong": việc đã xong mà chưa có người vẫn bị ghi. Sửa thành `tasks.filter(t => !t.done && !t.owner)` (dòng 26 bản cuối) | Test `Việc chưa giao: không ghi việc đã xong` fail ở bản agent; sau khi sửa `node --test` → pass |
| `src/report.js` dòng 37–38: `'Việc chưa giao:'`, `...free` cuối mảng báo cáo chung | Giữ | Đúng việc (a): phần mới đặt ở cuối, không đổi dòng nào cũ | Sau khi sửa: `node src/app.js 2026-12-11 \| diff ban_luu.txt -` chỉ in `12a13,14` / `> Việc chưa giao:` / `> - Cập nhật thư viện · 10/12` |
| `src/report.js` dòng 46–47: `const soon = ...filter(t => t.owner === name)`, `const none = ['- Không có việc nào']` | Giữ | Đúng việc (b), gom danh sách sắp đến hạn vào một biến để kiểm tra trống, không đổi kết quả cũ | Test `báo cáo riêng của Nam: phần Sắp đến hạn trống ghi Không có việc nào` pass |
| `src/report.js` dòng 51 và 53: `...(g.late.length ? g.late.map(line) : none)`, `...(soon.length ? soon.map(line) : none)` | Giữ | Đúng tiêu chí "phần trống ghi `- Không có việc nào`" cho cả phần Quá hạn và Sắp đến hạn; chỉ thêm dòng khi phần trống, dòng cũ giữ nguyên | So với commit gốc `73f5642`: Nam chỉ thêm `5a6` / `> - Không có việc nào`; Bình chỉ thêm `2a3` / `> - Không có việc nào`, dòng `- Chuẩn bị demo · Bình · 14/12` giữ nguyên |
| Toàn bộ sau khi sửa | Giữ | Chỉ `src/report.js` thay đổi so với gốc (ngoài tệp test mới thêm), mọi dòng cũ còn nguyên | `npm test` → `tests 7, pass 7, fail 0`; `git diff 73f5642 --stat` → chỉ `src/report.js`, `test/giang_vien.test.js` |

Số lượt gửi Claude Code: 0 (tự sửa, không gửi lượt nào).
