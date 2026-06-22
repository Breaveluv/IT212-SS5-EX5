# BÁO CÁO THIẾT KẾ QUY TRÌNH & PROMPT HỆ THỐNG RATE LIMITER (API GATEWAY SAFEPAY)

## 1. Mô tả ngắn gọn ý đồ thiết kế quy trình 3 bước

Quy trình 3 bước được thiết kế dựa trên nguyên lý cốt lõi của kỹ nghệ phần mềm nâng cao: **"Tư duy chiến lược kiến trúc trước, Hiện thực hóa mã nguồn sau"**. Đối với một hệ thống tài chính nhạy cảm như "SafePay", việc sinh mã nguồn ngay lập tức (Zero-shot) mà không qua phân tích hạ tầng sẽ để lại những lỗ hổng chí mạng về mặt chịu tải, tính đồng bộ và độ sẵn sàng cao (High Availability). 

* **Bước 1: Tư vấn và lựa chọn thuật toán (Tư duy nền tảng):** Khám phá bản chất toán học của các giải pháp giới hạn tần suất. Việc hiểu rõ cơ chế "tràn cửa sổ biên" của Fixed Window hay cơ chế "mượt hóa lưu lượng" của Token Bucket giúp hệ thống đưa ra lựa chọn chính xác, bảo vệ core ứng dụng khỏi các đỉnh traffic bất thường.
* **Bước 2: Phân tích kịch bản giả định phân tán (Thiết kế hạ tầng):** Đưa bài toán từ môi trường thử nghiệm (Single-node) lên môi trường thực tế (Multi-node Cluster). Bước này giải quyết bài toán đồng bộ hóa trạng thái (State Synchronization) giữa các cụm server độc lập đứng sau Load Balancer, dịch chuyển từ Local RAM sang Centralized Cache (Redis).
* **Bước 3: Thiết kế Prompt sinh mã nguồn CoT (Hiện thực hóa & Phòng vệ):** Áp dụng kỹ thuật kích thích tư duy chuỗi suy luận (Chain-of-Thought) để định hướng AI sinh code có cấu trúc chặt chẽ. Bước này không chỉ tập trung vào "Happy Path" (chạy đúng khi hệ thống ổn định) mà đặc biệt chú trọng vào "Edge Case" và cơ chế phòng vệ chống sập (Fail-safe/Fallback Pattern) khi hạ tầng cốt lõi (Redis) gặp sự cố nghiêm trọng.

---

## 2. Nội dung 3 Lượt Prompt Tương Ứng

### Prompt Lượt 1 (Tư vấn thuật toán):
> *"Bạn là một Principal Backend Engineer giàu kinh nghiệm trong lĩnh vực Fintech. Tôi đang thiết kế cổng API Gateway cho ứng dụng tài chính 'SafePay' với quy tắc: Mỗi API Key chỉ được phép gửi tối đa 100 requests trong vòng 1 phút, nếu vượt quá sẽ trả về mã lỗi HTTP 429 (Too Many Requests). Hãy phân tích và so sánh chi tiết 2 thuật toán phổ biến là 'Fixed Window Counter' và 'Token Bucket'. Hãy lập một bảng so sánh Trade-offs rõ ràng giữa chúng dựa trên các tiêu chí: Khả năng xử lý Spike Traffic (Lưu lượng tăng đột biến), Mức độ tiêu thụ bộ nhớ RAM, Độ chính xác về ranh giới thời gian và Độ phức tạp khi triển khai code Java."*

