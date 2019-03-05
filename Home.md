# REST API

소개

```
Exchange api는 무역센터에서 외부 개발자를 상대하여 제공하는 개발 인터페이스이다.
```

------

업그레이드 기록

| 버전        | 시간       | 설명                         | 작가     |
| --------- | -------- | -------------------------- | ------ |
| v1.0.1(R) | 20180626 | 인터페이스를 증가하다:무역목록을 사용할수 있다. | liyong |
| v1.0.2(R) | 20190215 | 인터페이스 분류 조정                | liyong |

------

## 1.**전면규칙**

#### 인터페이스 방문 접두사

- 인터페이스 방문 접두사：https://api.coinsuper.com
- 인터페이스 연결 요청 시범(개인자산정보 연결을 얻다)：https://api.coinsuper.com/api/v1/asset/userAssetInfo

#### 인터페이스 규칙

- https방식으로 방문하다
- 인터페이스 청구는 모두 post협의를 사용한다
- 인터페이스의 요청데이터는 모두 json격식이다
- 인터페이스의 귀환 데이터는 모두 json격식이다
- 만약 모필드가 데이터가 존재하지 않을시 이 필드는 귀환 데이터가 없다.(만일 귀환유형이 데이터그룹이라면 제로 데이터그룹이 귀환된다)
- 인터페이스 조달 파라미터는 암호화하고 구체적인 규칙 및 시크릿키는 무역센터에서 제공한다
- 모든 post는 header 인터페이스를 요청할때 Content-Type=application/json 를 지정하여야 한다

##### 전면 데이터 격식 정의

요청 데이터 json격식 정의

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "sign":"sdfsdfa1231231sdfsdfsd"        // md5 보안설정 싸인
        "timestamp":"1500000000000",        //타임스탬프(밀리 초수)
    },
    "data":{
        ......                                //업무 요청 데이터
    }
}

```

응답 데이터 json 격식 정의

```
{
        "code":"1000",    // 상태코드
        "msg":"success",    // 귀환정보
        "data":{
                    "timestamp":"1500000000000", //시스템 타임스탬프(밀리 초수) 
                    "result":{
                                ....
                             }                  //시스템 귀환 결과
                ..... 
               }    // 귀환 데이터
}
```

파라미터 약정

```
1. 파라미터 설명：
   1.1요청 마라미터：
   요청한 파라미터는 주요하게 두개 부분으로 나뉜다.그것은 common과 data인데 common과 data는 매번마다 꼭 전송해야 한다.그중 common은 공유 매개변수이고 이는 매번 인터페이스를 조달할때 꼭 전송해야 한다.또한 common중의 accesskey,sign,timestamp도 필수전달 항목이다.data항은 매개 인터페이스의 개인소유 업무 파라미터이다.그중 소항목은 매개 인터페이스가 다름에 따라 다를수 있는데 만약 data의 소항목이 비였다면 data도 꼭 전송해야 한다.
   1.2응답 파라미터：
   응답 파라미터 code,msg는 매번 꼭 다시 전송해야 되고 요청업무가 성공적으로 처리된후 code는 “1000”을 보내고 다른 수치를 보낸다면 업무청구가 이상함을 의미한다.구체적인 이상설명은 아래의 [전면통용상태코드]표를 참고해주시기 바란다.
2. 업부 파라미터의 정확도：
   2.1만약 symbol가 화페-화페의 거래일때 가격정확도는 소수점뒤의 8자리이고 수량 파라미터의 표시 정확도는 4자리이다.
   2.2만약 symbol가 법정 지폐일때 가격정확도는 소수점뒤의 2자리이고 수량 파라미터의 표시정확도는 4자리이다.
   2.3요청한 파라미터중 만약 파라미터의 격식이 요구에 부합되지 않을 경우 시스템은 자동적으로 정확도를 통일한다.
3. 서명:
   모든 요청은 문건중의 서명규칙을 따라 파라미터 서명을 전달하여야 한다.서명 생성규칙은 아래의 파라미터 서명 규범을 참고하시기 바란다.
4. 타임스탬프:
   인터페이스중 모든 타임스탬프 문자열은 utc시간(격식화할때 지정시간구는 0표준 시간구이다)을 사용하여야 하고 시간 밀리 초는 원자시를 사용한다.
5. 목전 symbol를 지지하며 [거래가능한 무역 목록] 인터페이스로 조회하세요.
```

[API 키 가져 오기](https://www.coinsuper.com/setting/apiCenter)

##### 서명묘사 

```
무역센터는 요청한 데이터 내용에 대하여 검서를 진행하여 휴대한 정보가 왜곡당하지 않음을 확인한다. 이로써 sign문자열의 방법을 생성한다.

