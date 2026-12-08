# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | 85addb8 | Hỏi trước (Manual) | src/filters.js | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa thân hàm `filterByStatus` trong `src/filters.js` (+8/-1 dòng); 3 test phần A qua (pass 7/14); kiểm tra thêm bằng `node -e` với `' Done '`, `'  ACTIVE\t'`, `null`/số/chuỗi lạ và `done` khác `true` đều đúng, trả về mảng mới và không làm đổi mảng gốc. |
| 2 | B | 5c98d46 | Hỏi trước (Manual) | src/report.js | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thêm `formatLocalDate`, `isValidDateString` và hoàn thiện `countOverdueByAssignee` trong `src/report.js` (+42/-1 dòng); 2 test phần B qua (pass 9/14); kiểm tra thêm bằng `node -e` với `now` không hợp lệ (ném `Thời điểm không hợp lệ`), `due` hôm nay/`'2026-02-30'`/`null`, `assignee` thừa khoảng trắng/trống ra `'Chưa giao'` và không mutate mảng gốc đều đạt. |
| 3 | C | f4ae08d | Hỏi trước (Manual) | src/tasks.js | tests 14, pass 12, fail 2 | Giữ | Diff chỉ sửa thân hàm `renameTask` trong `src/tasks.js` (+14/-1 dòng), giữ nguyên `tasks` và `markDone`; 3 test phần C qua (pass 12/14); kiểm tra thêm bằng `node -e` với tiêu đề rỗng/không phải chuỗi, 60 và 61 ký tự, mã không tồn tại đều ném đúng thông báo và giữ nguyên mảng gốc. |
| - | D | a00cc4b | Không dùng agent | src/tabs.js | tests 14, pass 14, fail 0 | Giữ | Tự hoàn thiện `renderTabs` trong `src/tabs.js` (+21/-1 dòng); chạy `npm test` đạt 14/14; kiểm tra thêm `' ACTIVE '`, `' Done '`, giá trị lạ mặc định chọn `'all'`, mảng rỗng và `done` khác `true` đều đúng định dạng ngăn cách `' · '`. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

```text
Hãy hoàn thiện hàm filterByStatus(tasks, status) trong tệp src/filters.js theo đúng các yêu cầu sau:

1. Quy tắc trạng thái công việc:
- Một việc được coi là đã xong khi và chỉ khi task.done === true.
- Mọi giá trị khác (false, không có trường done, chuỗi 'false', số 1, null, undefined...) đều là chưa xong.

2. Quy tắc xử lý tham số status:
- Nếu status là chuỗi: bỏ khoảng trắng hai đầu và không phân biệt chữ hoa chữ thường (ví dụ ' Done ' hiểu là 'done').
- 'all': trả về mọi việc.
- 'active': trả về các việc chưa xong.
- 'done': trả về các việc đã xong.
- Mọi giá trị khác ba giá trị trên (kể cả không truyền, null, số, chuỗi lạ...): trả về mọi việc, không báo lỗi.

3. Quy tắc bất biến và thứ tự:
- Luôn trả về một mảng mới (kể cả khi lấy mọi việc), giữ nguyên thứ tự ban đầu.
- Không được làm thay đổi (mutate) mảng tasks hoặc bất kỳ đối tượng việc nào truyền vào.

4. Ràng buộc phạm vi:
- Chỉ chỉnh sửa duy nhất tệp src/filters.js.
- Không sửa, thêm, xóa bất kỳ tệp nào khác (giữ nguyên test/, package.json, src/app.js, src/render.js...) và không cài thêm gói npm.
```

### Lượt 2

```text
Hãy hoàn thiện hàm countOverdueByAssignee(tasks, now) trong tệp src/report.js theo đúng các yêu cầu sau:

1. Kiểm tra tham số now:
- Nếu now không phải là một đối tượng Date hợp lệ (ví dụ không phải Date hoặc isNaN(now.getTime())), ném lỗi: new Error('Thời điểm không hợp lệ').

2. Quy tắc xác định việc quá hạn:
- Một việc đã xong khi và chỉ khi task.done === true; mọi giá trị khác (false, không có trường done, chuỗi 'false', số 1...) là chưa xong.
- Việc quá hạn là việc chưa xong VÀ có hạn (trường due dạng 'YYYY-MM-DD') trước ngày của now theo giờ địa phương của máy.
- Việc có hạn đúng ngày hôm nay (cùng ngày với now theo giờ máy) là chưa quá hạn.
- Hạn trống (null, chuỗi rỗng, không có trường due, hoặc không hợp lệ) thì bỏ qua, không tính.
- Đảm bảo so sánh ngày chính xác ở mọi múi giờ của máy (không bị lệch ngày do parse chuỗi 'YYYY-MM-DD' theo UTC).

3. Quy tắc gom nhóm và kết quả:
- Trả về một đối tượng với khóa là tên người phụ trách (trường assignee) và giá trị là số việc quá hạn của người đó.
- Tên người phụ trách cần bỏ khoảng trắng hai đầu; nếu trống, null, không phải chuỗi hoặc không có trường assignee thì ghi là 'Chưa giao'.
- Chỉ đưa vào đối tượng kết quả những người có ít nhất 1 việc quá hạn; nếu không có ai quá hạn thì trả về {}.
- Không làm thay đổi (mutate) mảng tasks hay bất kỳ phần tử nào bên trong.

4. Ràng buộc phạm vi:
- Chỉ chỉnh sửa duy nhất tệp src/report.js.
- Không sửa, thêm, xóa bất kỳ tệp nào khác và không cài thêm gói npm.
```

### Lượt 3

```text
Hãy hoàn thiện hàm renameTask(list, id, newTitle) trong tệp src/tasks.js theo đúng các yêu cầu sau:

1. Kiểm tra dữ liệu đầu vào (ném lỗi Error với đúng từng ký tự thông báo, giữ nguyên list gốc):
- Nếu newTitle không phải chuỗi (typeof newTitle !== 'string') hoặc sau khi bỏ khoảng trắng hai đầu bị rỗng: ném new Error('Tiêu đề phải là chuỗi khác rỗng').
- Nếu newTitle sau khi bỏ khoảng trắng hai đầu có độ dài lớn hơn 60 ký tự: ném new Error('Tiêu đề tối đa 60 ký tự').
- Nếu không tìm thấy việc nào có mã id khớp trong list: ném new Error(`Không có việc ${id}`).

2. Quy tắc cập nhật và bất biến:
- Trả về một mảng mới, trong đó việc có mã id được cập nhật trường title thành tiêu đề mới đã bỏ khoảng trắng hai đầu.
- Các trường khác của việc đó và tất cả các việc khác giữ nguyên.
- Không được làm thay đổi (mutate) mảng list gốc hay bất kỳ đối tượng việc nào trong mảng gốc.

3. Ràng buộc phạm vi:
- Chỉ chỉnh sửa duy nhất tệp src/tasks.js (giữ nguyên các dữ liệu và hàm khác đã có sẵn trong tệp).
- Không sửa, thêm, xóa bất kỳ tệp nào khác và không cài thêm gói npm.
```
