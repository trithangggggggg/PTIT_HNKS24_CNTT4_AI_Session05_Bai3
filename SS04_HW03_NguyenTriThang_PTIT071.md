Phân tích lý do prompt thô dễ bỏ sót lỗi

Prompt chung chung như "Mã này bị lỗi gì?" rất dễ khiến AI bỏ sót lỗi logic vì đoạn code hoàn toàn hợp lệ về mặt cú pháp và không phát sinh lỗi khi biên dịch. AI có thể chỉ kiểm tra lỗi syntax hoặc các vấn đề phổ biến mà không phân tích kỹ hành vi thực tế của chương trình.

Ngoài ra, prompt không cung cấp ca kiểm thử cụ thể nên AI khó phát hiện được trường hợp vòng lặp bên trong bắt đầu từ j = i khiến phần tử tự so sánh với chính nó. Vì vậy, với mảng {1, 2, 3, 4}, chương trình vẫn trả về 1 mặc dù không có phần tử nào bị trùng lặp.

Nội dung Prompt tối ưu mới thiết kế

Vai trò: Hãy đóng vai trò là một Code Auditor có kinh nghiệm phân tích lỗi logic và tối ưu hiệu năng trong Java.

Mục tiêu: Phân tích và sửa lỗi của hàm tìm phần tử trùng lặp đầu tiên.

Ngữ cảnh:

public class DuplicateFinder {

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

Ca kiểm thử:

Mảng đầu vào: {1, 2, 3, 4}
Kết quả mong đợi: null
Kết quả thực tế: 1

Ràng buộc:

Giải thích nguyên nhân gây lỗi logic.
Chỉ rõ tại sao phần tử tự so sánh với chính nó.
Sửa lại thuật toán bằng HashSet.
Tối ưu độ phức tạp từ O(N²) xuống O(N).
Sử dụng Java 11.
Trả về mã nguồn Java hoàn chỉnh.
Mã nguồn Java đã sửa
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        Set<Integer> visited = new HashSet<>();

        for (int value : arr) {
            if (visited.contains(value)) {
                return value;
            }
            visited.add(value);
        }

        return null;
    }

}