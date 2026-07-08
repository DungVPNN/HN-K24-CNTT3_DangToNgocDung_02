# Prompt History

## Nhiệm vụ 1 - Phân tích & Đặc tả yêu cầu

**Prompt 1:**
Tôi đang có 1 project elearning (base code hoàn chỉnh)
Giám đốc yêu cầu làm tính năng chấm chéo (peer review)
Khi học viên nộp bài tập, hệ thống sẽ tự động chỉ định 2 học viên khác (trong cùng khoá học) để làm người chấm.
Họ sẽ chấm độc lập, sau đó điểm trung bình sẽ được lấy làm điểm cuối cùng.
Không được phân công học viên chấm bài của chính mình.

Anh hãy phân tích yêu cầu này, xác định các entity cần thêm và ERD
Xác định quy tắc phân công ngẫu nhiên, quy tắc tính điểm
Xác định các API cần thiết

**Prompt 2:**
Giả sử:
- Học viên A (id=1) là owner của Submission (id=1)
- Base code hiện không có bảng Enrollment (quan hệ user - course).
- Học viên được coi là "đã tham gia khóa học" nếu đã từng nộp ít nhất 1 bài tập (submission)
  của khóa đó.
Trong trường hợp này, anh hãy:viết repository, service, controller cho chức năng nộp bài
**Prompt 3:**  
Dựa trên SRS.md, hãy tạo các Entity, Repository và các annotation JPA phù hợp.
**Prompt 4:**
Viết PeerReviewService bao gồm chức năng submitAssignment() và logic phân công ngẫu nhiên 2 reviewer cho mỗi bài nộp, không được phân công chính chủ bài nộp.

**Prompt 5:**
Viết hàm gradePeerReview() để reviewer chấm điểm bài nộp. Khi đủ 2 lượt chấm thì tính điểm trung bình và cập nhật Submission.

**Prompt 6:**
Viết PeerReviewController với các REST API:
- Nộp bài
- Lấy danh sách bài được phân công
- Chấm bài
- Xem kết quả

**Prompt 7:**
Viết kịch bản test toàn bộ luồng:
- Tạo 3 User
- Tạo Course
- Tạo Assignment
- Nộp bài
- Phân công ngẫu nhiên
- Chấm điểm
- Kiểm tra điểm trung bình
**Prompt 8:**
Kiểm tra toàn bộ project Spring Boot để phát hiện lỗi compile, lỗi import, lỗi dependency và đề xuất cách sửa.

**Prompt 9:**
Viết GlobalExceptionHandler xử lý các trường hợp:
- Không đủ reviewer
- Reviewer không hợp lệ
- Reviewer tự chấm bài mình
- Submission không tồn tại
- Trả về đúng HTTP Status và thông báo lỗi.





