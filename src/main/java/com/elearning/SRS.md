# SRS - Tính năng Chấm bài chéo (Peer Review)

## 1. Bối cảnh / Yêu cầu gốc

> "Khóa học đông quá giảng viên chấm bài không xuể. Anh muốn làm tính năng Chấm bài chéo.
> Khi học viên nộp một bài tập (Submission), hệ thống sẽ tự động chỉ định ngẫu nhiên 2 học viên
> khác (trong cùng khóa học đó) để làm Người chấm bài (Reviewer). Hai người này sẽ nhập điểm độc
> lập. Điểm chính thức của bài tập đó sẽ là điểm trung bình cộng của 2 người chấm. Lưu ý tuyệt đối
> không được phân công học viên tự chấm bài của chính mình."
> — Giám đốc Đào tạo

## 2. Entity thiết kế thêm

Base Code hiện có sẵn 2 entity: `User` (id, fullName, email, password, role) và
`Course` (id, title, description, instructor -> User).

Thiết kế thêm 3 entity mới:

### 2.1. Assignment (Bài tập)
| Field | Kiểu | Ghi chú |
|---|---|---|
| id | Long | PK |
| title | String | Tên bài tập |
| description | String | Mô tả |
| course | Course (ManyToOne) | Bài tập thuộc 1 Course |

### 2.2. Submission (Bài nộp)
| Field | Kiểu | Ghi chú |
|---|---|---|
| id | Long | PK |
| assignment | Assignment (ManyToOne) | Bài nộp cho bài tập nào |
| owner | User (ManyToOne) | Học viên nộp bài |
| content | String | Nội dung / link bài làm |
| status | Enum: `PENDING`, `COMPLETED` | Mặc định `PENDING` khi tạo mới |
| finalScore | Double (nullable) | Chỉ có giá trị khi `status = COMPLETED` |
| createdAt | LocalDateTime | Thời điểm nộp |

### 2.3. PeerReview (Phân công chấm chéo)
| Field | Kiểu | Ghi chú |
|---|---|---|
| id | Long | PK |
| submission | Submission (ManyToOne) | Bài nộp được chấm |
| reviewer | User (ManyToOne) | Học viên được phân công chấm |
| score | Double (nullable) | `null` = chưa chấm; có giá trị = đã chấm |
| comment | String (nullable) | Nhận xét (tuỳ chọn) |

Ràng buộc: `UNIQUE(submission_id, reviewer_id)` — 1 reviewer chỉ được phân công 1 lần
cho cùng 1 submission (không phân công trùng).

## 3. Sơ đồ quan hệ (ERD)
erDiagram
  USER ||--o| COURSE : instructs
  USER ||--o| SUBMISSION : owns
  USER ||--o| PEER_REVIEW : reviews
  COURSE ||--o| ASSIGNMENT : contains
  ASSIGNMENT ||--o| SUBMISSION : receives
  SUBMISSION ||--o| PEER_REVIEW : has

  USER {
    Long id PK
    String fullName
    String email
    String password
    String role
  }
  COURSE {
    Long id PK
    String title
    String description
    Long instructor_id FK
  }
  ASSIGNMENT {
    Long id PK
    String title
    String description
    Long course_id FK
  }
  SUBMISSION {
    Long id PK
    Long assignment_id FK
    Long owner_id FK
    String content
    String status
    Double finalScore
    DateTime createdAt
  }
  PEER_REVIEW {
    Long id PK
    Long submission_id FK
    Long reviewer_id FK
    Double score
    String comment
  }

User (1) ─────< (n) Course.instructor
User (1) ─────< (n) Submission.owner
User (1) ─────< (n) PeerReview.reviewer

Course (1) ─────< (n) Assignment.course
Assignment (1) ─────< (n) Submission.assignment
Submission (1) ─────< (n) PeerReview.submission

![alt text](image-1.png)

Nói cách khác: mỗi `Submission` có đúng 2 bản ghi `PeerReview` liên kết tới (2 reviewer),
và mỗi bản ghi `PeerReview` trỏ tới đúng 1 `User` khác `owner` của `Submission` đó.

## 4. Quy tắc phân công ngẫu nhiên

Khi 1 `Submission` mới được tạo (học viên vừa nộp bài):

1. Xác định `Course` của `Submission` (thông qua `Submission -> Assignment -> Course`).
2. Lấy danh sách "ứng viên" reviewer hợp lệ = **học viên đã tham gia cùng khóa học đó**,
   **loại trừ** chính người nộp bài (`owner`).
