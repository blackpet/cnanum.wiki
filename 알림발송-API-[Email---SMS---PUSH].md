## Usage
### Service Member Fields Injection

```
  @Autowired
  private EduMessageServiceImpl messageService;
```



### Fully Sample Code (Send email)
```
    /**
     * 0. 메세지 유형 지정
     * 1. 발신자 지정 (직접지정 or 기준코드:9002 or 차수코드)
     * 2. 템플릿 지정 (기준코드:9001)
     * 3. 수신자 지정 & 수신자별 템플릿 치환 데이터 설정
     * 4. 발송()
     */
    EduMessage msg = new EduMessage();
    // 0. 메세지 유형 지정
    msg.setType(EduMessage.MESSAGE_TYPE_EMAIL);
    // 1. 발신자 지정
    msg.setSenderCd("SUBJ_APPL");
    // 2. 템플릿 지정
    msg.setTemplateCd("SUBJ_APPL");

    // [Email 전용:Optional] 첨부파일 지정 (FB_REPOSITORY_FILE.FILEID)
    msg.setFileId("32");

    // 대상자 조회!
    List<DataBox> list = studentAdminDao.selectStudentList(box);

    for (DataBox t : list) {
      // 3. 수신자 지정 & 수신자별 템플릿 치환 데이터 설정
      
      // 치환 데이터
      Map<String, String> map = new HashMap<>();
      map.put("name", t.getString("d_name"));
      map.put("compNm", t.getString("d_compnm"));
      map.put("deptNm", t.getString("d_deptnm"));
      
      // 수신자 추가
      msg.addReceiver(t.getString("d_userid"), map);
    }
    
    // 4. 발송()
    messageService.sendMessage(msg);
```



## EduMessage

### 알림 유형

```
  msg.setType(String type)
```


### type String

유형별 String value는 상수로 선언되어 있으니 해당 field 를 사용하시기 바랍니다.

* Email: EduMessage.MESSAGE_TYPE_EMAIL
* SMS: EduMessage.MESSAGE_TYPE_SMS
* PUSH: EduMessage.MESSAGE_TYPE_PUSH




### Template

```
  msg.setTemplateCd(String templateCd)
```

요건정의된 모든 알림 항목은 정책서를 참고 바랍니다. (현재는 4/16일자가 최신버전입니다.)

> \\172.26.10.149\교육정보시스템\02. 설계단계\2.3 정책서\NSEdu_AN_02_정책서_V0.1_20200416.xlsx


정책서 내 **템플릿(파일) 코드**는 9001 기준코드에 항목별 코드가 등록되어 있습니다.
템플릿 코드에 등록되어 있는 템플릿 파일의 위치는 개발 source 내 classpath 에 위치합니다.

> 템플릿 classpath: com/firstbrain/notify/template/


### Template File Signature

템플릿 파일의 유형은 HTML 파일 입니다.
알림 수신함의 Header 정보와 알림 발송 내용의 Body 로 구성됩니다.

#### Header

헤더 정보는 알림 수신함에 저장될 4가지 데이터들로 구성됩니다.

```
1. <title>
2. <meta name="gubun">
3. <meta name="subtitle">
4. <meta name="item">
```
 
##### 1. 알림 제목

FB_ALARM_RECEIVE.TITLE 컬럼 value

알림 제목은 이메일의 경우 메일 제목으로 발송됩니다.

```
  <title>질문에 답변이 등록되었습니다.</title>
```


##### 2. 알림 구분

FB_ALARM_RECEIVE.GUBUN 컬럼 value

알림 수신함에서 사용될 알림 구분 값입니다.

```
  <meta name="gubun" content="80" />
```

content 값은 템플릿 상단에 표기되어 있는 값을 참조 하시기 바랍니다.

```
  <meta gubun="20" description="학습" />
  <meta gubun="30" description="소셜러닝" />
  <meta gubun="50" description="시설" />
  <meta gubun="70" description="Expert" />
  <meta gubun="80" description="교육지원" />
```


##### 3. 부 제목

FB_ALARM_RECEIVE.SUB_TITLE 컬럼 value

```
  <meta name="subtitle" content="교육개설 요청" />
```


##### 4. item-name

FB_ALARM_RECEIVE.ITEM_NM 컬럼 value

```
  <meta name="item" content="Q&A 답변 알림" />
```


#### Body

BODY Tag 내의 내용이 실제 발송되는 내용이 됩니다.

Email 템플릿의 경우는 HTML 내용이 들어갑니다.
SMS/PUSH 템플릿의 경우 Plain Text 내용이 들어갑니다.



#### Templating

