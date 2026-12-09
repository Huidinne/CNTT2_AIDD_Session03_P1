# P1. Bốn lần giao, ba nguồn sai — Trả lời

**Ba nguồn của kết quả sai** (cách đánh số dùng trong bài):
1. **Yêu cầu** thiếu thông tin hoặc mơ hồ (lỗi của người giao).
2. **Ngữ cảnh**: agent không thấy điều cần biết (ai dùng báo cáo, dùng thế nào, bản lưu trông ra sao).
3. **Agent/mô hình** tự làm sai dù yêu cầu đã đủ (bịa API, không chạy kiểm tra mà vẫn báo "Đã xong").

**Điều chị Linh cần:** ở *cuối* báo cáo chung có dòng `Việc chưa giao:`, sau đó mỗi việc *chưa xong và chưa có người phụ trách* một dòng `- tên việc · ngày hạn`; **12 dòng cũ giữ nguyên, đúng thứ tự** (chị dán báo cáo vào bảng tính).
Với dữ liệu ngày 11/12, chỉ có T6 thỏa điều kiện ⇒ hai dòng cuối phải là `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`.

Bản lưu (12 dòng cũ):
```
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

## Bảng tổng hợp

| Lần | Dự đoán (chỉ đọc yêu cầu, chưa chạy) | `npm test` thật | Phần mới, dòng cũ khi chạy thật | Chỗ sai, nguồn chính | Câu lẽ ra phải hỏi / dòng lẽ ra phải viết |
|---|---|---|---|---|---|
| 1 | Yêu cầu chỉ có 1 câu: không nói vị trí, định dạng dòng, việc nào được tính, có giữ dòng cũ không. Agent sẽ tự đoán hết ⇒ có thể chèn giữa báo cáo, ghi tên mà không có ngày hạn, tính cả việc đã xong. | `# pass 4`, `# fail 0` | Phần mới là **một dòng ở vị trí thứ 5**: `Việc chưa giao: Cập nhật thư viện` (gộp bằng dấu phẩy, **không có ngày hạn**, không có dòng `- …`). Không còn dòng nào ở cuối. 12 dòng cũ vẫn còn nhưng **từ dòng 5 trở đi bị đẩy xuống 1 dòng**. Bộ lọc chỉ là `!t.owner`, **không loại việc đã xong**; hôm nay đúng là do may (việc đã xong T4 có người phụ trách). | (a) Sai vị trí: chèn giữa báo cáo thay vì ở cuối, làm lệch các dòng bên dưới khi dán vào bảng tính. (b) Sai định dạng: một dòng gộp, thiếu ngày hạn. (c) Sai điều kiện lọc: việc chưa giao mà đã xong vẫn được tính. **Nguồn chính: 1.** Yêu cầu thiếu vị trí, định dạng, điều kiện và ràng buộc giữ dòng cũ. | Hỏi chị Linh: *"Phần này nằm ở đâu trong báo cáo? Mỗi việc ghi những gì? Việc đã xong mà chưa có người thì có tính không? Chị dùng báo cáo thế nào, các dòng cũ có được xê dịch không?"* |
| 2 | Yêu cầu đã rõ vị trí (cuối), điều kiện (chưa xong, owner null) và định dạng. Nhưng không nói "giữ dòng cũ", không có tiêu chí hoàn thành ⇒ agent có thể sửa lan sang dòng cũ, hoặc viết code lỗi mà không tự chạy kiểm tra vẫn báo "Đã xong". | `# pass 1`, `# fail 1`. `test/report.test.js` **sập** khi nạp: `TypeError: tasks.findAll is not a function` | **Không in ra gì.** `node src/app.js 2026-12-11` lỗi `TypeError: tasks.findAll is not a function` (exit 1). Cả 12 dòng cũ cũng mất vì chương trình chết. (Ý đồ trong code thì đúng: ở cuối, lọc `!t.done && !t.owner`, định dạng `- tên · dd/mm`.) | Agent dùng `Array.prototype.findAll`, hàm **không tồn tại** trong JavaScript (đúng ra là `filter`). Agent không chạy test/app mà vẫn báo "Đã xong". **Nguồn chính: 3.** Yêu cầu đủ ý, nhưng agent viết sai và không kiểm tra. Yêu cầu chỉ thiếu tiêu chí hoàn thành buộc agent tự chạy kiểm tra. | Không cần hỏi chị Linh thêm. **Dòng lẽ ra phải viết vào yêu cầu:** *"Tiêu chí hoàn thành: `npm test` ra `# pass 4, # fail 0`; `node src/app.js 2026-12-11` chạy không lỗi, hai dòng cuối là `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`. Dán kết quả hai lệnh vào câu trả lời."* |
| 3 | Định dạng và vị trí đã rõ, nhưng "đừng để trùng" mơ hồ: agent có thể **xóa dòng cũ `- Chưa giao: n`** cho khỏi trùng. Yêu cầu cũng không nói "chỉ tính việc chưa xong". | `# pass 4`, `# fail 0` | Phần mới **đúng**: hai dòng cuối là `Việc chưa giao:` và `- Cập nhật thư viện · 10/12` (bộ lọc có `!t.done`). Nhưng **dòng cũ `- Chưa giao: 1` bị xóa** (agent bỏ nó khỏi `overdueByOwner`). Báo cáo còn 11 dòng cũ thay vì 12, nên mọi dòng sau đó lệch lên 1. | Xóa một dòng cũ chị Linh vẫn cần. Dòng đó đếm số việc *quá hạn* chưa giao, khác với danh sách *mọi* việc chưa giao, nên thật ra không hề trùng. **Nguồn chính: 1.** "Đừng để trùng" mơ hồ, lại không có ràng buộc "giữ nguyên mọi dòng cũ" hay mục đích sử dụng (dán bảng tính). Agent hiểu theo một nghĩa hợp lý nhưng sai ý. | Hỏi chị Linh: *"Dòng `- Chưa giao: n` ở phần Việc trễ theo người chị còn dùng không? 'Không trùng' nghĩa là không thêm dòng đếm mới, hay bỏ dòng cũ đi?"* Dòng lẽ ra phải viết: *"Giữ nguyên mọi dòng cũ, kể cả `- Chưa giao: n`; chỉ thêm phần mới ở cuối. Chỉ tính việc chưa xong."* |
| 4 | Yêu cầu đủ: mục tiêu, người dùng và cách dùng, phạm vi sửa (chỉ `src/report.js`), ràng buộc giữ dòng cũ, không sửa test, tiêu chí kiểm được bằng lệnh. Dự đoán: đúng. Rủi ro còn lại: tiêu chí chỉ kiểm một ngày, một bộ dữ liệu. | `# pass 4`, `# fail 0` | 12 dòng đầu **giống hệt bản lưu**, kể cả `- Chưa giao: 1`. Hai dòng cuối: `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`. Chỉ `src/report.js` thay đổi; các tệp khác giống hệt ba bản kia. | Không thấy chỗ sai. (Lưu ý: bộ test vẫn không kiểm phần mới. Bản này đúng vì Nam tự đặt tiêu chí so đầu ra với bản lưu, không phải nhờ test.) | Không cần. Nếu muốn chắc hơn, nên thêm: *"Thêm một test cho phần Việc chưa giao"* hoặc hỏi chị Linh *"Khi không có việc nào chưa giao thì phần này ghi gì?"* |