### Prompt Lượt 2 (Kịch bản giả định phân tán):
> *"Tiếp tục bài toán API Gateway của SafePay. Bây giờ hệ thống được mở rộng quy mô (Scale-out) để chạy trên một cụm gồm 3 máy chủ (Distributed System) đặt sau một bộ cân bằng tải (Load Balancer). Nếu chúng ta giữ nguyên logic lưu trữ biến đếm/token trong bộ nhớ cục bộ (Local In-memory) của từng node Spring Boot riêng lẻ, những lỗi logic nghiệp vụ nghiêm trọng nào sẽ xảy ra? Hãy phân tích chi tiết lỗ hổng này và đề xuất giải pháp kiến trúc sử dụng Redis làm kho lưu trữ trạng thái tập trung (Centralized State Store) để đồng bộ hóa dữ liệu cho cả 3 máy chủ."*

### Prompt Lượt 3 (Sinh mã nguồn CoT & Xử lý bẫy ngoại lệ):
> *"Bạn là một Senior Developer chuyên trách tối ưu mã nguồn Production chất lượng cao. Hãy áp dụng cấu trúc tư duy từng bước (Chain-of-Thought) để viết mã nguồn Java Spring Boot triển khai bộ giới hạn tần suất phân tán (Distributed Rate Limiter) tích hợp với Spring Data Redis dựa trên API Key cho hệ thống SafePay. Yêu cầu mã nguồn và cấu trúc logic tuân thủ nghiêm ngặt các bước sau:
> - Bước 3.1: Phân tích tư duy logic thuật toán (Giải thích luồng đi của request và cách sử dụng Lua Script để đảm bảo tính nguyên tử - Atomic, tránh Race Condition).
> - Bước 3.2: Viết mã nguồn Java hoàn chỉnh lớp Interceptor/Filter để chặn và xử lý request qua header 'X-SafePay-API-Key'. Sử dụng RedisTemplate để thực thi file Lua Script.
> - Bước 3.3: Xử lý bẫy ngoại lệ phòng vệ (Fail-safe Fallback Pattern): Nếu cụm Redis đột ngột gặp sự cố (Mất kết nối, sập nguồn), hệ thống SafePay không được phép treo hoặc từ chối toàn bộ giao dịch của khách hàng. Hãy cài đặt cơ chế Fallback trong catch block để ghi log ERROR bằng @Slf4j và CHO PHÉP (Bypass) request đi qua. Hãy giải thích ngắn gọn về rủi ro của quyết định đánh đổi kiến trúc này."*

---

## 3. Nhật Ký Phản Hồi Thực Tế Từ AI (Chat Log Chi Tiết Toàn Bộ 3 Bước)

### ==========================================
### LOG CHAT LƯỢT 1: TƯ VẤN VÀ LỰA CHỌN THUẬT TOÁN
### ==========================================

Chào bạn, với tư cách là kỹ sư hệ thống cho một ứng dụng Fintech như SafePay, tính năng Rate Limiting đóng vai trò là chiếc khiên bảo vệ Core Banking khỏi bị sập do quá tải hoặc bị tấn công ác ý. Dưới đây là phân tích chuyên sâu về hai thuật toán theo yêu cầu của bạn:

#### A. Bản chất và Nguyên lý Hoạt động
1. **Fixed Window Counter (Cửa sổ cố định):**
   - Hệ thống chia trục thời gian thành các khối cố định có độ dài bằng 1 phút (ví dụ: `09:00:00 - 09:01:00`, `09:01:00 - 09:02:00`).
   - Mỗi API Key sẽ gắn với một biến đếm (Counter) đại diện cho cửa sổ thời gian hiện tại.
   - Khi request đến, hệ thống kiểm tra và tăng Counter lên 1. Nếu Counter vượt quá 100, trả về lỗi HTTP 429. Khi bước sang cửa sổ mới, biến đếm được reset về 0.

2. **Token Bucket (Thùng chứa Token):**
   - Mỗi API Key được cấp một chiếc thùng (Bucket) chứa tối đa 100 token.
   - Có một cơ chế nạp định thời (Refill Rate) nạp lại các token vào thùng theo tốc độ quy định (ví dụ: nạp đầy 100 token sau mỗi 60 giây, hoặc nạp mịn 1.66 token mỗi giây).
   - Khi có request đến, hệ thống sẽ cố gắng rút (consume) 1 token từ thùng. Nếu thùng còn token, request được đi tiếp. Nếu thùng rỗng, request bị chặn ngay lập tức và trả về HTTP 429.

