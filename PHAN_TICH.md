# Phân tích và thiết kế: quầy thu ngân Co.opmart

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem hai quầy** | Không có | In trạng thái hai quầy:<br>`Quầy 1: <to_text()>`<br>`Quầy 2: <to_text()>` | - **Bẫy 2 (quầy rỗng)**: in `Quầy 1: None` hoặc `Quầy 2: None`. |
| **2. Khách vào quầy** | `lane_text` (`str`: `"1"` hoặc `"2"`, có `.strip()`) | Cấp số `store.next_number` vào cuối quầy chọn, tăng `next_number`, in `Khách số <số> vào quầy <k>.` | - **Bẫy 2 (sau khi gộp quầy 2 rỗng)**: vẫn nhận khách mới bình thường.<br>- **Bẫy 5 (`lane_text` ngoài `"1"`, `"2"`)**: `Lỗi: Quầy phải là 1 hoặc 2`. |
| **3. Đóng quầy 2, chuyển khách sang quầy 1** | `sub_choice` (`str`: `"1"` hoặc `"2"`) | Chuyển toàn bộ node từ `lanes[1]` sang `lanes[0]` tăng dần theo số (quầy 2 thành rỗng), in `Đã chuyển <k> khách sang quầy 1.` | - **Bẫy 1 (chen đầu / nối cuối)**: cập nhật đúng `head` và `tail` của quầy 1, `tail.next = None`.<br>- **Bẫy 2 (1 hoặc 2 quầy rỗng)**: chuyển đúng (trả `0` nếu quầy 2 rỗng), `b.head = b.tail = None`.<br>- **Bẫy 3 (giữ node)**: giữ nguyên tham chiếu `Node` cũ.<br>- **Bẫy 5 (`sub_choice` sai)**: in `Lựa chọn không hợp lệ.` và quay về menu chính. |
| **4. Phục vụ khách** | `lane_text` (`str`: `"1"` hoặc `"2"`) | Lấy khách ở `head` quầy chọn, in `Quầy <k> phục vụ khách số <số>.` | - **Bẫy 5 (`lane_text` sai)**: `Lỗi: Quầy phải là 1 hoặc 2`.<br>- **Bẫy 5 (quầy trống)**: `Lỗi: Quầy <k> không có khách`. |
| **5. Đo so sánh hai giải pháp** | Không có (`SIZES = (500, 1000, 2000)`) | In bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms)` cho 3 kích thước `n` | - **Bẫy 4 (dữ liệu lớn)**: không tính thời gian `make_big_lanes(n)`, chỉ đo `merge_v1` và `merge_v2`. |
| **6. Thoát / Menu chính sai** | `choice` (`str`: `"1".."6"`) | Chọn `"6"`: in `Co.opmart cảm ơn quý khách!` và dừng | - **Bẫy 5 (`choice` sai)**: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` và lặp lại menu. |

## 2. Luồng chương trình

1. Khởi tạo `store = make_store()` (quầy 1 có `101 -> 104 -> 105 -> 109`, quầy 2 có `103 -> 106 -> 107 -> 108 -> 110`, `next_number = 111`).
2. Lặp vô hạn:
   - Gọi `show_menu()` và đọc `choice`.
   - `choice == "1"`: in `Quầy 1: ...` và `Quầy 2: ...`.
   - `choice == "2"`: đọc `Quầy: `, gọi `join(store, lane_text)` trong `try...except ValueError`; hợp lệ thì in `Khách số <số> vào quầy <k>.`, lỗi thì in `Lỗi: <message>`.
   - `choice == "3"`: in menu phụ chọn giải pháp (`1` hoặc `2`), đọc 1 lựa chọn -> gọi `merge_v1` hoặc `merge_v2`, in `Đã chuyển <moved> khách sang quầy 1.`; nếu chọn sai in `Lựa chọn không hợp lệ.`.
   - `choice == "4"`: đọc `Quầy: `, gọi `serve(store, lane_text)` trong `try...except ValueError`; hợp lệ thì in `Quầy <k> phục vụ khách số <số>.`, lỗi thì in `Lỗi: <message>`.
   - `choice == "5"`: gọi `benchmark((500, 1000, 2000))` và in bảng kết quả.
   - `choice == "6"`: in `Co.opmart cảm ơn quý khách!` và `break`.
   - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.

