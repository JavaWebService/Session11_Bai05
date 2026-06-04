# SÁNG TẠO: XÂY DỰNG CHIẾN LƯỢC KIỂM THỬ CHO HỆ THỐNG BOOKING SERVICE

## PHẦN 1 - PHÂN TÍCH LOGIC

## 1. Bối cảnh hệ thống

Hệ thống Booking Service gồm nhiều thành phần chính như:

* `UserService`: quản lý thông tin người dùng.
* `BookingService`: xử lý nghiệp vụ đặt lịch hẹn.
* `NotificationService`: gửi email hoặc SMS thông báo.
* Các service giao tiếp với nhau thông qua API REST.

Khi hệ thống phát triển lớn hơn, số lượng tính năng tăng lên và nhiều lập trình viên cùng tham gia phát triển, việc kiểm thử thủ công không còn đủ hiệu quả. Nếu không có chiến lược kiểm thử rõ ràng, hệ thống dễ phát sinh lỗi khi các service tương tác với nhau.

---

## 2. Thách thức kiểm thử khi hệ thống có nhiều service

Khi hệ thống có nhiều service giao tiếp qua API REST, việc kiểm thử trở nên phức tạp hơn so với một ứng dụng đơn giản.

Một số thách thức thường gặp:

### 2.1. Lỗi xảy ra ở điểm giao tiếp giữa các service

Một service có thể chạy đúng khi kiểm thử riêng lẻ, nhưng khi gọi service khác thì lỗi mới xuất hiện.

Ví dụ:

* `BookingService` gọi `UserService` để kiểm tra user có tồn tại không.
* `UserService` thay đổi format response.
* `BookingService` chưa cập nhật theo format mới.
* Kết quả là chức năng đặt lịch bị lỗi.

Đây là loại lỗi mà Unit Test thường khó phát hiện.

### 2.2. Dữ liệu giữa các service có thể không đồng bộ

Ví dụ, user đã bị khóa trong `UserService`, nhưng `BookingService` vẫn cho phép đặt lịch nếu không kiểm tra lại trạng thái user mới nhất.

Điều này gây ra lỗi nghiệp vụ nghiêm trọng.

### 2.3. Lỗi mạng hoặc API bên ngoài

Khi các service gọi nhau qua HTTP, có thể phát sinh các lỗi như:

* Timeout.
* API trả về 500.
* API trả về dữ liệu sai định dạng.
* Service đích tạm thời không hoạt động.

Các lỗi này cần được kiểm thử bằng Integration Test hoặc API Test.

### 2.4. Khó kiểm soát chất lượng khi nhiều lập trình viên cùng phát triển

Khi nhiều người cùng sửa code, một thay đổi nhỏ ở `UserService` có thể làm hỏng `BookingService`. Nếu không có test tự động, lỗi chỉ được phát hiện muộn ở giai đoạn staging hoặc production.

---

## 3. Vì sao chỉ dùng Unit Test là chưa đủ?

Unit Test dùng để kiểm tra từng hàm hoặc từng class độc lập. Ví dụ, kiểm thử riêng hàm:

```java
bookingService.createBooking(...)
```

Unit Test rất quan trọng vì chạy nhanh, dễ viết và giúp kiểm tra logic nhỏ. Tuy nhiên, Unit Test chưa đủ vì nó thường dùng mock cho các dependency.

Ví dụ:

```text
BookingService gọi UserService giả lập bằng Mockito.
```

Khi dùng mock, test có thể passed, nhưng trong thực tế `UserService` thật có thể trả response khác, gây lỗi.

Do đó, Unit Test không thể đảm bảo đầy đủ rằng:

* API giữa các service hoạt động đúng.
* JSON request/response đúng định dạng.
* Database query hoạt động đúng.
* Transaction rollback đúng.
* HTTP status code trả về đúng.
* Luồng nghiệp vụ từ đầu đến cuối hoạt động đúng.

Vì vậy, cần kết hợp thêm Integration Test, API Test và End-to-End Test.

---

## 4. Vai trò của Integration Test

Integration Test kiểm tra sự phối hợp giữa nhiều thành phần trong hệ thống.

Ví dụ:

* `BookingService` làm việc với database.
* `BookingService` gọi `UserService`.
* `BookingService` gọi `NotificationService`.
* Controller gọi Service và Repository đúng cách.