#### B. Bảng so sánh Trade-offs chi tiết

| Tiêu chí so sánh | Thuật toán Fixed Window Counter | Thuật toán Token Bucket |
| :--- | :--- | :--- |
| **Xử lý Spike Traffic (Lưu lượng đột biến)** | **Kém (Nguy hiểm):** Bị lỗi tràn biên thời gian (Bursting). Nếu người dùng gửi 100 requests ở giây thứ 59 của phút trước và dội tiếp 100 requests ở giây thứ 01 của phút sau, hệ thống phải chịu tải **200 requests chỉ trong 2 giây**, phá vỡ giới hạn. | **Tốt:** Giới hạn nghiêm ngặt dung lượng tối đa của thùng. Kẻ tấn công tối đa chỉ có thể dội bom bằng đúng số lượng token đang có sẵn trong thùng (`100 req`), sau đó luồng traffic bắt buộc phải chạy chậm lại theo tốc độ nạp token. |
| **Độ chính xác thời gian** | Thấp ở ranh giới giao nhau giữa hai cửa sổ kế cận. | Cao, kiểm soát luồng traffic mượt mà theo thời gian thực (Traffic Smoothing). |
| **Mức độ tiêu thụ bộ nhớ RAM** | **Cực kỳ thấp:** Chỉ cần lưu một cặp Key-Value đơn giản chứa mã API Key và một số nguyên (`Integer`) làm biến đếm. | **Trung bình:** Cần lưu trữ nhiều thông tin hơn bao gồm: Số lượng token hiện tại, Dung lượng tối đa, và Mốc thời gian cập nhật cuối cùng (`last_updated_time`). |
| **Độ phức tạp khi triển khai** | Rất đơn giản, dễ hiểu, dễ code bằng cấu trúc map cơ bản. | Phức tạp hơn, đòi hỏi các công thức toán học tính toán lượng token sinh ra dựa trên khoảng thời gian trênh lệch giữa hai lần request. |

**👉 Đề xuất cho SafePay:** Đối với một hệ thống tài chính yêu cầu độ an toàn tuyệt đối trước các đợt Spike Traffic lớn, **Token Bucket** (hoặc Sliding Window Counter) là giải pháp bắt buộc để loại bỏ hiện tượng Bursting ở ranh giới thời gian.

---

### ==========================================
### LOG CHAT LƯỢT 2: PHÂN TÍCH KỊCH BẢN GIẢ ĐỊNH PHÂN TÁN
### ==========================================

Khi hệ thống SafePay dịch chuyển từ 1 máy chủ lên một cụm gồm 3 máy chủ (Node 1, Node 2, Node 3) đứng sau Load Balancer, việc sử dụng bộ nhớ cục bộ (RAM nội tại của từng node thông qua `ConcurrentHashMap` hay Guava RateLimiter) sẽ gây ra **LỖI LOGIC NGHIỆP VỤ CHÍ MẠNG**:

#### 1. Các lỗi nghiêm trọng khi dùng Local In-Memory trong hệ phân tán

* **Hạn mức bị nhân ba (Rate Limit Bypass):** Load Balancer phân phối traffic theo cơ chế Round-Robin hoặc Least Connections. Nếu một API Key gửi liên tục 300 requests, Load Balancer sẽ chia đều cho 3 máy chủ ứng dụng (mỗi node nhận 100 requests). Do RAM của từng node độc lập hoàn toàn, Node 1 kiểm tra thấy mới nhận 100 request (hợp lệ), Node 2 và 3 cũng tương tự. Kết quả là người dùng đã thực hiện thành công **300 requests/phút**, vượt gấp 3 lần hạn mức quy định của hệ thống SafePay.
* **Bất nhất trạng thái (State Inconsistency):** Người dùng không thể chọn request của họ sẽ nhảy vào máy chủ nào. Nếu Node 1 đã đếm đến 99, nhưng request thứ 100 lại bị Load Balancer đẩy sang Node 2 (mới nhận 5 request), người dùng vẫn truy cập thành công, khiến việc giới hạn tần suất trở nên mất kiểm soát và hoàn toàn phụ thuộc vào thuật toán điều hướng của Load Balancer.

