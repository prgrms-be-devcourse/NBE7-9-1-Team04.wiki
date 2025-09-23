<ul>
<li>
<ul>
<li>
<p><strong>클래스:</strong> PascalCase</p>
<pre><code class="language-java">// ✅ 올바른 예시
****public class UserService { }
public class OrderController { }
public class MenuRepository { }
public class PaymentDto { }

// ❌ 잘못된 예시
public class userService { }
public class order_controller { }
public class MENUREPOSITORY { }
</code></pre>
</li>
<li>
<p><strong>메서드, 변수:</strong> camelCase</p>
<pre><code class="language-java">private String userName;
private List&lt;Menu&gt; coffeeMenuList;
private boolean isValidUser;

public void getUserInfo() { }
public List&lt;Order&gt; findOrdersByUserId(Long userId) { }
public boolean validatePaymentAmount(BigDecimal amount) { }

// ❌ 잘못된 예시
private String user_name;
private boolean IsValidUser;
public void GetUserInfo() { }
</code></pre>
</li>
<li>
<p><strong>상수:</strong> UPPER_SNAKE_CASE</p>
<pre><code class="language-java">// ✅ 올바른 예시
private static final int MAX_RETRY_COUNT = 3;
private static final String DEFAULT_CURRENCY = &quot;KRW&quot;;
private static final BigDecimal DELIVERY_FEE = new BigDecimal(&quot;3000&quot;);

public enum OrderStatus {
    PENDING, CONFIRMED, PREPARING, READY, COMPLETED, CANCELLED
}

// ❌ 잘못된 예시
private static final int maxRetryCount = 3;
private static final String defaultCurrency = &quot;KRW&quot;;
</code></pre>
</li>
<li>
<p><strong>패키지:</strong> 소문자</p>
<pre><code class="language-java">// ✅ 올바른 예시
package com.coffee.order.controller;
package com.coffee.order.service;
package com.coffee.order.repository;
package com.coffee.order.dto.request;

// ❌ 잘못된 예시
package com.Coffee.Order.Controller;
package com.coffee.order.Controller;
</code></pre>
</li>
</ul>
</li>
<li>
<p>주석 작성</p>
<pre><code class="language-java">/**
 * 사용자 관련 비즈니스 로직을 처리하는 서비스 클래스
 * @author 담당자
 */
@Service
public class UserService {
    
    /**
     * 사용자 ID로 사용자 정보를 조회합니다.
     * 
     * @param userId 조회할 사용자의 고유 ID
     * @return 사용자 정보, 존재하지 않으면 null
     * @throws IllegalArgumentException userId가 null이거나 0 이하인 경우
     */
    public User findUser(Long userId) {
        // 입력 값 검증
        if (userId == null || userId &lt;= 0) {
            throw new IllegalArgumentException(&quot;유효하지 않은 사용자 ID입니다.&quot;);
        }
        
        // 데이터베이스에서 사용자 조회
        return userRepository.findById(userId).orElse(null);
    }
}
</code></pre>
</li>
<li>
<p>테스트 코드</p>
<pre><code class="language-java">@Test
@DisplayName(&quot;유효한 사용자 ID로 조회 시 사용자 정보를 반환한다&quot;)
void findUser_WithValidUserId_ReturnsUserInfo() {
    // given, when, then 구조
}
</code></pre>
</li>
<li>
<p>API 설계</p>
<ul>
<li>
<p>가급적 표준 HTTP 상태 코드 사용</p>
<ul>
<li>
<p>성공 응답 (2xx)</p>

코드 | 사용 상황 | 설명
-- | -- | --
200 OK | 조회, 수정 성공 | 데이터와 함께 반환
201 Created | 생성 성공 | Location 헤더와 함께
204 No Content | 삭제, 일부 수정 성공 | 반환할 데이터 없음


</li>
</ul>
</li>
<li>
<p>일관성 있는 네이밍 및 응답 형식</p>
<ul>
<li>명사 사용, 동사 사용 금지</li>
<li>복수형 사용</li>
<li>소문자와 하이픈(-) 사용</li>
<li>계층 구조는 슬래시(/)로 표현</li>
</ul>
<pre><code class="language-php">✅ 올바른 예시
GET    /api/users                    # 사용자 목록 조회
GET    /api/users/{userId}           # 특정 사용자 조회
POST   /api/users                    # 사용자 생성
PUT    /api/users/{userId}           # 사용자 전체 수정
PATCH  /api/users/{userId}           # 사용자 부분 수정
DELETE /api/users/{userId}           # 사용자 삭제

# 중첩 리소스
GET    /api/users/{userId}/orders           # 사용자의 주문 목록
GET    /api/users/{userId}/orders/{orderId} # 사용자의 특정 주문

# 검색/필터링
GET    /api/users?keyword=김철수&amp;status=active
GET    /api/orders?fromDate=2024-01-01&amp;toDate=2024-12-31

# 특수 작업 예시
POST   /api/users/{userId}/activate      # 사용자 활성화
POST   /api/orders/{orderId}/cancel      # 주문 취소
POST   /api/orders/{orderId}/confirm     # 주문 확인
PUT    /api/users/{userId}/password      # 비밀번호 변경

❌ 잘못된 예시
GET    /api/getUsers              # 동사 사용 금지
GET    /api/user                  # 단수형 사용 금지
GET    /api/user_orders           # 언더스코어 사용 금지
POST   /api/createUser            # 동사 사용 금지
</code></pre>
</li>
<li>
<p>API 문서화</p>
<ul>
<li>
<p>OpenAPI</p>
<pre><code class="language-java">@Configuration
public class OpenApiConfig {
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
            .info(new Info()
                .title(&quot;MOODCAST API&quot;)
                .description(&quot;감정 기반 큐레이션 플랫폼 API 명세서&quot;)
                .version(&quot;1.0.0&quot;));
    }
}
</code></pre>
</li>
<li>
<p>컨트롤러</p>
<pre><code class="language-java">@RestController
@RequestMapping(&quot;/api/users&quot;)
@Tag(name = &quot;User&quot;, description = &quot;사용자 관리 API&quot;)
public class UserController {
    
    @Operation(
        summary = &quot;사용자 목록 조회&quot;,
        description = &quot;페이징된 사용자 목록을 조회합니다. 키워드로 이름과 이메일을 검색할 수 있습니다.&quot;
    )
    @GetMapping
    public ResponseEntity&lt;PageResponse&lt;UserResponse&gt;&gt; getUsers() {
        // 구현 내용
    }
}
</code></pre>
</li>
<li>
<p>@Tag: 간결하고 명확한 영문명 + 한 문장 설명</p>
</li>
<li>
<p>@Operation summary: 동사로 시작하는 간결한 제목 (10-15자)</p>
</li>
<li>
<p>@Operation description: 구체적인 동작과 주요 제약사항 (1-2문장)</p>
</li>
</ul>
</li>
<li>
<p>API 응답 형식</p>
<pre><code class="language-java">{
  &quot;success&quot;: true,
  &quot;data&quot;: {...},
  &quot;message&quot;: &quot;성공적으로 처리되었습니다&quot;,
  &quot;errorCode&quot;: null
}
</code></pre>
</li>
</ul>
</li>
<li>
<p>기타 코드 구조</p>
<ul>
<li>메서드가 하나의 책임만을 가질 수 있도록 구현</li>
<li>예외 처리 적극 활용</li>
</ul>
</li>
</ul>
<!-- notionvc: aff6d986-a4ec-4457-a7bb-60ca6a986868 -->