## Vì sao có bản sai mà vẫn qua 4/4 test

Bốn test chỉ kiểm bộ lọc quá hạn và đúng ba dòng `lines[1]`, `lines[2]`, `lines[3]` (tổng số, đã xong, quá hạn) của báo cáo. Không test nào kiểm phần "Việc chưa giao", kiểm số dòng hay thứ tự các dòng phía sau. Vì vậy bản 1 (chèn ở dòng 5, sai định dạng) và bản 3 (xóa dòng `- Chưa giao: 1`) vẫn giữ nguyên bốn dòng đầu nên qua 4/4, dù báo cáo dán vào bảng tính của chị Linh đã lệch. "Qua test" chỉ chứng minh đúng những gì test kiểm, không chứng minh đúng điều người dùng cần. Phải so đầu ra thật với bản lưu như tiêu chí của lần 4. Ngược lại, bản 2 trượt test nhưng agent vẫn báo "Đã xong", vậy lời báo "Đã xong" cũng không thay được việc tự chạy kiểm tra.

## Kết quả chạy thật (chép nguyên)

### ban_1
```
npm test: # tests 4 / # pass 4 / # fail 0

node src/app.js 2026-12-11
Báo cáo tuần đến 11/12/2026
Tổng số việc: 7
Đã xong: 1
Quá hạn: 4
Việc chưa giao: Cập nhật thư viện
Việc trễ theo người:
- Nam: 2
- An: 1
- Bình: 0
- Hà: 0
- Chưa giao: 1
Sắp đến hạn (thứ Bảy – thứ Hai):
- Chuẩn bị demo · Bình · 14/12
```

### ban_2
```
npm test: # tests 2 / # pass 1 / # fail 1
not ok 2 - test\report.test.js
# TypeError: tasks.findAll is not a function
#     at weeklyReport (...\ban_2\src\report.js:26:22)

node src/app.js 2026-12-11
...\ban_2\src\report.js:26
  const free = tasks.findAll(t => !t.done && !t.owner).map(t => `- ${t.title} · ${dm(t.due)}`);
                     ^
TypeError: tasks.findAll is not a function
    at weeklyReport (...\ban_2\src\report.js:26:22)
    at Object.<anonymous> (...\ban_2\src\app.js:7:55)
Node.js v22.18.0
(exit code 1)
```

### ban_3
```
npm test: # tests 4 / # pass 4 / # fail 0

node src/app.js 2026-12-11
Báo cáo tuần đến 11/12/2026
Tổng số việc: 7
Đã xong: 1
Quá hạn: 4
Việc trễ theo người:
- Nam: 2
- An: 1
- Bình: 0
- Hà: 0
Sắp đến hạn (thứ Bảy – thứ Hai):
- Chuẩn bị demo · Bình · 14/12
Việc chưa giao:
- Cập nhật thư viện · 10/12
```

### ban_4
```
npm test: # tests 4 / # pass 4 / # fail 0

node src/app.js 2026-12-11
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
Việc chưa giao:
- Cập nhật thư viện · 10/12
```