#### 2. Giải pháp kiến trúc sử dụng Redis tập trung (Centralized State Store)

Để giải quyết triệt để bài toán đồng bộ hóa trạng thái, chúng ta cần cô lập toàn bộ phần lưu trữ dữ liệu tần suất ra khỏi các node Spring Boot và chuyển tập trung về **Redis Cache Server**:

```
                       [ API Requests từ Client ]
                                   │
                                   ▼
                          [ Load Balancer ]
                          ┌────────┼────────┐
                          ▼        ▼        ▼
                      [Node 1]  [Node 2]  [Node 3] (Stateless Spring Boot)
                          │        │        │
                          └────────┼────────┘
                                   ▼
                     [ Centralized REDIS Cluster ] <--- Lưu trạng thái chung
```

**Cơ chế xử lý đồng bộ:**
- Khi bất kỳ Node Spring Boot nào nhận được request từ khách hàng, nó sẽ trích xuất API Key và gửi một yêu cầu kiểm tra trực tiếp xuống Redis thông qua mạng nội bộ.
- Vì Redis là một hệ thống dữ liệu Single-threaded (đơn luồng xử lý lệnh), mọi yêu cầu đọc/ghi từ 3 máy chủ Spring Boot gửi xuống sẽ được xếp hàng và xử lý tuần tự một cách tuyệt đối. Trạng thái biến đếm của API Key là duy nhất trên toàn hệ thống, đảm bảo tính đúng đắn: Đủ 100 requests/phút trên toàn cụm 3 máy chủ ứng dụng.

---

### ==========================================
### LOG CHAT LƯỢT 3: THIẾT KẾ PROMPT SINH MÃ NGUỒN COT
### ==========================================

Dưới đây là thiết kế kiến trúc chi tiết từng bước (Chain-of-Thought) kèm mã nguồn Java Spring Boot Production-ready cho hệ thống SafePay.

#### Bước 3.1: Tư duy phân tích logic thuật toán áp dụng Lua Script
Để tối ưu hóa hiệu năng, chúng ta sẽ không tải dữ liệu từ Redis lên Spring Boot để tính toán (gây tốn băng thông mạng và dẫn đến lỗi Race Condition khi nhiều node ghi đè dữ liệu lên nhau). 
Giải pháp là sử dụng **Lua Script**. Toàn bộ logic kiểm tra và tăng biến đếm sẽ được đóng gói thành một kịch bản script và gửi xuống thực thi trực tiếp trên RAM của Redis. Do Redis xử lý đơn luồng, việc chạy Lua Script được đảm bảo tính **Nguyên tử (Atomic)** - không một tiến trình nào có thể chen ngang vào giữa quá trình đọc và tăng biến đếm của một API Key.

Luồng xử lý:
1. Đọc giá trị hiện tại của Key `rate:limiter:{X-SafePay-API-Key}`.
2. Nếu vượt quá hạn mức (`100`), trả về mã lỗi thất bại `0`.
3. Nếu chưa vượt quá hoặc Key chưa tồn tại, thực hiện tăng biến đếm (`INCR`), thiết lập thời gian hết hạn (`EXPIRE` 60s) nếu là request đầu tiên, sau đó trả về mã thành công `1`.
4. Nếu kết nối mạng tới Redis bị đứt, kích hoạt cơ chế `catch (Exception)` phòng vệ (Fail-safe Fallback).

