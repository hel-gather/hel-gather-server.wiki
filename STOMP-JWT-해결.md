# STOMP 문제해결을 위한 preHandler

STOMP는 http가 아니기 때문에 Spring Security의 filter체인을
태울 수 없습니다.
따라서 인터셉터를 구현해 따로 검증을 진행해줘야 하는데요, 코드를 통해 알아보겠습니다.

```java

@Configuration
@EnableWebSocketMessageBroker
@RequiredArgsConstructor
public class StompConfig implements WebSocketMessageBrokerConfigurer {

    private final ChatPreHandler chatPreHandler;
    private final ChatErrorHandler chatErrorHandler;

    ...

    // 인터셉터 추가 -> jwt 검증
    @Override
    public void configureClientInboundChannel(ChannelRegistration registration) {
        registration.interceptors(chatPreHandler);
    }
}

```
먼저 `configureClientInboundChannel`을 추가해 저희가 만든 `chatPreHandler`를 인터셉터로 등록해줍니다.

이제 chatPreHandler를 구현해주면 되겠죠?
```java
public class ChatPreHandler implements ChannelInterceptor {

    private final JwtTokenProvider jwtTokenProvider;
    private static final String BEARER_PREFIX = "[Bearer";

    /**
     * STOMP JWT 검증 핸들러
     * 현재 [CONNECT]만 검증하도록 되어있습니다.
     * 나중에 프론트 엔드와 SUBSCRIBE, PUBLISH 까지 검증을 해야하는지에 대한
     * 논의가 필요합니다.
     * @param message
     * @param channel
     * @return
     */
    @Override
    public Message<?> preSend(Message<?> message, MessageChannel channel) {
        log.info("pre send 호출");
        StompHeaderAccessor headerAccessor = StompHeaderAccessor.wrap(message); // STOMP 헤더에 접근
        StompCommand command = headerAccessor.getCommand(); // 커맨드를 확인한다.
        if (!command.equals(StompCommand.CONNECT)) { // 커맨드가 CONNECT일 경우
            return message;
        }
        String authorization = String.valueOf(headerAccessor.getNativeHeader("Authorization"));
        if (authorization == null || authorization.equals("null") || !authorization.startsWith(BEARER_PREFIX)) { // 토큰이 비었거나 Bearer로 시작하는지 검사
            throw new BaseException(ErrorCode.INVALID_JWT_TOKEN);
        }
        // 토큰 만들기 authorization -> token
        String token = authorization.substring(8, authorization.length() - 1); // Bearer와 [] 때고 토큰만 추출
        // 검증
        jwtTokenProvider.validateTokenAtStomp(token); // 토큰 검증
        log.info("검증 통과");
        return message;
    }
```
현재 CONNECT 커맨드만 검사하도록 구현했습니다.
또, 제가 원래 사용하던 토큰 검증을  `validateTokenAtStomp`라는 메서드로 다시 구현했습니다.
차이점은 실제 예외를 터트린다는 점 입니다.
```java
public boolean validateTokenAtStomp(String token) {
        try {
            Jwts.parserBuilder()
                    .setSigningKey(key)
                    .build()
                    .parseClaimsJws(token);
            return true;
        } catch (io.jsonwebtoken.security.SecurityException | MalformedJwtException e) {
            log.info("Invalid JWT Token");
            throw new BaseException(ErrorCode.INVALID_JWT_TOKEN);
        } catch (ExpiredJwtException e) {
            log.info("Expired JWT Token");
            throw new BaseException(ErrorCode.EXPIRED_JWT_TOKEN);
        } catch (UnsupportedJwtException e) {
            log.info("Unsupported JWT Token");
            throw new BaseException(ErrorCode.UNSUPPORTED_JWT_TOKEN);
        } catch (IllegalArgumentException e) {
            log.info("JWT claims string is empty");
            throw new BaseException(ErrorCode.CLAIM_STRING_EMPTY);
        }
    }
```

# 잡혀지지 않는 예외
보통이라면 ControllerAdvice에서 예외가 잡히겠지만, STOMP는 HTTP가 아니기 때문에 따로 에러 핸들러를 만들어줘야 합니다.

```java
@Component
public class ChatErrorHandler extends StompSubProtocolErrorHandler {

    public ChatErrorHandler() {
        super();
    }
    // STOMP에서 예외 터지면 여기로 옴.
    @Override
    public Message<byte[]> handleClientMessageProcessingError(Message<byte[]> clientMessage, Throwable ex) {
        Throwable convertedEx = convertException(ex); // 예외 전환하기
        if (convertedEx instanceof BaseException) {
            return prepareErrorMessage((BaseException) convertedEx); // 전환된 BaseException를 형식에 맞게 반환합니다.
        }

        return super.handleClientMessageProcessingError(clientMessage, ex);
    }
    
    private Message<byte[]> prepareErrorMessage(BaseException exception) {
        String code = String.valueOf(exception.getErrorCode().getCode()); // 에러코드의 코드를 가져옵니다. ex) 3001

        StompHeaderAccessor accessor = StompHeaderAccessor.create(StompCommand.ERROR);
        accessor.setNativeHeader("code", code); // code에 코드를 넣어줍니다.
        accessor.setMessage(String.valueOf(exception.getErrorCode().getMessage())); // 에러 메세지를 담아줍니다.
        accessor.setLeaveMutable(true); // 불변객체로 만들어 줍니다.

        return MessageBuilder.createMessage("error".getBytes(StandardCharsets.UTF_8), accessor.getMessageHeaders()); // STOMP를 ERROR 커맨드로 지정하고, 저희가 만든 헤더를 담아줍니다.
    }
    // 스톰프에서 예외는 모두 MessageDeliveryException으로 감싸지게 됩니다.
    // 저희가 실제 BaseException을 위에서 터트렸더라도, 겉은 MessageDeliveryException이 나옵니다.
    private Throwable convertException(Throwable ex) {
        if (ex instanceof MessageDeliveryException) {
            return ex.getCause(); // getCause()를 통해 실제 저희가 터트렸던 BaseException으로 변환시킵니다.
        } else {
            return ex; // 그 외에 IllegalArgumentException 같은 경우는 그대로 반환합니다.
        }
    }

}
```

# 테스트
다음과 같이 apic으로 테스트 해보겠습니다. 여기서 JWT 토큰에서 한글자를 지운다음 보내보겠습니다.
<img width="821" alt="Screenshot 2023-06-28 at 5 57 01 PM" src="https://github.com/hel-gather/hel-gather-server/assets/67910922/8fae00ff-f650-49bd-95ea-9a2753014368">

그러면 에러 메세지가 다음과 같은 형태로 오게됩니다.

<img width="569" alt="Screenshot 2023-06-28 at 5 56 39 PM" src="https://github.com/hel-gather/hel-gather-server/assets/67910922/0e8abfd3-d67a-4b1d-8f37-7e051e630bfc">

헤더엔 code와 message를 담고, 바디에는 error라는 문구를 담아서 보내줍니다.