a. 모든 들어오는 업무 파라미터를 공용키와 시크릿키로 파라미터명의 ascii코드에 근거하여 작은데로부터 큰데로(자모순서) 배열하여 url 키-값의 격식으로 원시적인 문자열 st ring을 이어맞추다.
주의:값이 비여있을때 파라미터는 서명에 참여하지 않는다

b. Sting에 md5운산을 진행하여 최종적으로 32자리 소문자의 sign값을 얻는다.
```

#####  서명 생성 방법 실례 

```
조달요청이 하나 있다고 가설한다，

업무 파라미터는 아래와 같다：
symbol : BTC/USD
num    : 50

공공 청구 파라미터는 아래와 같다:
accesskey : zhangsan
secretkey : zhangsan
timestamp : 1500000000000

i：a과정 배열을 거친후의 문자열 string：
accesskey=zhangsan&num=50&secretkey=zhangsan&symbol=BTC/USD&timestamp=1500000000000

ii： b과정을 거친후에 얻은 sign :
signValue = md5(string);

완정한 요청 데이터 격식 :

{	
  "common":{	
    "accesskey":"zhangsan",
    "sign":"acd1761b47fb5d65c1ef9e644adba4fc",
    "timestamp":"1500000000000"
  },
  "data":{
    "symbol":"BTC/USD",
    "num"   :"50"
  }
}
```

####  전면 통용 상태 코드 

| 상태코드 | 상태묘사                                     |
| ---- | ---------------------------------------- |
| 1000 | success                                  |
| 1001 | asynchronous success                     |
| 2000 | system upgrading                         |
| 2001 | system internal error                    |
| 2002 | interface is unavailability              |
| 2003 | request is too frequently                |
| 2004 | fail to check sign                       |
| 2005 | parameter is invalid                     |
| 2006 | request failure                          |
| 2007 | accesskey has been forbidden             |
| 2008 | user not exist                           |
| 3001 | account balance is not enough            |
| 3002 | orderNo is not exist                     |
| 3003 | price is invalid                         |
| 3004 | symbol is invalid                        |
| 3005 | quantity is invalid                      |
| 3006 | ordertype is invalid                     |
| 3007 | action is invalid                        |
| 3008 | state is invalid                         |
| 3009 | num is invalid                           |
| 3010 | amount is invalid                        |
| 3011 | cancel order failure                     |
| 3012 | create order failure                     |
| 3013 | orderList is invalid                     |
| 3014 | symbol not trading                       |
| 3015 | order amount or quantity less than min setting |
| 3016 | price greater than max setting           |
| 3017 | user account forbidden                   |
| 3018 | order has execute                        |
| 3019 | orderNo num is more than the max setting |
| 3020 | price out of range                       |
| 3021 | order has canceled                       |
| 3027 | this symbol's API trading channel is not available |

------



## 2.상세 인터페이스 정의

### 인터페이스 그룹 제한

| 인터페이스 그룹 | 포함된 인터페이스                                | 제한값  |
| -------- | ---------------------------------------- | ---- |
| 1.시가     | 깊이 시세(최신 깊이도 데이터)(/api/v1/market/depth)<br/>가격시세(최신 주문서 데이터)( /api/v1/market/orderBook)<br/>시간대 시세(최신 k라인 데이터)( /api/v1/market/kline)<br/>실시간 거래 성사 시세(최신 거래 성사 시세 데이터)( /api/v1/market/tickers) | 12/s |
| 2.거래     | 의뢰를 사다(/api/v1/order/buy)<br/>의뢰를 팔다(/api/v1/order/sell)<br/>의뢰 취소(/api/v1/order/cancel)<br/>대량 주문 취소(/api/v1/order/batchCancel) | 10/s |
| 3.열람     | 개인 자산정보 획득(/api/v1/asset/userAssetInfo)<br/>의뢰증서 상태 조회(의뢰번호에 근거하여)(/api/v1/order/list)<br/>주문 거래 상세 정보 조회(의뢰 번호에 근거하여)(/api/v1/order/details)<br/>오더번호 목록(개인이 완전히 거래 성사하지 못한 의뢰 증서 목록)(/api/v1/order/openList)<br/>개인 거래내역조회(/api/v1/order/history)<br/>개인 거래내역 조회(/api/v1/order/tradeHistory)<br/>거래가능한 거래쌍 목록(/api/v1/market/symbolList) | 8/s  |

### API인터페이스 정의

#### 1. 시가

##### 1.1 깊이 시세(최신 깊이도 데이터)

 공능묘사: 

목적의 깊이도 시세 데이터를 획득하고 깊이 비례는 백분의 십이다

 요청경로:

```
/api/v1/market/depth
```

 요청방식: 

```
POST
```

 요청 파라미터:

| 필드명    | 기입유형 | 묘사   |
| ------ | ---- | ---- |
| symbol | 필수항목 | 거래쌍  |

 응답 파라미터: 

| 필드명        | 묘사           |
| ---------- | ------------ |
| timestamp  | 타임스탬프(밀리 초수) |
| result     | 귀환결과         |
| asks       | 매출 깊이 데이터    |
| bids       | 매입 깊이 데이터    |
| limitPrice | 의뢰가격         |
| quantity   | 수량           |

 요청사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp":"1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
    "data":{
        "symbol":"ETC/BTC"                  // 거래쌍
    }
}

```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
        "timestamp":"1500000000000",
        "result":{
                    "asks":[
                        {
                          "limitPrice":"123.000000000000000000000000000000",
                          "quantity":"15.990000000000000000000000000000"
                        },
                        ...
                    ],
                    "bids":[
                        {
                          "limitPrice":"621.000000000000000000000000000000",
                          "quantity":"0.110000000000000000000000000000"
                        },
                        ...
                    ],
                   }
    }
}

