# Phân tích và thiết kế: số cách chọn hộp quà

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `choose_count_v1(n, k)` | n, k là số nguyên | Số cách chọn (số nguyên, có thể tới 89 chữ số) | k < 0 hoặc k > n: trả về 0; k = 0 hoặc k = n: trả về 1 |
| `choose_count_v2(n, k)` | n, k là số nguyên | Như v1, cùng kết quả với mọi dữ liệu | Như v1 (0 khi k ngoài khoảng, 1 khi chọn hết hoặc không chọn) |
| `prize_message(n, k)` | n, k là số nguyên | Chuỗi "Có X cách chọn k ô trong n ô." | n ≤ 0 hoặc k ≤ 0: "Dữ liệu trò chơi không hợp lệ."; k > n: "Không đủ ô: cần chọn k ô nhưng chỉ có n ô." |

## 2. Giải pháp 1

Ý tưởng: xét hộp cuối cùng, nó hoặc được chọn (còn phải chọn k-1 hộp trong n-1 hộp) hoặc không (vẫn chọn k hộp trong n-1 hộp), nên C(n, k) = C(n-1, k-1) + C(n-1, k). Bạn trong nhóm viết đúng công thức này bằng đệ quy thuần nhưng màn hình đứng yên vì cùng một cặp (n, k) bị tính lại hàng nghìn lần. Tôi giữ nguyên ý tưởng đó và decorate bằng `@lru_cache(maxsize=None)` để mỗi cặp (n, k) chỉ thực sự tính một lần.

Minh họa trên ví dụ ở mục 1: 5 hộp chọn 2: C(5, 2) = C(4, 1) + C(4, 2) = 4 + 6 = 10 cách.

Mã giả:

```text
choose_count_v1(n, k)   # nhớ kết quả bằng lru_cache
    nếu k < 0 hoặc k > n: trả về 0
    nếu k == 0 hoặc k == n: trả về 1
    trả về choose_count_v1(n-1, k-1) + choose_count_v1(n-1, k)
```

Ba câu hỏi kiểm tra (nếu là đệ quy); độ sâu call stack lớn nhất:

- Cơ sở: k == 0 hoặc k == n trả về 1; k ngoài khoảng trả về 0. Hai nhánh gọi đều tiến tới một trong các cơ sở này.
- Phần ghép: cộng kết quả hai lời gọi nhỏ hơn.
- Tiến về cơ sở: mỗi lời gọi giảm n đi 1 nên độ sâu tối đa là n+1. Với bản đồ lớn nhất 300 hộp, sâu nhất 301 tầng, không chạm RecursionError.

## 3. Giải pháp 2

Ý tưởng: C(n, k) = n·(n-1)·...·(n-k+1) / k!, nhân dần tử số và chia mẫu số theo từng bước: result = result × (n-i) ÷ (i+1). Tích i+1 số nguyên liên tiếp luôn chia hết cho (i+1) nên phép chia `//` không bao giờ có số dư, không cần dùng số thực. Thu gọn k = min(k, n-k) theo tính đối xứng nên nhiều nhất n/2 vòng lặp.

Minh họa trên ví dụ ở mục 1: 5 hộp chọn 2: i=0: result = 1×5//1 = 5; i=1: result = 5×4//2 = 10.

Mã giả:

```text
choose_count_v2(n, k)
    nếu k < 0 hoặc k > n: trả về 0
    k = min(k, n-k)
    result = 1
    lặp i từ 0 đến k-1: result = result × (n-i) // (i+1)
    trả về result
```

Ba câu hỏi kiểm tra (nếu là đệ quy); độ sâu call stack lớn nhất: đây là vòng lặp nên không áp dụng ba câu hỏi; bộ nhớ chỉ có biến result, không có call stack đệ quy.

## 4. Đo thời gian và số lời gọi

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số lời gọi GP1 | Số lời gọi GP2 |
|---|---|---|---|---|
| n=16, k=8 | 0,000012 | 0,0000004 | 80 (cache miss) | không đệ quy, 8 vòng lặp |
| n=18, k=9 | 0,000015 | 0,0000005 | 99 | không đệ quy, 9 vòng lặp |
| n=20, k=10 | 0,000019 | 0,0000005 | 120 | không đệ quy, 10 vòng lặp |
| n=22, k=11 | 0,000023 | 0,0000006 | 143 | không đệ quy, 11 vòng lặp |

Đo bằng `timeit`, GP1 được clear cache trước mỗi lượt để tính cả chi phí điền bảng. Số lời gọi GP1 lấy từ `cache_info()`. Để thấy cache quan trọng thế nào, tôi đếm thêm bằng biến đếm cho chính đệ quy đó nhưng bỏ cache: n=16 đã 25.739 lời gọi (1,8 ms), n=22 là 1.410.863 lời gọi (105,6 ms) và số lời gọi nhân ~4 mỗi lần n thêm 2; với n=40 hoặc 300 thì không xong trong 2 giây. GP2 đếm số vòng lặp vì không có lời gọi đệ quy.

Phiên bản Python và máy đo: Python 3.14.10, laptop i5-13420H.

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | O(n·k) ô được tính, mỗi ô một phép cộng số lớn | O(k) phép nhân-chia số lớn |
| Bộ nhớ phụ, kể cả call stack (Big-O) | O(n·k) cache + O(n) call stack | O(1) |
| Kết quả đo | ~23 µs ở n=22, 300 chọn 150 dưới 2 giây dư rất xa | ~0,6 µs ở n=22, nhanh hơn nhưng cùng bậc vô nghĩa với bối cảnh |
| Dễ đọc, dễ bảo trì | Sát với mô tả trò chơi nhất, ai đọc cũng hiểu đúng | Ngắn nhưng phải hiểu vì sao chia hết từng bước mới dám sửa |
| Phù hợp với bối cảnh | Đủ nhanh, dễ giải thích cho nhóm thiết kế | Đủ nhanh, tốn ít bộ nhớ nhất nếu bản đồ còn lớn hơn nhiều |

Giải pháp được chọn và lý do: tôi chọn GP1 (đệ quy + `lru_cache`) cho `prize_message`. Bảng 5 tiêu chí cho thấy cả hai đều đạt yêu cầu 2 giây với 300 hộp; GP1 chậm hơn trên giấy về bộ nhớ nhưng số đo thực tế chỉ cỡ chục µs, còn ưu điểm quyết định là nó đúng nguyên văn lập luận "hộp cuối cùng chọn hay không" mà nhóm đang dùng, người sau đọc sửa không cần chứng minh lại tính chia hết như GP2.

## 6. Chạy tay

| Bước | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| 1 | C(5,2) gọi C(4,1) và C(4,2) | result = 1 |
| 2 | C(4,1) gọi C(3,0)=1 và C(3,1); C(4,2) gọi C(3,1) và C(3,2) | i=0: result = 1×5//1 = 5 |
| 3 | C(3,1) = C(2,0)+C(2,1) = 1+2 = 3; C(3,2) = C(2,1)+C(2,2) = 2+1 = 3 | i=1: result = 5×4//2 = 10 |
| 4 | C(4,1)=1+3=4; C(4,2)=3+3=6; C(5,2)=4+6=10 | Trả về 10 |

Bài toán con bị tính lặp lại; tổng số lời gọi: cây gọi C(5, 2) có 19 lời gọi (đếm bằng biến đếm) nhưng chỉ 10 trạng thái (n, k) khác nhau; C(3,1) bị tính 2 lần, C(2,1) và các lá C(1,0), C(1,1) mỗi chỗ 3 lần. GP2 chỉ điền 2 giá trị result, không có lặp lại.
