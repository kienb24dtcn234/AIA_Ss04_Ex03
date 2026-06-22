# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

## Phân tích lý do prompt thô dễ bỏ sót lỗi

Prompt "Mã này bị lỗi gì?" dễ thất bại vì:

1. **Code đúng cú pháp hoàn toàn:** Không có lỗi compile, không có warning — AI kiểm tra ở mức syntax sẽ kết luận "không có lỗi".
2. **Thiếu ca kiểm thử cụ thể:** Không cung cấp đầu vào mẫu nên AI không chạy thử logic trong đầu (Code Tracing). Nếu đưa mảng `{1, 2, 3, 4}` (không trùng) mà code trả về `1`, AI mới phát hiện lỗi.
3. **Thiếu Role chuyên sâu:** Không yêu cầu AI đóng vai Code Auditor nên AI không chủ động trace từng bước vòng lặp để tìm lỗi logic biên — đặc biệt là lỗi `j = i` khiến phần tử tự so sánh với chính nó.

## Prompt tối ưu mới

> [Vai trò] Hãy đóng vai một Code Auditor chuyên phát hiện lỗi logic ẩn trong vòng lặp Java.
>
> [Mục tiêu] Phân tích đoạn code Java dưới đây tìm phần tử trùng lặp đầu tiên trong mảng. Chạy thử logic (Code Tracing) với ca kiểm thử: mảng `{1, 2, 3, 4}` — mảng không có phần tử trùng nhưng hàm vẫn trả về `1`. Chỉ ra lỗi logic gốc rễ và sửa lại.
>
> [Ngữ cảnh] Lỗi nằm ở chỉ số bắt đầu của vòng lặp bên trong, khiến phần tử tự so sánh với chính nó (`arr[i] == arr[i]` luôn đúng).
>
> [Ràng buộc] Sửa lại bằng cách sử dụng `HashSet` để nâng hiệu năng từ O(N²) xuống O(N). Xử lý trường hợp mảng null hoặc rỗng.
>
> [Định dạng] Code Java trong khối code block, có chú thích tiếng Việt.
>
> ```java
> public class DuplicateFinder {
>     public static Integer findDuplicate(int[] arr) {
>         for (int i = 0; i < arr.length; i++) {
>             for (int j = i; j < arr.length; j++) {
>                 if (arr[i] == arr[j]) {
>                     return arr[i];
>                 }
>             }
>         }
>         return null;
>     }
> }
> ```

## Phản hồi từ AI

```
Prompt đã gửi: [Prompt tối ưu như trên]

Phản hồi từ AI:

**Code Tracing với mảng {1, 2, 3, 4}:**
- i=0, j=0 (bắt đầu từ i): arr[0]==arr[0] → 1==1 → TRUE → return 1
- Hàm trả về 1 ngay lập tức dù mảng KHÔNG có phần tử trùng!

**Nguyên nhân gốc rễ:**
Vòng lặp trong `for (int j = i; ...)` bắt đầu từ `j = i`, khiến lần lặp
đầu tiên luôn so sánh `arr[i] == arr[i]` (tự so với chính mình) → luôn TRUE.

Nếu sửa thành `j = i + 1` thì fix được lỗi logic, nhưng vẫn O(N²).
Dùng HashSet sẽ tối ưu xuống O(N).
```

## Mã nguồn Java đã sửa hoàn chỉnh (HashSet — O(N))

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    // Tìm phần tử trùng lặp đầu tiên bằng HashSet — O(N)
    public static Integer findDuplicate(int[] arr) {
        // Kiểm tra mảng null hoặc rỗng
        if (arr == null || arr.length == 0) {
            return null;
        }

        // Set lưu các phần tử đã gặp
        Set<Integer> seen = new HashSet<>();

        for (int num : arr) {
            // Nếu phần tử đã tồn tại trong Set → đây là phần tử trùng đầu tiên
            if (!seen.add(num)) {
                return num;
            }
        }

        // Không tìm thấy phần tử trùng
        return null;
    }

    public static void main(String[] args) {
        System.out.println(findDuplicate(new int[]{1, 2, 3, 4}));       // null (không trùng)
        System.out.println(findDuplicate(new int[]{1, 2, 3, 2}));       // 2
        System.out.println(findDuplicate(new int[]{5, 5, 1, 2}));       // 5
        System.out.println(findDuplicate(new int[]{}));                  // null
        System.out.println(findDuplicate(null));                         // null
    }
}
```