---

#### Bước 3.2 & 3.3: Triển khai Mã nguồn Java Spring Boot hoàn chỉnh

##### 1. Đoạn mã Lua Script (Lưu tại file: `src/main/resources/scripts/rate_limiter.lua`)
```lua
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])

-- Lấy giá trị hiện tại của API Key
local current = redis.call('get', key)

if current and tonumber(current) >= limit then
    return 0 -- Trả về 0 tức là đã vượt quá giới hạn (Chặn truy cập)
else
    if not current then
        -- Nếu key chưa tồn tại, khởi tạo bằng 1 và set TTL là 60 giây
        redis.call('set', key, 1)
        redis.call('expire', key, window)
    else
        -- Nếu key đã tồn tại và hợp lệ, tăng biến đếm lên 1
        redis.call('incr', key)
    end
    return 1 -- Trả về 1 tức là hợp lệ (Cho phép đi tiếp)
end
```

##### 2. Lớp cấu hình Spring Data Redis (RedisConfig.java)
```java
package com.safepay.gateway.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.data.redis.core.script.RedisScript;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        
        // Sử dụng StringRedisSerializer để dữ liệu lưu trên Redis hiển thị dạng text rõ ràng, dễ theo dõi
        StringRedisSerializer serializer = new StringRedisSerializer();
        template.setKeySerializer(serializer);
        template.setValueSerializer(serializer);
        template.setHashKeySerializer(serializer);
        template.setHashValueSerializer(serializer);
        
        return template;
    }

    @Bean
    public RedisScript<Long> rateLimiterScript() {
        DefaultRedisScript<Long> redisScript = new DefaultRedisScript<>();
        // Tải file Lua script từ thư mục resources
        redisScript.setLocation(new ClassPathResource("scripts/rate_limiter.lua"));
        redisScript.setResultType(Long.class);
        return redisScript;
    }
}
```

##### 3. Lớp chặn và giới hạn tần suất truy cập (RateLimiterInterceptor.java)
```java
package com.safepay.gateway.interceptor;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.core.script.RedisScript;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

import java.util.Collections;

@Slf4j
@Component
@RequiredArgsConstructor
public class RateLimiterInterceptor implements HandlerInterceptor {

    private final RedisTemplate<String, Object> redisTemplate;
    private final RedisScript<Long> rateLimiterScript;

    private static final String API_KEY_HEADER = "X-SafePay-API-Key";
    private static final int MAX_LIMIT = 100;
    private static final int TIME_WINDOW_SECONDS = 60;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        String apiKey = request.getHeader(API_KEY_HEADER);

        // Kiểm tra tính hợp lệ của Header API Key để bảo vệ hệ thống
        if (apiKey == null || apiKey.trim().isEmpty()) {
            response.setStatus(HttpStatus.BAD_REQUEST.value());
            response.setContentType("application/json;charset=UTF-8");
            response.getWriter().write("{\"error\": \"Bad Request\", \"message\": \"Thiếu X-SafePay-API-Key ở HTTP Header\"}");
            return false;
        }

        String redisKey = "rate:limiter:" + apiKey;

        try {
            // [THỰC THI ATOMIC] Gọi Lua Script xuống Redis để thực hiện kiểm tra và cập nhật biến đếm
            Long result = redisTemplate.execute(
                    rateLimiterScript,
                    Collections.singletonList(redisKey), // Cung cấp mảng khóa (KEYS[1])
                    String.valueOf(MAX_LIMIT),           // Tham số giới hạn tối đa (ARGV[1])
                    String.valueOf(TIME_WINDOW_SECONDS)   // Tham số cửa sổ thời gian (ARGV[2])
            );

            // Nếu script trả về 0 tức là tài khoản này đã dùng hết hạn mức trong phút hiện tại
            if (result != null && result == 0) {
                log.warn("[RATE LIMIT EXCEEDED] API Key [{}] đã vượt hạn mức quy định {} requests/phút.", apiKey, MAX_LIMIT);
                
                response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value()); // Thiết lập mã lỗi HTTP 429
                response.setContentType("application/json;charset=UTF-8");
                response.getWriter().write("{\"error\": \"Too Many Requests\", \"message\": \"Hạn mức truy cập vượt quá 100 requests/phút. Vui lòng thử lại sau.\"}");
                return false;
            }

            // Giao dịch nằm trong hạn mức hợp lệ, cho phép đi tiếp vào Controller nghiệp vụ
            return true;

        } catch (Exception e) {
            // =================================================================
            // [BƯỚC 3.3] XỬ LÝ BẪY NGOẠI LỆ PHÒNG VỆ (FAIL-SAFE / FALLBACK PATTERN)
            // =================================================================
            log.error("[CRITICAL SYSTEM ERROR] Cụm hạ tầng Redis sập hoặc mất kết nối mạng! Chi tiết lỗi: {}. " +
                      "Kích hoạt cơ chế phòng vệ khẩn cấp: Tự động BYPASS cho yêu cầu của API Key [{}]", 
                      e.getMessage(), apiKey, e);
            
            /* QUYẾT ĐỊNH ĐÁNH ĐỔI KIẾN TRÚC: 
               Trong lĩnh vực tài chính, việc hệ thống bị 'Treo máy' hoặc từ chối toàn bộ dịch vụ thanh toán 
               khiến hàng vạn khách hàng không thể mua hàng (Denial of Service ngoài ý muốn) là một thảm họa kinh doanh.
               Do đó, chúng ta chấp nhận rủi ro 'Mở cửa tạm thời' (Bypass bằng cách return true) để ưu tiên trải nghiệm 
               khách hàng và tính liên tục của dòng tiền.
            */
            return true; 
        }
    }
}
```