Integration Test giúp phát hiện lỗi mà Unit Test khó bắt được, ví dụ:

* Sai cấu hình Spring Bean.
* Sai query JPA.
* Sai transaction.
* Sai mapping entity.
* Sai cấu hình REST client.
* Response từ service khác không đúng như kỳ vọng.

Trong hệ thống Booking, Integration Test nên được dùng để kiểm tra các luồng như:

```text
Tạo booking thành công
Tạo booking thất bại vì user không tồn tại
Tạo booking thất bại vì lịch đã bị đặt
Tạo booking xong thì gửi notification
```

---

## 5. Vai trò của API Test

API Test kiểm tra trực tiếp các endpoint REST.

Ví dụ:

```http
POST /api/bookings
GET /api/bookings/{id}
DELETE /api/bookings/{id}
```

API Test giúp đảm bảo:

* URL đúng.
* HTTP Method đúng.
* Request body đúng.
* Response body đúng.
* HTTP status code đúng.
* Validation hoạt động đúng.
* JSON trả về đúng cấu trúc.

Ví dụ, khi client gửi request thiếu `userId`, hệ thống phải trả:

```json
{
  "status": 400,
  "message": "userId không được để trống"
}
```

API Test rất quan trọng vì frontend/mobile app không gọi trực tiếp Service class, mà gọi qua REST API.

---

## 6. Vai trò của End-to-End Test

End-to-End Test kiểm tra toàn bộ luồng nghiệp vụ giống như người dùng thật.

Ví dụ luồng đặt lịch hoàn chỉnh:

```text
1. Người dùng đăng nhập.
2. Người dùng chọn dịch vụ.
3. Người dùng chọn thời gian.
4. Hệ thống tạo booking.
5. Hệ thống gửi email/SMS thông báo.
6. Người dùng xem lại lịch hẹn đã đặt.
```

End-to-End Test giúp đảm bảo toàn bộ hệ thống hoạt động đúng từ đầu đến cuối.

Tuy nhiên, loại test này thường chạy chậm, khó bảo trì và dễ bị ảnh hưởng bởi môi trường, nên không nên viết quá nhiều. Chỉ nên dùng cho các luồng nghiệp vụ quan trọng nhất.

---

# PHẦN 2 - THIẾT KẾ CHIẾN LƯỢC KIỂM THỬ

## 1. Mô hình Test Pyramid phù hợp

Hệ thống nên áp dụng mô hình Test Pyramid:

```text
         End-to-End Test
        Integration/API Test
             Unit Test
```

Tỷ lệ đề xuất:

| Loại test                   | Tỷ lệ tương đối | Mục đích                                            |
| --------------------------- | --------------: | --------------------------------------------------- |
| Unit Test                   |       60% - 70% | Kiểm tra logic nhỏ, chạy nhanh                      |
| Integration Test / API Test |       20% - 30% | Kiểm tra tương tác giữa các thành phần              |
| End-to-End Test             |        5% - 10% | Kiểm tra luồng nghiệp vụ quan trọng từ đầu đến cuối |

Lý do chọn mô hình này:

* Unit Test nhiều nhất vì nhanh, dễ chạy khi build.
* Integration/API Test ở mức vừa phải để kiểm tra giao tiếp giữa các tầng và service.
* End-to-End Test ít hơn vì chậm, nhưng vẫn cần cho các luồng quan trọng.

---

## 2. Công cụ kiểm thử phù hợp

## 2.1. JUnit 5

JUnit 5 dùng để viết và chạy test trong Java.

Dùng cho:

* Unit Test.
* Integration Test.
* Test các method trong Service.

Ví dụ:

```text
Kiểm thử BookingService.createBooking()
```

---

## 2.2. Mockito

Mockito dùng để tạo mock object.

Dùng khi muốn kiểm thử một class mà không cần gọi dependency thật.

Ví dụ:

```text
Mock UserService khi test BookingService
Mock NotificationService khi test BookingService
```

Mockito giúp kiểm tra:

* Dependency có được gọi không.
* Dependency được gọi bao nhiêu lần.
* Dependency được gọi với tham số nào.

---

## 2.3. AssertJ

AssertJ dùng để viết assertion dễ đọc hơn.

Ví dụ:

```java
assertThat(result.getStatus()).isEqualTo("CONFIRMED");
```

