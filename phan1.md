Phần 1 - Phân tích logic

Lỗi nằm ở đây:

if (StringUtils.hasText(jwt) && tokenProvider.validateToken(jwt, null)) {

Bạn đang truyền:

tokenProvider.validateToken(jwt, null)

Trong khi theo cách triển khai JWT phổ biến trong Spring Security:

public boolean validateToken(String token, UserDetails userDetails) {
String username = extractUsername(token);

    return username.equals(userDetails.getUsername())
            && !isTokenExpired(token);
}

thì validateToken() cần một UserDetails hợp lệ để:

So sánh username trong JWT với username trong hệ thống.
Kiểm tra token hết hạn hay chưa.
Luồng hiện tại
Lấy JWT
↓
validateToken(jwt, null)
↓
validateToken cần userDetails
↓
userDetails = null
↓
false hoặc NullPointerException
↓
Không load UserDetails
↓
Không tạo Authentication
↓
SecurityContextHolder rỗng
↓
403 Forbidden
Vấn đề tư duy

Code đang làm:

validate token
↓
load UserDetails

Trong khi đúng phải là:

Lấy username từ JWT
↓
load UserDetails
↓
validate token với UserDetails
↓
tạo Authentication
↓
đưa vào SecurityContextHolder