Prompt được sử dụng:
Hãy đặt vai trò của bạn làm Code Auditor

Tôi có một đoạn mã sử dụng vòng lặp để tìm phần tử trùng lặp đầu tiên trong một mảng số nguyên

public class DuplicateFinder {
    // Lỗi logic: j bắt đầu từ i dẫn đến việc phần tử tự so sánh với chính nó (arr[i] == arr[i] luôn đúng)
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }

        }
        return null;
    }
}

Hiện tại mã đang lỗi khi luôn trả về phần tử đầu tiên của mảng

Hãy  đưa ra một ca kiểm thử cụ thể và tối ưu thuật toán bằng cách sử dụng HashSet để tăng cao hiệu xuất

Tất cả nằm trong một khối code mardown

Trả lời của AI: 
/*
 * CODE AUDIT REPORT
 * =================
 * Vấn đề:
 * - Vòng lặp bên trong bắt đầu với j = i.
 * - Khi đó arr[i] sẽ được so sánh với chính nó (arr[i] == arr[i]),
 *   điều kiện luôn đúng ngay ở lần lặp đầu tiên.
 * - Kết quả: phương thức luôn trả về phần tử đầu tiên của mảng.
 *
 * Ca kiểm thử tái hiện lỗi:
 */
int[] testCase = {5, 8, 3, 8, 9};

/*
 * Kết quả mong đợi:
 *   8 (vì 8 là phần tử xuất hiện lặp lại đầu tiên)
 *
 * Kết quả thực tế của mã lỗi:
 *   5
 *
 * Diễn giải:
 *   i = 0, j = 0
 *   arr[0] == arr[0] => 5 == 5 => true
 *   return 5
 */

/*
 * Cách sửa tối thiểu:
 * ------------------
 * Bắt đầu j từ i + 1 để tránh tự so sánh.
 *
 * Độ phức tạp:
 *   Time: O(n²)
 *   Space: O(1)
 */
public static Integer findDuplicateFixed(int[] arr) {
    for (int i = 0; i < arr.length; i++) {
        for (int j = i + 1; j < arr.length; j++) {
            if (arr[i] == arr[j]) {
                return arr[i];
            }
        }
    }
    return null;
}

/*
 * Tối ưu bằng HashSet:
 * -------------------
 * Ý tưởng:
 * - Duyệt mảng từ trái sang phải.
 * - Nếu phần tử đã tồn tại trong HashSet => tìm thấy phần tử trùng lặp đầu tiên.
 * - Nếu chưa tồn tại => thêm vào HashSet.
 *
 * Độ phức tạp:
 *   Time: O(n)
 *   Space: O(n)
 */
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        if (arr == null || arr.length == 0) {
            return null;
        }

        Set<Integer> seen = new HashSet<>();

        for (int value : arr) {
            if (seen.contains(value)) {
                return value;
            }
            seen.add(value);
        }

        return null;
    }

    public static void main(String[] args) {

        int[] testCase = {5, 8, 3, 8, 9};

        Integer result = findDuplicate(testCase);

        System.out.println("Expected: 8");
        System.out.println("Actual  : " + result);
    }
}