AssertJ giúp test rõ ràng và dễ hiểu hơn so với assertion truyền thống.

---

## 2.4. Spring Boot Test

`@SpringBootTest` dùng để chạy test với Spring Context đầy đủ.

Dùng cho Integration Test khi cần kiểm tra nhiều tầng cùng lúc:

```text
Controller → Service → Repository → Database
```

Loại test này gần với thực tế hơn Unit Test, nhưng chạy chậm hơn.

---

## 2.5. @DataJpaTest

`@DataJpaTest` dùng để kiểm thử tầng Repository.

Dùng để kiểm tra:

* Query JPA.
* Mapping entity.
* Constraint trong database.
* Repository method hoạt động đúng.

Ví dụ:

```text
Kiểm tra findBookingByUserId()
Kiểm tra findAvailableTimeSlots()
```

---

## 2.6. @WebMvcTest

`@WebMvcTest` dùng để kiểm thử Controller mà không cần chạy toàn bộ ứng dụng.

Dùng để kiểm tra:

* Endpoint.
* Request body.
* Validation.
* HTTP status code.
* JSON response.

Ví dụ:

```text
POST /api/bookings thiếu userId → trả 400
```

---

## 2.7. REST Assured

REST Assured dùng để viết API Test theo cách gần giống client thật.

Dùng để kiểm tra:

* API endpoint.
* HTTP method.
* Header.
* Request body.
* Response body.
* Status code.

Ví dụ:

```text
POST /api/bookings trả về 201 Created khi đặt lịch thành công
```

REST Assured phù hợp cho kiểm thử API ở mức tích hợp hoặc staging.

---

## 3. Sử dụng JaCoCo để đo Coverage

JaCoCo là công cụ đo độ phủ mã nguồn trong Java.

Nên dùng JaCoCo để đo:

* Line Coverage.
* Branch Coverage.
* Method Coverage.
* Class Coverage.

Theo yêu cầu bài toán, hệ thống cần đạt:

```text
Line Coverage tối thiểu: 80%
Branch Coverage tối thiểu: 70%
```

## 3.1. Vì sao cần ngưỡng coverage tối thiểu?

Ngưỡng coverage giúp đảm bảo đội phát triển không bỏ qua test khi thêm tính năng mới.

Nếu không đặt ngưỡng tối thiểu, lập trình viên có thể viết thêm code nhưng không viết test, làm chất lượng hệ thống giảm dần theo thời gian.

Ví dụ:

```text
Nếu coverage dưới 80%, build fail.
Nếu branch coverage dưới 70%, build fail.
```

Điều này giúp phát hiện sớm rủi ro ngay trong quá trình build.

## 3.2. Lưu ý khi dùng coverage

Coverage cao không đảm bảo hệ thống không có bug. Tuy nhiên, coverage là chỉ số quan trọng để đánh giá mức độ kiểm thử.

Cần kết hợp:

```text
Coverage + Test case nghiệp vụ + Test case lỗi + Test giá trị biên
```

Không nên chỉ chạy theo con số coverage mà bỏ qua chất lượng test.

---

## 4. Kiểm thử giao tiếp giữa các service thông qua API

Vì các service giao tiếp qua REST API, cần kiểm thử các tình huống sau:

## 4.1. Kiểm thử BookingService gọi UserService

Ví dụ:

```text
BookingService cần kiểm tra user tồn tại trước khi tạo booking.
```

Test cần bao phủ:

* User tồn tại → cho phép đặt lịch.
* User không tồn tại → trả lỗi.
* User bị khóa → không cho đặt lịch.
* UserService timeout → BookingService xử lý lỗi phù hợp.

---

## 4.2. Kiểm thử BookingService gọi NotificationService

Sau khi đặt lịch thành công, hệ thống cần gửi thông báo.

Test cần bao phủ:

* Gửi notification thành công.
* NotificationService lỗi nhưng booking vẫn được tạo hoặc rollback tùy nghiệp vụ.
* NotificationService timeout.
* NotificationService trả response sai định dạng.

---

## 4.3. Kiểm thử hợp đồng API

Khi nhiều service giao tiếp với nhau, cần thống nhất contract API.

Ví dụ response của `UserService`:

```json
{
  "id": 1,
  "username": "huy",
  "status": "ACTIVE"
}
```

