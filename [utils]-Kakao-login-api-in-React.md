카카오 로그인은 크게 3가지 과정을 거쳐 구현됩니다.

1. 인가코드 받기
2. 토큰 받기
3. 사용자 로그인 처리

## 인가코드 받기
``` javascript
const KakaoLogin = () => {  
  const CLIENT_ID = "XXXXXX";
  const REDIRECT_URI = "http://localhost:3000/loginCallback";
  const kakaoURL = `https://kauth.kakao.com/oauth/authorize?client_id=${CLIENT_ID}&redirect_uri=${REDIRECT_URI}&response_type=code`

  return(
    <img
      alt="카카오 로그인"
      src="image/kakao_login_medium.png"
      style={{margin: '24px 24px 16px 24px'}}
      onClick={() => window.location.href = kakaoURL}
    />
  )
}

export default KakaoLogin;
```
다음과 같이 컴포넌트를 하나 만들어서 카카오 로그인 버튼을 만들어줍니다.

위의 컴포넌트를 눌러 카카오 로그인을 하면 REDIRECT_URL로 리다이렉트되고,

REDIRECT_URL 뒤로 인가코드가 옵니다.

<br>

예시) 

http://localhost:3000/loginCallback

http://localhost:3000/loginCallback?code=XXXXXXXXXXXXXXXXXXXXXXXXXXXX

<br>

다음과 같이 리다이렉트된 후, url에서 인가코드를 받아오면 됩니다.

``` javascript
const getAuthCode = () => {
    const params = new URL(document.location.toString()).searchParams;
    const code = params.get('code');

    return code;
}
```
위의 코드를 통해 url에서 code=뒷부분의 인가코드를 추출할 수 있게됩니다.

## 토큰 받기

위의 인가코드 받기를 통해 추출된 인가코드로 토큰을 받을 수 있습니다.

``` javascript
const getToken = async (code) => {
    const grant_type = 'authorization_code'
    const client_id = "XXXXXXXXXXXXXXXXXX"
    const REDIRECT_URI = "http://localhost:3000/loginCallback";

    const res = await axios.post(
      `https://kauth.kakao.com/oauth/token?grant_type=${grant_type}&client_id=${client_id}&redirect_uri=${REDIRECT_URI}&code=${code}`,
      {
        headers: {
          'Content-type': 'application/x-www-form-urlencoded;charset=utf-8',
        },
      },
    ).then((response) => {
      console.log(response.data.access_token);
 
    }).catch((error) => {
      
    });
}

```

grant_type을 authorization_code으로 지정해주고 kakao에 post요청을 보내며 됩니다. 

getToken 함수의 input으로 인가코드가 주어지는데, 인가코드를 어떻게 제공하는지는 

useState를 사용하든, Cookie에 저장하든, localstorage에 저장하든 편한 방법을 사용하면 될 것 같습니다.

<br> 

> token = response.data.access_token

그렇게 post 요청이 끝나면 response안에 response.data.access_token을 통해 토큰을 접근할 수 있습니다.


## 사용자 로그인 처리

위의 토큰받기를 통해 제공받은 토큰으로 사용자 로그인처리를 하고 필요한 정보를 추출할 수 있습니다.

저는 일단 제공받은 response안에서 바로 get 요청을 통해 사용자의 정보를 추출했습니다. 

위의 토큰받기에서 사용자 정보 받기가 추가된 코드입니다.

``` javascript
const getToken = async (code) => {
    const grant_type = 'authorization_code'
    const client_id = "a0f0ed6603d2eda8ee5438e0bf00d99c"
    const REDIRECT_URI = "http://localhost:3000/loginCallback";

    const res = await axios.post(
      `https://kauth.kakao.com/oauth/token?grant_type=${grant_type}&client_id=${client_id}&redirect_uri=${REDIRECT_URI}&code=${code}`,
      {
        headers: {
          'Content-type': 'application/x-www-form-urlencoded;charset=utf-8',
        },
      },
    ).then(async (response) => {
      const kakaoUser = await axios.get(`https://kapi.kakao.com/v2/user/me`, {
        headers: {
          Authorization: `Bearer ${response.data.access_token}`,
        },
      }).catch((error) => {
        console.log(error);
      });
      console.log(kakaoUser.data.properties);
      console.log(kakaoUser.data.properties.nickname)
    }).catch((error) => {
      
    });
  }
```

다음과 같이 제공받은 토큰 값을 바탕으로 kapi에 GET 요청을 보내 카카오유저 정보를 가져옵니다.

사용자 정보는 kakaoUser.data.properties 안에 object 형태로 저장됩니다. 

> kakaoUser정보 = kakaoUser.data.properties

properties 안에는 카카오 로그인 시 사용자가 동의한 항목의 값이 들어갑니다.

> 구체적인값 = kakaoUser.data.properties.nickname

예를 들어, 이름 항목을 동의했다면 kakaoUser.data.properties.nickname을 통해 접근할 수 있습니다.