```

------

##### 1.2 가격시세(최신 주문서 데이터)

 공능묘사: 

목전 주문서 시세 데이터를 획득하다(최대 매매 각  1-50개 기록을 요구하다)

 요청경로:

```
/api/v1/market/orderBook
```

 요청방식: 

```
POST
```

 요청 파라미터:

| 필드명    | 기입유형 | 묘사   |
| ------ | ---- | ---- |
| num    | 필수항목 | 수량   |
| symbol | 필수항목 | 거래쌍  |

 응답 파라미터: 

| 필드명        | 묘사                                       |
| ---------- | ---------------------------------------- |
| timestamp  | 타임스탬프(밀리 초수)                             |
| result     | 귀환결과                                     |
| asks       | 매출 깊이 데이터                                |
| bids       | 매입 깊이 데이터                                |
| limitPrice | 의뢰가격, 화폐-화폐 거래의 정확도는 소수점뒤 8자리이고 법정 지폐 정확도는 소수점 뒤 2자리이다 |
| quantity   | 수량, 정확도는 소수점뒤 4자리이다.                     |

 요청사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp":"1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
    "data":{
        "symbol":"ETC/BTC",                  //  의뢰 증서 목록 문자열
        "num":"50"                             //  요구수
    }
}
```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
        "timestamp":"1500000000000",
        "result":{
                    "asks":[{"limitPrice":"123.00000000","quantity":"161.1300"},...],
                    "bids":[{"limitPrice":"86.06000000","quantity":"0.7800"},..],
                   }
    }
}
```

------

##### 1.3 시간대 시세(최신 k라인 데이터)

 공능묘사: 

5분 k라인 시세 데이터를 획득하다(1-300개 데이터)

 요청경로:

```
/api/v1/market/kline
```

 요청방식: 

```
POST
```

 요청 파라미터:

| 필드명    | 기입유형   | 묘사                                       |
| ------ | ------ | ---------------------------------------- |
| symbol | 필수항목   | 거래쌍                                      |
| num    | 필수항목   | 최대 300개                                  |
| range  | 필수항목아님 | K 라인 유형( 선택가능 수치:5min,15min,30min,1hour,6hour,12hour,1day), 전송하지 않을 시 5min으로 묵인한다 |

 응답 파라미터: 

| 필드명       | 묘사           |
| --------- | ------------ |
| timestamp | 타임스탬프(밀리 초수) |
| result    | 귀환결과         |
| volume    | 거래 수량        |
| high      | 최고가          |
| low       | 최저가          |
| open      | 개장 가격        |
| close     | 파장 가격        |

 요청사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp":"1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
    "data":{
        "symbol":"ETC/BTC",                  //  거래쌍
        "num":"300"                            //  요구 조항수
    }
}
```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":[
                            {
                              "close": "0.00205900",
                              "high": "0.00206080",
                              "low": "0.00205340",
                              "open": "0.00205660",
                              "volume": "100.1218",
                              "timestamp":"1500000000000"
                            },
                            ...
                      ]
            }
}
```

------

##### 1.4 실시간 거래 성사 시세(최신 거래 성사 시세 데이터)

 공능묘사: 

최신 거래 성사 시세 데이터를 요구하다(최근 50개의 거래성사 데이터)

 요청경로:

```
/api/v1/market/tickers

```

 요청방식: 

```
POST

```

 요청 파라미터:

| 필드명    | 기입유형 | 묘사   |
| ------ | ---- | ---- |
| symbol | 필수항목 | 거래쌍  |

 응답 파라미터: 

| 필드명       | 묘사                  |
| --------- | ------------------- |
| timestamp | 타임스탬프(밀리 초수)        |
| result    | 귀환결과                |
| volume    | 거래 수량               |
| dealTime  | 거래시간(타임스탬프)         |
| price     | 거래 가격               |
| action    | 거래유형 BUY-사다,SELL-팔다 |

 요청사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp":"1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
    "data":{
        "symbol":"ETC/BTC"                  //  거래쌍
    }
}

```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":[
                  {
                  "price": "0.00212320",
                  "tradeType": "SELL",
                  "volume": "0.3499",
                  "timestamp":"1500000000000"
                  },
                  ...
             ]
    }
}