Nếu `UserService` đổi field `status` thành `userStatus`, `BookingService` có thể bị lỗi. Vì vậy cần có API Test hoặc Contract Test để phát hiện thay đổi phá vỡ tương thích.

---

## 5. Tự động chạy test trong quá trình build

Để giảm kiểm thử thủ công, cần tự động chạy test khi build project.

Quy trình đề xuất:

```text
1. Lập trình viên commit code.
2. Hệ thống chạy Unit Test.
3. Hệ thống chạy Integration Test quan trọng.
4. Hệ thống chạy JaCoCo để đo coverage.
5. Nếu test fail hoặc coverage dưới ngưỡng, build fail.
6. Nếu tất cả passed, code mới được merge hoặc release.
```

Việc này giúp phát hiện lỗi sớm trước khi đưa lên staging.

---

## 6. Chiến lược test cụ thể cho Booking System

## 6.1. Unit Test

Áp dụng cho:

* `BookingService`
* `UserService`
* `NotificationService`

Ví dụ test cho `BookingService`:

* Tạo booking thành công.
* Tạo booking thất bại vì user không tồn tại.
* Tạo booking thất bại vì lịch đã được đặt.
* Hủy booking thành công.
* Không cho hủy booking đã hoàn thành.
* Không cho đặt lịch với thời gian trong quá khứ.

---

## 6.2. Repository Test

Dùng `@DataJpaTest`.

Ví dụ:

* Tìm booking theo userId.
* Tìm booking theo ngày.
* Kiểm tra slot đã được đặt chưa.
* Kiểm tra unique constraint nếu có.

---

## 6.3. Controller Test

Dùng `@WebMvcTest`.

Ví dụ:

* `POST /api/bookings` với body hợp lệ → trả 201.
* Thiếu `userId` → trả 400.
* Sai format ngày giờ → trả 400.
* Booking không tồn tại → trả 404.
* Lỗi nghiệp vụ → trả JSON lỗi chuẩn.

---

## 6.4. Integration Test

Dùng `@SpringBootTest`.

Ví dụ:

* Tạo booking thành công và lưu vào database.
* Tạo booking xong gọi NotificationService.
* User không tồn tại thì không tạo booking.
* Nếu xảy ra lỗi trong quá trình tạo booking, transaction rollback đúng.

---

## 6.5. API Test

Dùng REST Assured.

Ví dụ:

* Gửi request thật đến API tạo booking.
* Kiểm tra status code.
* Kiểm tra JSON response.
* Kiểm tra dữ liệu được lưu đúng.

---

## 6.6. End-to-End Test

Chỉ dùng cho các luồng quan trọng:

* Người dùng tạo lịch hẹn thành công.
* Người dùng hủy lịch hẹn.
* Admin xem danh sách booking.
* Hệ thống gửi thông báo sau khi booking thành công.

---

## 7. Đề xuất tiêu chuẩn chất lượng

Dự án nên đặt các tiêu chuẩn sau:

| Tiêu chí                      |                            Mục tiêu |
| ----------------------------- | ----------------------------------: |
| Line Coverage                 |                       Tối thiểu 80% |
| Branch Coverage               |                       Tối thiểu 70% |
| Unit Test                     |            Chạy trong mỗi lần build |
| Integration Test              |   Chạy trước khi merge hoặc release |
| API Test                      |      Chạy ở môi trường test/staging |
| End-to-End Test               | Chạy cho luồng nghiệp vụ quan trọng |
| Lỗi nghiêm trọng trên staging |                    Dưới 2 lỗi/tháng |

---

## 8. Kết luận

Chỉ sử dụng Unit Test là chưa đủ cho hệ thống Booking Service vì lỗi thường xuất hiện khi các service giao tiếp với nhau qua API REST.

Chiến lược kiểm thử phù hợp là kết hợp nhiều tầng test theo mô hình Test Pyramid:

```text
Nhiều Unit Test
Vừa đủ Integration/API Test
Ít nhưng chất lượng End-to-End Test
```

Bên cạnh đó, cần dùng JaCoCo để đo coverage và thiết lập ngưỡng tối thiểu:

```text
Line Coverage >= 80%
Branch Coverage >= 70%
```

Việc tự động chạy test trong quá trình build giúp phát hiện lỗi sớm, giảm kiểm thử thủ công, tăng độ ổn định của hệ thống và giúp đội phát triển tự tin hơn khi thay đổi hoặc mở rộng tính năng.
