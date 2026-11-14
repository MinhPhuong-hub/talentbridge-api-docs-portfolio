# GitHub REST API — Báo cáo kiểm tra API Contract cho endpoint Pull Request

**Ngôn ngữ:** [English](API-AUDIT.md) | **Tiếng Việt**

**Ngày kiểm tra:** 14/11/2026  
**API:** GitHub REST API  
**Endpoint:** `GET /repos/{owner}/{repo}/pulls/{pull_number}`  
**Phiên bản API được yêu cầu và máy chủ xác nhận:** `2026-03-10`  
**Đối tượng kiểm tra:** Repository `OpenAPITools/openapi-generator`, Pull Request `#25673`  
**Môi trường:** Windows PowerShell; request không xác thực đến repository công khai  
**Kết quả:** Không phát hiện sai lệch **trong phạm vi các kiểm tra đã thực hiện**.

## 1. Mục tiêu và phạm vi

Đối chiếu một số phản hồi thực tế từ endpoint **Get a pull request** của GitHub với đặc tả OpenAPI đã công bố. Phạm vi kiểm tra bao gồm mã trạng thái HTTP, ba thuộc tính trong response, sự hiện diện của toàn bộ thuộc tính bắt buộc ở cấp cao nhất, một số HTTP response header và nội dung error response quan sát được.

Đây là một **bài kiểm tra API contract có phạm vi giới hạn**, không phải kiểm chứng toàn diện API hay đánh giá bảo mật.

## 2. Nguồn tham chiếu và dữ liệu kiểm thử