## 3. Hai giải pháp

Gọi số khách ở quầy 1 (`a`) là $n$ và số khách ở quầy 2 (`b`) là $m$.

### Giải pháp 1 (`merge_v1` — Chèn từng node từ đầu)

- **Ý tưởng**: Lần lượt tách từng `node` ở đầu quầy `b`, sau đó duyệt từ `a.head` để tìm vị trí đầu tiên có `current.value > node.value` và chèn `node` vào ngay trước `current` (hoặc vào đầu/cuối nếu nhỏ nhất/lớn nhất), đồng thời cập nhật `a.head`, `a.tail`.
- **Sơ đồ con trỏ trên dữ liệu mẫu** (`a`: `101 -> 104 -> 105 -> 109`, `b`: `103 -> 106 -> ...`):
  - Bước 1: tách `103` khỏi `b`; quét từ `101` gặp `104 > 103` -> nối `101 -> 103 -> 104 -> 105 -> 109`.
  - Bước 2: tách `106` khỏi `b`; quét lại từ `101 -> 103 -> 104 -> 105 -> 109` -> nối `105 -> 106 -> 109`.
  - Tiếp tục tương tự với `107`, `108`, `110` (khi `110` lớn hơn `109`, cập nhật `a.tail = 110`).
- **Mã giả**:
  ```text
  moved <- 0
  khi b.head != None:
      node <- b.head; b.head <- node.next; node.next <- None
      prev <- None; cur <- a.head
      khi cur != None và cur.value <= node.value:
          prev <- cur; cur <- cur.next
      nếu prev == None:
          chèn node làm a.head (nếu a.tail == None thì a.tail <- node)
      ngược lại:
          prev.next <- node; node.next <- cur
          nếu cur == None thì a.tail <- node
      moved <- moved + 1
  b.tail <- None
  trả về moved
  ```
- **Số node phải đi qua**: với mỗi trong $m$ node của `b`, trung bình đi qua khoảng $(n + k)/2$ node trong `a` (tổng $\sum_{k=0}^{m-1} \Theta(n + k) = \Theta(m \cdot (n + m))$, trường hợp xấu nhất khi mọi phần tử `b` lớn hơn `a` là $\Theta(m \cdot n + m^2)$ bước). Khi $n = m$, số bước là $\Theta(n^2)$.

### Giải pháp 2 (`merge_v2` — Trộn hai con trỏ một lượt)

- **Ý tưởng**: Vì cả `a` và `b` đều đã tăng dần, dùng hai con trỏ `p1 = a.head` và `p2 = b.head`. Ở mỗi bước chỉ so sánh `p1.value` và `p2.value`, nối node nhỏ hơn vào sau `tail` của chuỗi kết quả rồi tiến con trỏ tương ứng. Khi một danh sách hết, nối thẳng phần còn lại sang `tail` (không cần so sánh thêm).
- **Sơ đồ con trỏ trên dữ liệu mẫu** (`p1` ở `101`, `p2` ở `103`):
  - Chọn `new_head = 101`, `p1 -> 104`, `tail = 101`.
  - So `104` và `103`: nối `101 -> 103`, `p2 -> 106`, `tail = 103`.
  - So `104` và `106`: nối `103 -> 104`, `p1 -> 105`, `tail = 104`.
  - So `105` và `106`: nối `104 -> 105`, `p1 -> 109`, `tail = 105`.
  - So `109` và `106`, `107`, `108`: nối lần lượt `105 -> 106 -> 107 -> 108`, `p2 -> 110`.
  - So `109` và `110`: nối `108 -> 109`, `p1 -> None`.
  - Nối nốt `p2` (`110`): `109 -> 110`, cập nhật `a.tail = 110`, `a.tail.next = None`, `b.head = b.tail = None`.
