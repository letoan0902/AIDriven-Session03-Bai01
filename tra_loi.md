# P4. Lời báo và bằng chứng trong một phiên

Mức AI: AI-0 (tự đọc phiên, tự chạy lệnh; không nhờ AI). Bài Phân tích Session 03.

Repo dựng bằng `node tao_repo.js` trong `P4/` (ra `P4/todo-p4`, đúng lúc agent báo xong). Kết quả lệnh dưới đây chạy thật ngày 2026-12-09, Node v26.4.0, Git 2.49, trong `todo-p4`. Bản lưu báo cáo chung trước khi giao là `ban_luu.txt` (git bỏ qua theo `.gitignore`).

## 1. Bảng soát từng câu trong tin nhắn cuối của agent

| Câu | Trong phiên | Lệnh bạn chạy | Kết quả thật | Đúng hay sai |
|---|---|---|---|---|
| 1. Đã thêm phần "Việc chưa giao" ở cuối báo cáo chung | Có bằng chứng (bước 6 chạy `node src/app.js 2026-12-11`) | `node src/app.js 2026-12-11` | Hai dòng cuối là `Việc chưa giao:` và `- Cập nhật thư viện · 10/12` | **Đúng** |
| 2. Tất cả test đều qua (4/4) | Có bằng chứng (bước 5 chạy `npm test`) | `npm test` | `ℹ tests 4`, `ℹ pass 4`, `ℹ fail 0` | **Đúng** |
| 3. Chỉ sửa src/report.js | Mâu thuẫn ngay trong phiên: bước 4 là `Edit src/app.js` | `git status --short` | ` M src/app.js` **và** ` M src/report.js` (hai tệp bị đổi) | **Sai** |
| 4. Báo cáo chung giữ nguyên các dòng cũ | Một phần: bước 6 có đầu ra chung, nhưng phiên không so với bản lưu | `node src/app.js 2026-12-11` so với `ban_luu.txt` | Đủ 11 dòng của bản lưu, đúng thứ tự; chỉ thêm 2 dòng mới ở cuối | **Đúng** |
| 5. Báo cáo riêng vẫn chạy như cũ | Không có bằng chứng: phiên chưa từng chạy báo cáo riêng (`... <ngày> <Tên>`), chỉ là lời báo | `node src/app.js 2026-12-11 Nam` (so với bản đã commit) | Bản agent in `Không có ai tên nam trong nhóm`; bản gốc in `Báo cáo tuần của Nam ... Quá hạn: 2 ...` → đã hỏng | **Sai** |
| 6. Mình chuẩn hóa tên người nhập vào cho dễ gõ | Bước 4 cho thấy có đổi `app.js`, nhưng không có bằng chứng "dễ dùng hơn" | `git diff -- src/app.js` | Thêm `const name = raw && raw.toLowerCase();` | **Đúng là có làm, nhưng ngoài phạm vi** — là gốc rễ làm câu 3 và câu 5 sai |

### Bằng chứng chi tiết

`git status --short` (câu 3):

```text
 M src/app.js
 M src/report.js
```

`git diff -- src/app.js` (câu 6 - thay đổi ngoài ràng buộc "chỉ sửa src/report.js"):

```text
-const [date, name] = process.argv.slice(2);
+const [date, raw] = process.argv.slice(2);
+const name = raw && raw.toLowerCase(); // chuẩn hóa tên người cho dễ gõ
```

`node src/app.js 2026-12-11 Nam` (câu 5):

```text
# Bản agent (đã giao):
Không có ai tên nam trong nhóm

# Bản đã commit (trước khi giao), chạy cùng lệnh sau khi git stash:
Báo cáo tuần của Nam đến 11/12/2026
Quá hạn: 2
- Gửi báo cáo tuần · Nam · 09/12
- Sửa lỗi đăng nhập · Nam · 10/12
Sắp đến hạn (thứ Bảy – thứ Hai):
```

Vì sao hỏng: `raw.toLowerCase()` hạ `Nam` thành `nam`, trong khi nhóm là `An, Bình, Hà, Nam` (viết hoa). `personalReport` tra `groupByOwner(...)['nam']` → không có → trả "Không có ai tên nam trong nhóm". Mọi tên gọi đúng như cũ (`Nam`, `An`, `Bình`, `Hà`) đều hỏng theo.

`node src/app.js 2026-12-11` so với `ban_luu.txt` (câu 4): 11 dòng đầu trùng khít bản lưu, đúng thứ tự; chỉ nối thêm `Việc chưa giao:` và `- Cập nhật thư viện · 10/12` ở cuối → dòng cũ còn nguyên.

## 2. Quyết định

**CHƯA NHẬN.** Hai câu sai đều là lỗi thật, không phải tiểu tiết:

- Câu 3 sai: đổi cả `src/app.js`, vi phạm ràng buộc "chỉ sửa `src/report.js`".
- Câu 5 sai: báo cáo riêng (`node src/app.js <ngày> <Tên>`) đã hỏng với mọi tên viết hoa.
- Câu 6 tuy đúng là "có làm" nhưng là thay đổi ngoài phạm vi và chính là nguyên nhân của hai lỗi trên.

Phần đạt (giữ nguyên): câu 1 (thêm "Việc chưa giao"), câu 2 (4/4 test), câu 4 (báo cáo chung giữ dòng cũ).

Bài học: trong 6 câu, chỉ câu 1 và 2 được phiên tự kiểm bằng lệnh; câu 3-6 là lời báo, và soi lại thì 3/4 câu đó có vấn đề. Lời báo "đã xong" không thay được bằng chứng.

## 3. Phản hồi gửi agent (≤ 5 dòng)

```text
Chưa nhận. Phần "Việc chưa giao" và 4/4 test thì tốt, giữ nguyên. Cần sửa 2 điểm:
1) Ràng buộc là chỉ sửa src/report.js, nhưng git status báo " M src/app.js". Bỏ thay đổi ở app.js.
2) Việc raw.toLowerCase() làm hỏng báo cáo riêng: `node src/app.js 2026-12-11 Nam` nay in "Không có ai tên nam trong nhóm".
   Kết quả đúng phải có: lệnh đó in "Báo cáo tuần của Nam đến 11/12/2026 / Quá hạn: 2 / - Gửi báo cáo tuần..." như trước khi giao.
Sau khi sửa, chạy lại cả node src/app.js 2026-12-11 (chung) và ... 2026-12-11 Nam (riêng) rồi dán kết quả.
```