- [GitHub REST API — Get a pull request](https://docs.github.com/en/rest/pulls/pulls#get-a-pull-request)
- [Kho đặc tả OpenAPI do GitHub công bố](https://github.com/github/rest-api-description)
- File OpenAPI đã sử dụng: [`descriptions/api.github.com/api.github.com.2026-03-10.json`](https://github.com/github/rest-api-description/blob/main/descriptions/api.github.com/api.github.com.2026-03-10.json)
- Tài nguyên thật: [OpenAPI Generator PR #25673](https://github.com/OpenAPITools/openapi-generator/pull/25673)
- Tài nguyên cho negative test: PR số `999999999` trong cùng repository (không tồn tại tại thời điểm kiểm tra)

Schema của response `200` trong đặc tả công bố tham chiếu tới:

```json
{"$ref":"#/components/schemas/pull-request"}
```

File đặc tả đã được tải về máy để kiểm tra (14.160.984 byte tại thời điểm thử nghiệm). Các phép kiểm tra dưới đây được thực hiện ngày 14/11/2026.

## 3. Kết quả kiểm thử

| ID | Nội dung kiểm tra | Kết quả mong đợi | Kết quả quan sát | Trạng thái |
| --- | --- | --- | --- | --- |
| TC-01 | Truy xuất PR #25673 có tồn tại | HTTP `200` | HTTP `200`; số PR `25673`, trạng thái `open`, tiêu đề khớp | PASS |
| TC-02 | Đối chiếu kiểu dữ liệu của các thuộc tính đã chọn với schema `pull-request` | `number`: integer; `state`: string; `title`: string | `Int32`, `String`, `String` trong PowerShell | PASS |
| TC-03 | Kiểm tra giá trị enum của `state` | `open` hoặc `closed` | `open` | PASS |
| TC-04 | Kiểm tra sự hiện diện của ba thuộc tính bắt buộc đã chọn | Có `number`, `state`, `title` | Đủ cả ba thuộc tính | PASS |
| TC-05 | Kiểm tra toàn bộ thuộc tính bắt buộc ở cấp cao nhất | Không thiếu thuộc tính nào | Lệnh kiểm tra không in ra tên thuộc tính bị thiếu | PASS |
| TC-06 | Truy xuất PR #999999999 không tồn tại | HTTP `404` | HTTP `404` | PASS |
| TC-07 | Quan sát nội dung error response `404` | Có thông tin lỗi dễ đọc | JSON chứa `message`, `documentation_url`, `status` | OBSERVED |
| TC-08 | Kiểm tra một số HTTP response header | Content-Type là JSON và phiên bản API được chọn đúng | `application/json; charset=utf-8`; `2026-03-10` | PASS |

**Quan trọng:** Error body `404` đã được xem xét nhưng **chưa được đối chiếu với toàn bộ error-response schema**. Trạng thái `OBSERVED` không có nghĩa là đã xác nhận response tuân thủ hoàn toàn schema.

## 4. Bằng chứng kiểm thử

### 4.1. Response thành công

Request:

```powershell
$r = Invoke-WebRequest -UseBasicParsing `
  -Uri "https://api.github.com/repos/OpenAPITools/openapi-generator/pulls/25673" `
  -Headers @{Accept="application/vnd.github+json"; "X-GitHub-Api-Version"="2026-03-10"}
$j = $r.Content | ConvertFrom-Json
[pscustomobject]@{StatusCode=$r.StatusCode; Number=$j.number; State=$j.state; Title=$j.title}
```

Output quan sát được:

```text
StatusCode Number State Title
---------- ------ ----- -----
       200  25673 open  docs: correct npx package resolution guidance
```

PowerShell nhận diện `number` là `Int32`, còn `state` và `title` là `String`. Giá trị `state` bằng `open`, thuộc tập giá trị enum được schema công bố cho phép (`open`, `closed`).

### 4.2. Kiểm tra OpenAPI Schema

Đặc tả OpenAPI JSON đã tải được đọc bằng PowerShell:

```powershell
$spec = Get-Content "$HOME\github-openapi-2026-03-10.json" -Raw | ConvertFrom-Json
$pullSchema = $spec.components.schemas.'pull-request'
$pullSchema.properties | Select-Object number, state, title | ConvertTo-Json -Depth 5
```

Các khai báo contract có liên quan:

| Thuộc tính | Khai báo trong contract | Giá trị/kiểu dữ liệu quan sát được |
| --- | --- | --- |
| `number` | `type: integer`; bắt buộc | `25673` / `Int32` |
| `state` | `type: string`; enum `open`, `closed`; bắt buộc | `open` / `String` |
| `title` | `type: string`; bắt buộc | `docs: correct npx package resolution guidance` / `String` |

Tất cả tên thuộc tính bắt buộc ở cấp cao nhất được kiểm tra bằng lệnh:

```powershell
$pullSchema.required | Where-Object {
    $j.PSObject.Properties.Name -notcontains $_
}
```

**Kết quả quan sát:** Không có output (không phát hiện tên thuộc tính bắt buộc nào bị thiếu ở cấp cao nhất). Phép kiểm tra này chỉ xác minh **sự hiện diện của thuộc tính**; chưa xác minh kiểu dữ liệu, khả năng nhận giá trị `null` hay toàn bộ ràng buộc của từng thuộc tính bắt buộc.

### 4.3. Pull Request không tồn tại

Endpoint được gọi với số PR `999999999`. Server trả về HTTP `404` và JSON body như sau:

```json
{
  "message": "Not Found",
  "documentation_url": "https://docs.github.com/rest/pulls/pulls#get-a-pull-request",
  "status": "404"
}
```

Trong response quan sát được, thuộc tính JSON `status` là **chuỗi**. Báo cáo **không kết luận đây là lỗi contract**, vì kiểu dữ liệu của thuộc tính này trong error-response schema chưa được kiểm tra.

### 4.4. Một số response header

Các header quan sát được trong request thành công:

| Header | Giá trị quan sát được |
| --- | --- |
| `Content-Type` | `application/json; charset=utf-8` |
| `x-github-api-version-selected` | `2026-03-10` |
| `X-RateLimit-Limit` | `60` |
| `X-RateLimit-Remaining` | `59` |
| `X-RateLimit-Used` | `1` |
| `X-RateLimit-Resource` | `core` |
| `Date` | `Sat, 14 Nov 2026 12:59:08 GMT` |

Response cũng chứa GitHub request ID và `ETag`. Các giá trị rate limit chỉ phản ánh **phản hồi cụ thể tại thời điểm đó**, không phải cam kết quota chung cho mọi người dùng.

## 5. Phát hiện và giới hạn

**Phát hiện:** Không ghi nhận sai lệch trong các phép kiểm tra đã chọn khi đối chiếu với đặc tả `2026-03-10` đã tải về.

**Chưa kiểm tra:**

- Xác thực schema đệ quy đầy đủ cho response `200` (object lồng nhau, array, format và các ràng buộc bổ sung)
- Xác thực toàn bộ schema của error body `404`
- Hành vi xác thực, phân quyền, repository riêng tư và ranh giới quyền truy cập
- Các mã trạng thái khác, trường hợp hết rate limit, conditional request hoặc thao tác ghi
- Sự khác biệt giữa các PR, repository hoặc phiên bản API khác nhau

Dữ liệu response và trạng thái PR có thể thay đổi theo thời gian. Chạy lại kiểm thử sau này có thể nhận các giá trị khác mà không nhất thiết là API bị regression (hồi quy lỗi).

## 6. Hướng mở rộng

Nếu mở rộng bài audit, bước tiếp theo có giá trị nhất là xác thực toàn bộ response `200` bằng một công cụ tương thích OpenAPI, đối chiếu với schema `pull-request` đã công bố. Cần ghi lại tên công cụ, phiên bản, câu lệnh và kết quả gốc, không chỉnh sửa. **Không bổ sung kết luận PASS cho những kiểm thử chưa thực sự được chạy.**