3. Nếu số ứng viên hợp lệ **< 2** → từ chối, ném lỗi nghiệp vụ (400) — *"Không đủ người chấm
   trong khóa học"*.
4. Chọn **ngẫu nhiên** (dùng `Collections.shuffle`, không xếp theo thứ tự / không lấy ID nhỏ nhất)
   đúng **2** học viên từ danh sách ứng viên.
5. Tạo 2 bản ghi `PeerReview` (score = null) gắn với `Submission` vừa tạo.
6. Reviewer **không bao giờ** là `owner` của chính `Submission` đó (đã loại trừ ở bước 2, và
   được kiểm tra chặn lại lần nữa ở tầng Service khi chấm điểm, để phòng vệ 2 lớp).

> **Ghi chú / giả định quan trọng:** Base Code hiện tại **không có** bảng Enrollment
> (quan hệ User \<-\> Course dạng "học viên đăng ký khóa học nào"). Do đó, để xác định
> "học viên đã tham gia khóa học", nhóm dùng định nghĩa thực tế nhất có thể suy ra từ dữ liệu
> hiện có: **học viên được coi là đã tham gia 1 Course nếu học viên đó đã từng nộp ít nhất 1
> Submission cho 1 Assignment thuộc Course đó**. Đây là cách tiếp cận hợp lý trong phạm vi
> Base Code hiện tại, không phá vỡ cấu trúc cũ. Nếu dự án có thêm bảng `Enrollment` trong
> tương lai, chỉ cần thay đổi query lấy danh sách ứng viên trong `SubmissionRepository`.

## 5. Quy tắc tính điểm

1. Trạng thái ban đầu của một `Submission` mới là `PENDING`.
2. Mỗi `PeerReview` được reviewer nhập điểm độc lập (không thấy điểm của reviewer còn lại).
3. Điểm chấm hợp lệ trong khoảng `[0, 10]`; ngoài khoảng này → lỗi 400.
4. `finalScore` của `Submission` **chỉ** được tính và cập nhật khi **cả 2** `PeerReview`
   thuộc submission đó đều đã có `score` (khác `null`).
5. Khi đủ điều kiện ở (4): `finalScore = (score1 + score2) / 2`, đồng thời chuyển
   `status` của `Submission` từ `PENDING` sang `COMPLETED`.
6. Một reviewer chỉ được chấm đúng `PeerReview` được phân công cho mình (kiểm tra
   `reviewerId` khớp với `PeerReview.reviewer.id`), nếu không → lỗi 403.
7. Tuyệt đối chặn việc 1 học viên chấm bài của chính mình → lỗi 403 (được đảm bảo ở
   cả bước phân công lẫn bước chấm điểm).

## 6. API cung cấp

| Method | Endpoint | Mô tả |
|---|---|---|
| POST | `/api/v1/peer-reviews/submissions` | Học viên nộp bài (`userId`, `assignmentId`, `content`) → tự động phân công 2 reviewer |
| POST | `/api/v1/peer-reviews/grade` | Reviewer nhập điểm (`reviewerId`, `reviewId`, `score`) |
| GET | `/api/v1/peer-reviews/submissions/{id}` | Xem chi tiết submission (status, finalScore) |
| GET | `/api/v1/peer-reviews/submissions/{id}/reviews` | Xem danh sách các lượt chấm của 1 submission |

## 7. Xử lý ngoại lệ (Nhiệm vụ 3)

Tái sử dụng `BusinessException(code, message)` + `GlobalExceptionHandler` sẵn có, bổ sung:

| Tình huống | HTTP Status | Message |
|---|---|---|
| Không đủ học viên trong khóa học để phân công | 400 | "Không đủ học viên trong khóa học..." |
| Điểm chấm ngoài khoảng [0,10] hoặc null | 400 | "Điểm chấm không hợp lệ..." |
| Reviewer không được phân công cho lượt chấm đó | 403 | "Bạn không được phân công chấm bài nộp này" |
| Học viên tự chấm bài của chính mình | 403 | "Không được phép tự chấm bài của chính mình" |
| Không tìm thấy User / Assignment / Submission / PeerReview | 404 | "Không tìm thấy ... với id: ..." |
| Dữ liệu đầu vào sai định dạng | 400 | "Dữ liệu không hợp lệ: ..." |