템플릿 파일 내에 템플릿 키워드 표기법은 **#{**key**}** 형태 입니다.

key 위치에 원하는 변수명을 기입하고 수신자 지정 시 수신자별 치환 Map 에 해당 값을 지정하면 발송 시 해당 키워드가 치환되어 발송 됩니다.


#### Email Template Sample

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta gubun="20" description="학습" />
    <meta gubun="30" description="소셜러닝" />
    <meta gubun="50" description="시설" />
    <meta gubun="70" description="Expert" />
    <meta gubun="80" description="교육지원" />

    <title>[교육] 수강신청 안내</title>
    <meta name="gubun" content="20">
    <meta name="subtitle" content="#{name}님 수강신청이 확인되었습니다.">
    <meta name="item" content="#{compNm} / #{deptNm}">
</head>
<body>
<h1>수강신청 안내</h1>

<div>#{name}님 수강신청을 환영합니까?</div>
<div>소속회사: #{compNm}</div>
<div>부서: #{deptNm}</div>
</body>
</html>

```


#### SMS Template Sample

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta gubun="20" description="학습" />
    <meta gubun="30" description="소셜러닝" />
    <meta gubun="50" description="시설" />
    <meta gubun="70" description="Expert" />
    <meta gubun="80" description="교육지원" />

    <title>SMS Template</title>
    <meta name="gubun" content="20">
    <meta name="subtitle" content="수강 취소 sub-title">
    <meta name="item" content="수강 취소 item-nm">
</head>
<body>

#{name} 님 안녕하세요.
#{subj} 과정 수강이 취소 처리 되었습니다.

</body>
</html>

```



### 발신자 지정

#### 1. USERID 로 지정

```
  msg.setSenderId(String userid);
```


#### 2. 기준코드(9002)로 지정

9002 기준코드에 각 알림 항목별 담당자 USERID 가 저장되어 있습니다. 해당 담당자를 발신자로 지정할 경우 사용합니다.

```
  msg.setSenderCd(String code);
```


#### 3. 차수 담당자 지정
과정코드 (subjCd) 와 차수코드 (subjSeq) 로 해당 차수의 **차수운영담당자**를 발신자로 지정합니다.

```
  msg.setSubjCd(String subjCd);
  msg.setSubjSeq(String subjSeq);
```



### 수신자 지정

수신자의 USERID 와 템플릿의 치환 메세지를 설정하여 수신자로 추가


#### Template Sample

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta gubun="20" description="학습" />
    <meta gubun="30" description="소셜러닝" />
    <meta gubun="50" description="시설" />
    <meta gubun="70" description="Expert" />
    <meta gubun="80" description="교육지원" />

    <title>[교육] 수강신청 안내</title>
    <meta name="gubun" content="20">
    <meta name="subtitle" content="#{name}님 수강신청이 확인되었습니다.">
    <meta name="item" content="#{compNm} / #{deptNm}">
</head>
<body>
<h1>수강신청 안내</h1>

<div>#{name}님 수강신청을 환영합니까?</div>
<div>소속회사: #{compNm}</div>
<div>부서: #{deptNm}</div>
</body>
</html>

```


#### 수신자 추가

```
  // 치환 데이터
  Map<String, String> map = new HashMap<>();
  map.put("name", "홍길동");
  map.put("compNm", "(주)회사");
  map.put("deptNm", "인재개발팀");
  
  // 수신자 추가
  msg.addReceiver(String userid, map);
```




## Retrieve User Info

수신자와 발신자 정보를 조회할 때 사용할 수 있는 API 입니다.
주로 발신자 정보 조회 때에 사용되며
발신자가 학습자이고 수신자가 담당자 또는 특정 학습자인 경우 모두 사용 가능합니다.


### 1. USERID 로 조회

FB_MEMBER.USERID 로 조회하는 API

```
  EduReceiver user = messageService.selectUserInfoById(String userid);
```


### 2. 기준코드(9002)로 조회

기능별 담당자를 기준코드로 조회하는 API

기준코드: FB_CODE.GUBUN = '9002'

```
  EduReceiver user = messageService.selectUserInfoByCode(String code);
```


### 3. 차수 담당자 조회

차수운영 담당자를 조회하는 API

차수운영 담당자: FB_SUBJSEQ.SUBJSEQ_USERID


```
  EduReceiver user = messageService.selectUserInfoBySubj(String subjCd, String subjSeq);
```





### Email 파일첨부

Email 유형의 알림을 발송 시 첨부파일을 추가할 경우 사용합니다.
인자로 사용되는 fileId 는 FB_REPOSITORY_FILE.FILEID 컬럼 value 입니다.

```
  msg.setFileId(String fileId);
```