kakao API 를 이용한 로그인 <br>

- 카카오 로그인 api 를 사용하기 위해서는 카카오에서 는 client-id, client-secret ,redirect-uri 를 값을 확인해야 할 필요가 있다.

# yml 보안 
<pre>
<br>
- 위 세 값을 가져왔으면 yml 파일에다 넣어줘야한다.
    - 그전에 우린 Jasypt을 조금 알필요가 있다.
        - jasypt 란 properties 중요 내용을 암호해 주는거라고 생각하면 된다.
          사용방법은 환경변수에서 세팅이 필요한데 
                환경변수 명: JASYPT_PASSWORD
                        값: ( 비밀번호 입력 ) 
          yml 파일에 jasypt:
                       encryptor:
                          password: ${JASYPT_PASSWORD}
                          bean: jasyptStringEncryptor     입력
</pre>
 
Jasypt config 추가 작업 
<pre>      
 @Configuration
 public class JasyptConfig {

    @Value("${jasypt.encryptor.password}")
    private String password;

    @Bean("jasyptStringEncryptor")
    public StringEncryptor stringEncryptor() {
        return createStringEncryptor(this.password);
    }

    public static StringEncryptor createStringEncryptor(String password) {
        PooledPBEStringEncryptor encryptor = new PooledPBEStringEncryptor();
        SimpleStringPBEConfig config = new SimpleStringPBEConfig();
        config.setPassword(password);
        config.setPoolSize("1");
        config.setAlgorithm("PBEWithMD5AndDES");
        config.setStringOutputType("base64");
        config.setKeyObtentionIterations("1000"); //해시 암호화 하는 횟수
        config.setSaltGeneratorClassName("org.jasypt.salt.RandomSaltGenerator");
        encryptor.setConfig(config);
        return encryptor;
    }
}
</pre>
              
jasypt 로 암호화된 문자열은 yml 파일에서 ENC("암호화된 문자~") 입력하면 된다. </br>
문자 암호화는 [여기](https://www.devglan.com/online-tools/jasypt-online-encryption-decryption)</br>

이런 작업을 하고나면 ENC(위에서 암호화한 데이터) 입력하면 암호화가 된다. 

# 로그인 과정
사용자가 -> oauth2 login -> redirect-url -> kakao 로그인 (동의하고 계속) 클릭-> 

kakao 인증 서버 가 client 에게 auth code 코드를 건네줌
auth code는 attributes() 으로 가져오면 MAP 타입으로 되어있는데 
<pre>
{
  id="유저ID", connected_at="로그인기록", 
  properties= { nickname=강정훈, profile_image="이미지경로".jpg, thumbnail_image="이미지 경로".jpg },
  kakao_account=
  {
     profile_nickname_needs_agreement=false, profile_image_needs_agreement=false,
     profile= {nickname="내이름",thumbnail_image_url="이미지경로110".jpg, profile_image_url="이미지640.jpg", is_default_image=false},
     has_email=true, email_needs_agreement=false, is_email_valid=true, is_email_verified=true, email="이메일"
  }
}
</pre>
이런 형태로 되어 있다. <br>
<br>
여기서 필요한 값을 가져와서<br>
1.이메일이있는지 비교 <br>
2.있으면 이름 업데이트<br>
3.없다면 계정 생성->DB 저장 <br>
 <br>
OAuthAttributes 에 user id 값 추가해 주면 <br>
Principal 에서 user id 값이 을 구할수 있다.  <br>


# 보안 경로

크게 특별한건 없다.
 .authorizeRequests().antMatchers("/", "/css/**", "/img/**", "/js/**", "/h2-console/**","/api/**").permitAll()
같은 경우 위 경로 는 권한이 없어도 가능 

 .antMatchers("/user").hasRole(Role.USER.name())
이런 경우는 해당경로에 들어갈수있는 권한 설정

# Security_DTO 

UserDetails 의 역할 <br>
로그인후 사용자 정보를 가져오기 위해 추가  <br>
<br>
OAuth2Attributes 의 역할 <br>
kakao API 로그인 과정중 Authorization Code 값을 가공 하기 위해 추가  <br>


# token 사용 안한 이유
  > auth 인증 코드로만 로그인구현을 하고 싶어서 

단점: 
1. 추가적인 기능 없이는 로그인한 유저 생명 주기를 관리하지 못한다. <br>

장점: <br>
1. 항상 로그인 상태로 접속이 가능하다.<br>
2. 서버 한개만 실행해도 로그인 기능을 사용할수 있다.<br>
3. 간편하다. <br>

# Security Context 에서 유저 ID 저장 
 > auth 로그인 과정중 유저 고유 ID 값을 Principal에 적용하기 까지의 방법들

첫번째는 처음에는 HttpServlet 에 세션을 건네 주는 방식으로 하려 했다<br>
____하지만 security 는 보안에 관점있어 세션에 유저 정보를 저장하는건<br>
____역시 맞지 않다 생각했다. <br>

두번째는 에는 security HTTPServletRequest  전달 값을 받아 <br>
____유저 ID값을 Principal 에 전달은 가능하나 <br>
____db에 유저 ID 값을 불러오는데 추가적인 작업이 필요해서 폐기<br>

마지막은 OAuth User db 처리 하는 구간 에서<br>
____OAuth2User 리턴값을 살짝 손보는것이다.<br>
____이렇게하면 크게 수정할 필요없이 <br>
____put 하나만 넣어주면 된다.<br>

# CustomAccessDeniedHandler 
          AccessDeniedHandler 을 커스텀해 
     권한 부족시 이동 경로를 추가해줬다.