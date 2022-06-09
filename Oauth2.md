kakao API 를 이용한 로그인 

- 카카오 로그인 api 를 사용하기 위해서는 카카오에서 는 client-id, client-secret ,redirect-uri 를 값을 확인해야 할 필요가 있다.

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
              
'''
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

'''
을 만들어주면 끝 
              
           jasypt 로 암호화된 문자열은 yml 파일에서 ENC("암호화된 문자~") 입력하면 된다. 
           문자 암호화는 [여기](https://www.devglan.com/online-tools/jasypt-online-encryption-decryption)

    이런 작업을 하고나면 ENC(DWDRIXvmmv9n65Y+9PxzQRkaeibuY/qQArOxKBD1fi7V92X5RzpAZGTRmU+9MNA+) 으로 입력하면 암호화된 
     