```

------

#### 2.거래

##### 2.1 의뢰를 사다

 공능묘사: 

사용자 위탁 매입의 청구 수단

 요청경로: 

```
/api/v1/order/buy
```

 요청방식: 

```
POST
```

 요청 파라미터: 

| 필드명        | 기입유형 | 묘사                    |
| ---------- | ---- | --------------------- |
| symbol     | 필수항목 | 거래쌍                   |
| priceLimit | 필수항목 | 매입가격(문자열 유형)          |
| orderType  | 필수항목 | 의뢰유형은 MKT-시가,LMT-가격제한 |
| quantity   | 필수항목 | 매입 수량(문자열 유형)         |
| amount     | 필수항목 | 금액(문자열 유형)            |

```
비고:
1.만약 orderType=LMT, priceLimit, quantity는 사용자의 입력치이고 amount는 "0"이다.
2.만약 orderType=MKT, priceLimit, quantity는 "0"이고 amount는 사용자 입력치이다.
```

 응답 파라미터: 

| 필드명       | 묘사             |
| --------- | -------------- |
| timestamp | 타임스탬프(밀리초) 초수) |
| result    | 귀환결과           |
| orderNo   | 의뢰번호           |

 요청사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp":"1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
    "data":{
        "orderType":"LMT",
        "symbol":"ETC/BTC",
        "priceLimit":"12345.67", 
        "amount":"0",
        "quantity":"2.34"
    }
}
```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":{
                        "orderNo":"2134123412" 
                     }
            }
}
```

------

##### 2.2 의뢰를 팔다

 공능묘사: 

사용자 의뢰 매출

 요청경로:

```
/api/v1/order/sell
```

 요청방식: 

```
POST
```

 요청 파라미터:

| 필드명        | 기입유형 | 묘사                    |
| ---------- | ---- | --------------------- |
| symbol     | 필수항목 | 거래쌍                   |
| priceLimit | 필수항목 | 매입가격(문자열 유형)          |
| orderType  | 필수항목 | 의뢰유형은：MKT-시가,LMT-가격제한 |
| quantity   | 필수항목 | 매출가격(문자열 유형)          |
| amount     | 필수항목 | 금액(문자열 유형)            |

```
주의：
1.매출시 amount파라미터의 값은 "0"이다
```

 응답 파라미터: 

| 필드명       | 묘사             |
| --------- | -------------- |
| timestamp | 타임스탬프(밀리초) 초수) |
| result    | 귀환결과           |
| orderNo   | 의뢰번호           |

 요청사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp":"1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
    "data":{
        "orderType":"LMT",
        "symbol":"ETC/BTC",
        "priceLimit":"12345.67", 
        "amount":"0",
        "quantity":"2.34"
    }
}
```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":{
                        "orderNo":"2134123412"
                     }
           }
}
```

------

##### 2.3 의뢰 취소

 공능묘사: 

사용자가 의뢰를 취소하다

 요청경로:

```
/api/v1/order/cancel
```

 요청방식: 

```
POST
```

 요청 파라미터:

| 필드명     | 기입유형 | 묘사       |
| ------- | ---- | -------- |
| orderNo | 필수항목 | 취소할 거래번호 |

 응답 파라미터: 

| 필드명       | 묘사                           |
| --------- | ---------------------------- |
| timestamp | 시스템 타임스탬프(밀리 초수)             |
| result    | 귀환결과                         |
| operate   | 조작결과 : success-성공，failure-실패 |

 요청사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp":"1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
    "data":{
        "orderNo":"12341235123412"           //  의뢰번호
    }
}
```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":{
                        "operate":"success"
                     }
            }
}
```

------

##### 2.4 대량 주문 취소

 공능묘사: 

이용자 주문취소

 요청경로: 

```
/api/v1/order/batchCancel
```

 요청방식: 

```
POST
```

 요청 파라미터: 

| 필드명     | 기입유형 | 묘사        |
| ------- | ---- | --------- |
| orderNo | 필수항목 | 취소할 주문 번호 |

응답 파라미터:

| 필드명       | 묘사                            |
| --------- | ----------------------------- |
| timestamp | 시스템 타임 스탬프 (밀리 초)             |
| result    | 반환 결과                         |
| operate   | 조작 결과 : success-성공，failure-실패 |

 요청 사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp": "1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 암호화 싸인
    },
    "data":{
        "orderNoList":"1612930403329875969,1612930403329875970"           //  주문 번호
    }
}
```

 반환 예시: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":{
                        "failResultList": [
                            {
                                "errMsg": "orderNo is invalid",
                                "orderNo": "1612930403329875969"
                            }
                        ],
                        "successNoList": ["1612930403329875970"]
                     }
            }
}
```

------



#### 3.열람

##### 3.1 개인 자산정보 획득

공능묘사: 

사용자 개인 자산의 상세정보를 획득하다

요청경로:

```
/api/v1/asset/userAssetInfo
```

요청방식:

```
POST
```

인터페이스 요청 파라미터:

 공유 파라미터를 사용하다

응답 파라미터:

| 필드명       | 묘사               |
| --------- | ---------------- |
| userNo    | 사용자의 번호          |
| email     | 사용자의 이메일         |
| timestamp | 시스템 타임스탬프(밀리 초수) |
| result    | 귀환결과             |
| total     | 잔액               |
| available | 사용 가능 잔액         |

요청 사례：  

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp":"1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안 설정 서명
    },
    "data":{

    }
}
```

  귀환 사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{

            "timestamp":"1500000000000",
            "result":{
                        "userNo":"12345",
                        "email":"demouser@demo.domain",
                        "asset":{
                                "USD":
                                    {
                                        "total":"123",
                                        "available": "12"
                                    },
                                "BTC": 
                                    {
                                        "total":"1234",
                                        "available": "123"
                                    }
                                ...
                             }
                    }
            }
}
```

##### 3.2 의뢰증서 상태 조회(의뢰번호에 근거하여)

 공능묘사: 

사용자의 의뢰증서 상태를 획득하다(한번 조회는 최대 50개 기록으로 제한한다) 사용자는 의뢰번호에 근거하여 대응한 의뢰증서의 상태 목록을 획득할수 있다.

 요청경로:

```
/api/v1/order/list
```

 요청방식: 

```
POST
```

 요청 파라미터:

| 필드명         | 기입유형 | 묘사                                       |
| ----------- | ---- | ---------------------------------------- |
| orderNoList | 필수항목 | 조회할 의뢰증서 목록은 한번에 최대로 50개이다. (의뢰증서를 문자열로 배열하고 중간은 쉼표로 나눈다) |

 응답 파라미터: 

| 필드명               | 묘사                                       |
| ----------------- | ---------------------------------------- |
| timestamp         | 타임스탬프(밀리초수)                              |
| result            | 귀환결과                                     |
| orderNo           | 의뢰번호                                     |
| action            | 매매유형 sell-팔다,buy-사다                      |
| orderType         | 의뢰유형은 MKT-시가,LMT-가격제한                    |
| priceLimit        | 의뢰가격                                     |
| state             | 의뢰증서 상태  UNDEAL: 미성립，PARTDEAL:부분 성립，DEAL:완전 성립，CANCEL: 이미 취소 |
| quantity          | 의뢰 수량                                    |
| quantityRemaining | 남은 수량                                    |
| amount            | 의뢰 금액                                    |
| amountRemaining   | 남은 금액                                    |
| fee               | 수속비                                      |
| symbol            | 거래쌍                                      |
| utcUpdate         | 최후 거래성립 타임스탬프(밀리 초급)                     |
| utcCreate         | 의뢰 타임스탬프(밀리 초급)                          |

 요청사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp":"1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
    "data":{
        "orderNoList":"1234123412,1234223452"  //  의뢰 증서 목록 문자열
    }
}
```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000123",
            "result":[ 
                        {
                            "orderNo":"123412313",                 //의뢰 증서
                            "action":"SELL",                     //매매유형  
                            "orderType":"MKT",                   //의뢰 증서 유형  
                            "priceLimit":"0.00000000",           //의뢰가격
                            "symbol":"ETC/BTC",                  //거래쌍
                            "quantity" :"0.00010000",            //의뢰 수량
                            "quantityRemaining":"0.00010000",    //남은 수량
                            "amount":"0.00000000",               //의뢰 금액
                            "amountRemaining":"0.00000000",      //남은 금액
                            "fee":"0.00000000",                  //수속비
                            "utcUpdate":"1500000000000",           //최후 거래성립 타임스탬프
                            "utcCreate":"1500000000000",           //의뢰 타임스탬프
                            "state":"CANCEL"                  //의뢰증서 상태
                        },
                        ...

                    ]
            }
}
```

------

##### 3.3 주문 거래 상세 정보 조회(의뢰 번호에 근거하여)

 공능묘사: 

```
사용자의 거래 성사된 의뢰 증서의 상세 거래 정보를 획득하다(한번에 최대로 50개의 이미 성사된 의뢰증서의 거래 상세정보를 조회할수 있다).
```

 요청경로:

```
/api/v1/order/details
```

 요청방식: 

```
POST
```

 요청 파라미터:

| 필드명         | 기입유형 | 묘사                                       |
| ----------- | ---- | ---------------------------------------- |
| orderNoList | 필수항목 | 조회할 의뢰 증서 목록(의뢰증서를 문자열로 배열하고 중간은 쉼표로 나눈다) |

 응답 파라미터: 

| 필드명               | 묘사                                       |
| ----------------- | ---------------------------------------- |
| timestamp         | 타임스탬프 (밀리 초수)                            |
| result            | 귀환결과                                     |
| orderNo           | 의뢰번호                                     |
| priceLimit        | 의뢰가격                                     |
| price             | 거래 가격                                    |
| quantity          | 의뢰 수량                                    |
| quantityRemaining | 의뢰 남은 수량                                 |
| amount            | 의뢰 금액                                    |
| amountRemaining   | 남은 금액                                    |
| volume            | 거래 수량                                    |
| action            | 매매유형 SELL-팔다,BUY-사다                      |
| orderType         | 의뢰유형은 MKT-시가,LMT-가격제한                    |
| fee               | 거래 수속비                                   |
| feeCurrency       | 거래 수수료 통화                                |
| state             | 의뢰증서 상태  UNDEAL: 미성립，PARTDEAL: 부분 성립，DEAL: 완전 성립，CANCEL:  이미 취소 |
| matchType         | 매칭 유형：MAKER- 피동적인 매칭，TAKER- 주동적인 매칭      |
| symbol            | 거래쌍                                      |
| detail            | 거래명세                                     |
| utcDeal           | 타임스탬프(밀리 초수)                             |

 요청사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp": "1500000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
    "data":{
        "orderNoList":"1234123412,1234223452"  //  의뢰 증서 목록 문자열
    }
}
```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp": "1500000000",
            "result":[
                        { 
                                    "orderNo":"213412341",                       //의뢰번호
                                    "priceLimit": "0.00000000",                //의뢰가격
                                    "quantity": "1.00000000",                  //의뢰 수량
                                    "symbol":"ETC/BTC",                        //거래 화폐 종류
                                    "action":"SELL",                           //매매유형
                                    "orderType":"MKT",                         //의뢰 증서 유형
                                    "fee":"0.23",                                //수속비  
                                    "quantityRemaining": "0.00000000",         //남은 금액
                                    "amount": "0.00000000",                    //의뢰 금액
                                    "amountRemaining": "0.00000000",           //남은 금액
                                    "state":"DEAL",                            //의뢰증서 상태
                                    "detail":[
                                                {
                                                    "matchType":"MAKER",        //매칭 유형
                                                    "price": "0.00213640",        //거래 가격
                                                    "volume": "0.42220000",       //거래 수량
                                                    "utcDeal":"123123412",        //거래 시간
                                                    "fee":"0.01",				   
                          						  "feeCurrency":"BTC"
                                                },
                                                ...
                                            ]    
                        }

                        ...
                    ]
            }
}
```

------

##### 3.4 오더번호 목록(개인이 완전히 거래 성사하지 못한 의뢰 증서 목록)

 공능묘사: 

최신 오더번호 목록 요구(제일 최근의 의뢰 증서 목록)

 요청경로:

```
/api/v1/order/openList
```

 요청방식: 

```
POST
```

 요청 파라미터:

| 필드명    | 기입유형  | 묘사                          |
| ------ | ----- | --------------------------- |
| symbol | 非필수항목 | 거래쌍 , 기입하지 않으면 모든 거래        |
| num    | 필수항목  | 요구한 증서수는 최대로  1000을 초과하지 않음 |

 응답 파라미터: 

| 필드명       | 묘사           |
| --------- | ------------ |
| timestamp | 타임스탬프(밀리 초수) |
| result    | 귀환결과         |

 요청사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp":"1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
    "data":{
        "symbol":"ETC/BTC",                  //  거래쌍
      	"num":"1000"						   //돌아온 증서량(최대로 1000을 초과하지 않는다)
    }
}
```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":[
                  "1603147161792831491",
                  "1603147093327106049",
                  "1603147072028430337",
              	  ...
             ]
    }
}
```

------

##### 3.5 개인 거래내역조회

공능묘사: 

개인 거래내역요청

 요청경로: 

```
/api/v1/order/history
```

 요청방식: 

```
POST
```

 요청 파라미터: 

| 필드명          | 기입유형   | 묘사                                       |
| ------------ | ------ | ---------------------------------------- |
| symbol       | 필수항목   | 필수 입력 항목                                 |
| utcStart     | 필수항목   | 시작 시간 조회 (주문시간 조회≥ 해당 시간의 위탁증서，밀리초 타임 스탬프) |
| utcEnd       | 필수항목아님 | 종료시간 조회 (주문시간 조회≤ 해당 시간의 위탁주문서, 밀리초 타임 스탬프) |
| startOrderNo | 필수항목아님 | 거래 주문 시간 (조회 결과에는 해당 주문서의 데이터가 포함되지 않으며, 미 입력시 첫 페이지 데이터를 검색한다) |
| withTrade    | 필수항목아님 | 주문서에상응하는 거래 상세내역 반환이 필요한가요? (true-필요, false-불필요 (소문자)) |
| size         | 필수항목아님 | 조회 데이터건수 (불러오기 범위는 잠정적으로 1~100)          |

 响应参数: 

| 필드명               | 묘사                                       |
| ----------------- | ---------------------------------------- |
| timestamp         | 타임 스탬프 (밀리 초)                            |
| result            | 반환 결과                                    |
| orderNo           | 주문 번호                                    |
| action            | 매매유형 SELL-매수, BUY-매도                     |
| orderType         | 주문 유형 MKT-시장가, LMT-제한 가격                 |
| priceLimit        | 주문 가격                                    |
| priceAverage      | 평균 거래 가격                                 |
| state             | 주문 상태  UNDEAL:거래 실패，PARTDEAL:부분 거래 성공，DEAL:거래 성공，CANCEL: 취소 성공 |
| quantity          | 주문 수량                                    |
| quantityRemaining | 남은 수량                                    |
| amount            | 주문 금액                                    |
| amountRemaining   | 남은 금액                                    |
| fee               | 수수료                                      |
| feeCurrency       | 거래 수수료 통화                                |
| symbol            | 거래 페어                                    |
| utcUpdate         | 마지막 거래 타임 스탬프 (밀리 초)                     |
| utcCreate         | 주문 타임 스탬프 (밀리 초)                         |
| detail            | 거래 상세 내역                                 |
| matchType         | 매치유형 (Match Type): PASSIVE-피동 매치, ACTIVE-능동 매치 |
| dealNo            | 주문 번호                                    |
| volume            | 거래량                                      |
| price             | 주문 가격                                    |
| utcDeal           | 거래 타임 스탬프 (밀리 초)                         |

 요청 예시： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp": "1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
    "data":{
        "symbol":"ETC/BTC",                    //  거래 페어
      	"utcStart":"1536818874583",            //  거래 주문 시간 
      	"withTrade":"true"                     //  주문서에 상응하는 거래 상세내역 반환이 필요한가요?
    }
}
```

 반환 예시: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":1500000000123,
            "result":[ 
                        {
                            "orderNo":"123412313",                 //주문 번호
                            "action":"SELL",                     //매매 유형  
                            "orderType":"MKT",                   //주문 유형
                            "priceAverage": "0.00000000",
                            "priceLimit":"0.00000000",           //주문 가격
                            "symbol":"ETC/BTC",                  //거래 페어
                            "quantity" :"0.00010000",            //주문량
                            "quantityRemaining":"0.00010000",    //남은량
                            "amount":"0.00000000",               //주문 금액
                            "amountRemaining":"0.00000000",      //남은 금액
                            "fee":"0.00000000",                  //수수료
                            "utcUpdate":"1500000000000",           //마지막 거래 시간
                            "utcCreate":"1500000000000",           //주문 시간
                            "state":"CANCEL",                  //주문 상태
                            "detail": [
                                  {
                                      "dealNo": "234234114241",
                                      "matchType": "ACTIVE",
                                      "price": "0.00001000",
                                      "utcDeal": "1500000000000",
                                      "volume": "1.4266",
                                      "fee":"0.01",				   
                          			 "feeCurrency":"BTC"
                                  },
                                  {
                                      "dealNo": "24234212312",
                                      "matchType": "PASSIVE",
                                      "price": "0.00001000",
                                      "utcDeal": "1500000000000",
                                      "volume": "0.00001000",
                                      "fee":"0.01",				   
                          			 "feeCurrency":"BTC"
                                  }
                              ],
                        },
                        ...

                    ]
            }
}
```

##### 3.6 개인 거래내역 조회

 공능묘사: 

개인 거래내역 요청

 요청경로:

```
/api/v1/order/tradeHistory
```

 요청방식: 

```
POST
```

 요청 파라미터:

| 필드명         | 기입유형   | 묘사                                       |
| ----------- | ------ | ---------------------------------------- |
| utcStart    | 필수항목   | 시작 시간 조회 (주문시간 조회≥ 해당 시간의 위탁증서，밀리초 타임 스탬프) |
| symbol      | 필수항목아님 | 거래 페어                                    |
| utcEnd      | 필수항목아님 | 종료시간 조회 (주문시간 조회≤ 해당 시간의 위탁주문서, 밀리초 타임 스탬프) |
| startDealNo | 필수항목아님 | 거래 주문 시간 (조회 결과에는 해당 주문서의 데이터가 포함되지 않으며, 미 입력시 첫 페이지 데이터를 검색한다) |
| size        | 필수항목아님 | 조회 데이터 건수 (마지막 데이터와 size+1데이터의 dealNo가 동일하면, size+1데이터를 같이 반환한다. 이때 반환된 결과의 건수는 size+1이다) |

 응답 파라미터: 

| 필드명         | 묘사                                       |
| ----------- | ---------------------------------------- |
| timestamp   | 타임 스탬프 (밀리 초)                            |
| result      | 반환 결과                                    |
| orderNo     | 주문번호                                     |
| action      | 매매유형 SELL-매수, BUY-매도                     |
| orderType   | 주문 유형 MKT-시장가, LMT-제한 가격                 |
| symbol      | 거래 페어                                    |
| matchType   | 매치유형 (Match Type): PASSIVE-피동 매치, ACTIVE-능동 매치 |
| dealNo      | 거래 주문번호                                  |
| volume      | 거래량                                      |
| price       | 거래 가격                                    |
| fee         | 거래 수속비                                   |
| feeCurrency | 거래 수수료 통화                                |
| utcDeal     | 거래 타임 스탬프 (밀리 초)                         |

 요청사례：

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp": "1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 암호화 싸인
    },
    "data":{
        "symbol":"ETC/BTC",                    //  거래쌍
      	"utcStart":"1536818874583",            //  거래 주문 시간 
      	"withTrade":"true"                     //  주문서에 상응하는 거래 상세내역 반환이 필요한가요
    }
}
```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp": "1500000000",
            "result":[ 
                        {
                          "dealNo":"12312312312312",    //거래 주문번호
                          "symbol": "BTC/USD",          //거래쌍
                          "matchType":"PASSIVE",        //매치 유형 (Match Type)
                          "orderNo":"32423412412",      //주문 번호
                          "orderType":"MKT",            //매치 유형 (Match Type)
                          "action":"SELL",              //매매 유형
                          "price": "0.00213640",        //거래 가격
                          "volume": "0.42220000",       //거래량
                          "utcDeal": "123123412",        //거래 시간
                          "fee":"0.01",				   
                          "feeCurrency":"BTC"			
                        },
                        ...

                    ]
            }
}
```

##### 3.7 거래가능한 거래쌍 목록

 공능묘사: 

목전 무역센터의 거래가능한 거래쌍 목록을 요구하다

 요청경로:

```
/api/v1/market/symbolList
```

 요청방식: 

```
POST
```

 요청 파라미터:

 공유 파라미터 사용

 응답 파라미터: 

| 필드명            | 묘사           |
| -------------- | ------------ |
| timestamp      | 타임스탬프(밀리 초수) |
| result         | 귀환결과         |
| symbol         | 거래쌍          |
| quantityMin    | 최소 의뢰 수량     |
| quantityMax    | 최대 의뢰 수량     |
| priceMin       | 최소 의뢰 가격     |
| priceMax       | 최대 의뢰 가격     |
| deviationRatio | 의뢰가 최대 편차 계수 |

 요청사례： 

```
{
    "common":{
        "accesskey" : "1900000109",            // 통행증
        "timestamp":"1500000000000",            // 타임스탬프
        "sign":"sdfsdfa1231231sdfsdfsd"        // MD5 보안설정 서명
    },
  "data":{
    
  }
}
```

 귀환사례: 

```
{
    "code":"1000",
    "msg":"success",
    "data":{
            "timestamp":"1500000000000",
            "result":[
                {
                  "symbol": "BTC/USD",						//거래쌍
                  "quantityMin": "0.00100000000",			 //최소 의뢰 수량
                  "quantityMax": "5000.00000000000",		 //최대 의뢰 수량
                  "priceMin": "0.00100000000",				//최소 의뢰 가격
                  "priceMax": "9999.00000000000",			//최대 의뢰 가격
                  "deviationRatio": "0.3"				    //의뢰가 최대 편차 계수
            	},
              	{
                  "symbol": "ETH/BTC",						//거래쌍
                  "quantityMin": "0.00001000000",			 //최소 의뢰 수량
                  "quantityMax": "8000.00000000000",		 //최대 의뢰 수량
                  "priceMin": "0.00001000000",				//최소 의뢰 가격
                  "priceMax": "8000.00000000000",			//최대 의뢰 가격
                  "deviationRatio": "0.3"					//의뢰가 최대 편차 계수
            	},
                  ...
             ]
    }
}
```

------

#### 

## 저희를 연락하십시오

```
도움이 필요하시면 아래의 api문제교류 동아리를 가입하세요(가입시 비고란에 api+coinsuper아이디를 입력하세요)：
1.QQ동아리：472488338 
2.Telegram 전문 동아리：https://t.me/joinchat/HEgiSxBKVx6nwQ33otJ3Zg
```