- **Mã giả**:
  ```text
  nếu b.head == None: b.tail <- None; trả về 0
  nếu a.head == None: gán a <- b, đếm số node của b làm moved, đặt b rỗng, trả về moved
  p1 <- a.head; p2 <- b.head; moved <- 0
  chọn node nhỏ hơn giữa p1 và p2 làm new_head (nếu lấy từ p2 thì moved += 1)
  tail <- new_head
  khi p1 != None và p2 != None:
      nếu p1.value <= p2.value:
          tail.next <- p1; p1 <- p1.next
      ngược lại:
          tail.next <- p2; p2 <- p2.next; moved += 1
      tail <- tail.next
  nếu p1 != None: tail.next <- p1; tail <- a.tail
  ngược lại nếu p2 != None: tail.next <- p2; duyệt hết p2 để tăng moved và cập nhật tail
  a.head <- new_head; a.tail <- tail; a.tail.next <- None
  b.head <- None; b.tail <- None
  trả về moved
  ```
- **Số node phải đi qua**: tối đa đi qua mỗi node của `a` và `b` đúng 1 lần -> $n + m$ bước (thậm chí khi nối đuôi `p1` có thể nhảy thẳng tới `a.tail` đã có sẵn). Độ phức tạp thời gian $\Theta(n + m)$, khi $n = m$ là $\Theta(n)$.

## 4. So sánh

| Tiêu chí | Giải pháp 1 (`merge_v1`) | Giải pháp 2 (`merge_v2`) |
|---|---|---|
| Tốc độ (Big-O, số đo) | $O(m(n + m))$ — chậm nhanh chóng khi đông khách (`500 -> 5.92 ms`, `2000 -> 96.89 ms`) | $O(n + m)$ — tuyến tính (`500 -> 0.05 ms`, `2000 -> 0.20 ms`, 2 x `100.000` khách chạy dưới 1 giây) |
| Bộ nhớ phụ | $O(1)$ (chỉ dùng vài biến con trỏ) | $O(1)$ (chỉ dùng vài biến con trỏ) |
| Độ dễ đọc | Trực quan theo kiểu "lấy từng người ở quầy 2 chen vào quầy 1", ngắn | Cần nắm rõ kỹ thuật hai con trỏ và xử lý 2 nhánh đầu/đuôi khi không dùng node giả |
| Dễ bảo trì | Dễ sửa logic chèn đơn lẻ nhưng khó tối ưu hiệu năng mà không đổi thuật toán | Tách bạch các trường hợp biên (rỗng, chọn `head`, vòng lặp trộn, nối đuôi), dễ bảo trì |
| Phù hợp ngày đông khách | Không phù hợp: khi `n` tăng gấp đôi, thời gian tăng ~4 lần; hàng chục nghìn khách sẽ gây đơ | Rất phù hợp: khi `n` tăng gấp đôi, thời gian chỉ tăng tuyến tính, xử lý tức thì ngày cao điểm |

Phiên bản Python, máy đo: `Python 3.14.10`, `x86_64 GNU/Linux` (chạy trực tiếp `python3 main.py`, chọn chức năng `5`).

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 500 | 5.92 | 0.05 |
| 1.000 | 23.87 | 0.13 |
| 2.000 | 96.89 | 0.20 |

**Lựa chọn và lý do:**
Chọn **Giải pháp 2 (`merge_v2`)** cho hệ thống thu ngân Co.opmart. Số đo thực tế cho thấy khi mỗi quầy chỉ có `2.000` khách, Giải pháp 1 đã mất `96.89 ms` (và tăng ~4 lần mỗi khi `n` gấp đôi theo $O(n^2)$), trong khi Giải pháp 2 chỉ mất `0.20 ms` (nhanh hơn gần `485` lần) và đạt chuẩn dưới `1` giây ngay cả với `2 x 100.000` khách nhờ độ phức tạp tuyến tính $O(n + m)$ và bộ nhớ phụ vẫn chỉ là $O(1)$.