##### 4. Lớp cấu hình tích hợp Interceptor vào ứng dụng (WebMvcConfig.java)
```java
package com.safepay.gateway.config;

import com.safepay.gateway.interceptor.RateLimiterInterceptor;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
@RequiredArgsConstructor
public class WebConfig implements WebMvcConfigurer {

    private final RateLimiterInterceptor rateLimiterInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        // Đăng ký áp dụng bộ lọc giới hạn tần suất cho tất cả các luồng API nghiệp vụ của SafePay
        registry.addInterceptor(rateLimiterInterceptor)
                .addPathPatterns("/api/v1/payments/**", "/api/v1/transfers/**");
    }
}
```

#### Phân tích rủi ro chi tiết của giải pháp Fallback (Bypass khi Redis lỗi):
Khi Redis gặp sự cố, việc cấu hình trả về `return true;` sẽ tạo ra một lỗ hổng bảo mật ngắn hạn:
1. **Nguy cơ sập dây chuyền (Cascading Failure):** Nếu đúng thời điểm này hệ thống bị tấn công DDoS, toàn bộ luồng traffic khổng lồ không còn chốt chặn sẽ dội thẳng trực tiếp vào hệ thống Database cốt lõi phía sau, có thể kéo sập toàn bộ hệ thống lõi xử lý giao dịch.
2. **Giải pháp khắc phục Production chuyên sâu:** Trên môi trường thực tế, khối `catch` nên được nâng cấp tích hợp thêm mẫu thiết kế **Circuit Breaker (Resilience4j)**. Nếu tỷ lệ lỗi kết nối Redis vượt quá 50% trong vòng 10 giây, Circuit Breaker sẽ chuyển sang trạng thái *Mở mạch (Open)*, tự động định tuyến traffic sang một cụm Redis dự phòng (Replica/Backup Cluster) hoặc kích hoạt một bộ lọc thô (Nginx local rate limit) ở tầng hạ tầng mạng cao hơn để bảo vệ máy chủ một cách chủ động.
```
