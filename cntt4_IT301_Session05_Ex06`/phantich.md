# **Phân tích lỗi: chèn điểm dừng vào lộ trình**

## **1\. Chạy tay chèn "Chợ Lớn" (mã hiện tại)**

**Ban đầu: `_data = ["Đón khách", "Bến Thành", "Sân bay", None]`**

| Vòng (j) | Lệnh gán | \_data sau vòng |
| ----- | ----- | ----- |
| **1** | **`data[2] = data[1]`** | **Đón khách, Bến Thành, Bến Thành, None** |
| **2** | **`data[3] = data[2]`** | **Đón khách, Bến Thành, Bến Thành, Bến Thành** |

**Vòng làm mất "Sân bay": Vòng 1 vì ghi đè lên vị trí chứa "Sân bay".**

## **2\. Vòng dịch đúng chiều; chạy tay lại**

```
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

| Vòng (j) | Lệnh gán | \_data sau vòng |
| ----- | ----- | ----- |
| **3** | **`data[3] = data[2]`** | **Đón khách, Bến Thành, Sân bay, Sân bay** |
| **2** | **`data[2] = data[1]`** | **Đón khách, Bến Thành, Bến Thành, Sân bay** |

**Sau đó chèn "Chợ Lớn" vào vị trí 1\.**

**Kết quả đúng: `["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"]`.**

**Số lần dịch: 2 lần.**

## **3\. Vì sao lần chèn thứ hai báo IndexError?**

**Sau lần chèn đầu:**

**`_size = 4`**

**`_capacity = 4`**

**Mảng đã đầy nhưng mã cũ không mở rộng. Khi ghi vào `data[4]` thì vượt phạm vi nên báo `IndexError`.**

## **4\. Chỉ số âm**

**`-1`: Chèn trước điểm cuối, tương đương `size - 1`.**

**`-99`: Chèn vào đầu vì nhỏ hơn `-size`.**

**Chỉ số lớn hơn `size`: Chèn vào cuối.**

## **5\. Số tham chiếu phải dịch; Big-O**

| Chèn vào | Số tham chiếu dịch |
| ----- | ----- |
| **0** | **6** |
| **2** | **4** |
| **len** | **0** |

**Trường hợp xấu nhất: O(n), chèn đầu.**

**Trường hợp tốt nhất: O(1), chèn cuối.**

## **6\. Bộ dữ liệu thử**

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| ----- | ----- | ----- |
| **Lộ trình rỗng, chèn A vào 0** | **`["A"]`** | **Đạt** |
| **Mảng đầy A, B, C; chèn D vào 2** | **`["A", "B", "D", "C"]`** | **Đạt** |
| **A, B, C; chèn X vào \-1** | **`["A", "B", "X", "C"]`** | **Đạt** |
| **A, B, C; chèn X vào 99** | **`["A", "B", "C", "X"]`** | **Đạt** |

