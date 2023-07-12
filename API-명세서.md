
<br>
<br>

> ⚠️ 스프린트2 피그마 시안에서 로그인이 필요한 기능, 덧글 기능을 제외한 것을 기준으로 명세를 작성함. <br>
> 기능 별 요청/응답 예시에는 요구되는 헤더, 바디의 형식을 작성함.

<br>

# 토픽

| 기능                                | HTTP Method | URL           | HTTP Status |
|-----------------------------------|-------------|---------------|-------------|
| [토픽 목록 조회](#토픽-목록-조회)             | get         | /topics       | 200         |
| [현재 위치 인기 토픽 조회](#현재-위치-인기-토픽-조회) | get         | /topics/best  | 200         |
| [토픽 상세 조회](#토픽-상세-조회)             | get         | /topics/{id}  | 200         |
| [새로운 토픽 생성](#새로운-토픽-생성)           | post        | /topics/new   | 201         |
| [기존 토픽 병합](#기존-토픽-병합)             | post        | /topics/merge | 201         |
| [토픽 정보 수정](#토픽-정보-수정)             | put         | /topics/{id}  | 200         |
| 토픽 삭제                             | delete      | /topics/{id}  | 204         |

<br>

## 🖥️ 기능 별 요청 / 응답 예시

### 토픽 목록 조회

- **Request**

    ```
    Accept : Application/json
    ```

- **Response**

    ```json
    Content-Type : Application/json
    
  [
      {
        "id": "토픽 ID",
        "name": "토픽 이름",
        "description": "토픽 설명",
        "pinCount": 10,
        "updatedAt": "2023-07-12" // 마지막으로 업데이트 된 시각
      },
      {
        "id": "토픽 ID",
        "name": "토픽 이름",
        "description": "토픽 설명",
        "PinCount": 10,
        "updatedAt": "2023-07-12" // 마지막으로 업데이트 된 시각
      }
    ]
    ```

<br>

### 현재 위치 인기 토픽 조회

- **Request**
  - 지도 도입 전까지는 기준 반경 값 고정 (10km?)

    ```json
    {
      "latitude": "현재 위도",
      "longitude": "현재 경도"
    }
    ```

- **Response**

    ```json
    Content-Type : Application/json
    
    [
      {
        "id": "토픽 ID",
        "name": "토픽 이름",
        "description": "토픽 설명",
        "pinCount": 10,
        "updatedAt": "2023-07-12" // 마지막으로 업데이트 된 시각
      },
      {
        "id": "토픽 ID",
        "name": "토픽 이름",
        "description": "토픽 설명",
        "pinCount": 10,
        "updatedAt": "2023-07-12" // 마지막으로 업데이트 된 시각
      }
    ]
    ```

<br>

### 토픽 상세 조회

- **Request**

    ```
    Accept : Application/json
    ```

- **Response**

    ```json
    Content-Type : Application/json
    
    {
      "id" : "토픽 ID",
      "name" : "토픽 이름",
      "description" : "토픽 설명",
      "pinCount": 10,
      "updatedAt" :  "2023-07-12", // 마지막으로 업데이트 된 시각
      "pins" : [
        {
          "id" : "핀 ID",
          "name" : "핀 이름",
          "address" : "핀 주소",
          "description" : "핀 설명",
          "latitude" : "핀 위도",
          "longtitude" : "핀 경도"
        },
        {
          "id" : "핀 ID",
          "name" : "핀 이름",
          "address" : "핀 주소",
          "description" : "핀 설명",
          "latitude" : "핀 위도",
          "longtitude" : "핀 경도"
          }
        }
      ]
    }
    
    ```

<br>

### 새로운 토픽 생성

- **Request**

    ```json
    Content-Type: application/json
    
    {
      "name": "토픽 이름",
      "descrpition": "토픽 관련 설명"
      "pins": [1,2,3] // 빈 리스트인 경우 빈 토픽 생성, 핀의 아이디가 있다면 해당 핀의 정보를 포함한 토픽 생성
    }	
    ```

- **Response**

    ```
    Location: /topics/{topicId}
    ```

<br>

### 기존 토픽 병합

- **Request**

    ```json
    Content-Type: application/json
    
    {
      "name": "토픽 이름",
      "descrpition": "토픽 관련 설명",
      "topics": [1, 2, 3]
    }
    ```

- **Response**

    ```
    Location: /topics/{topicId}
    ```

<br>

### 토픽 정보 수정

- **Request**

    ```json
    Content-Type: application/json
    
    {
      "name": "토픽 이름",
      "descrpition": "토픽 관련 설명"
    }
    ```

- **Response**

    ```
    Location: /topics/{topicId}
    ```

<br>

# 핀

| 기능                  | HTTP Method | URL           | HTTP Status |
|---------------------|-------------|---------------|-------------|
| [핀 목록 조회](#핀-목록-조회) | get         | /pins         | 200         |
| [핀 상세 조회](#핀-상세-조회) | get         | /pins/{pinId} | 200         |
| [핀 생성](#핀-생성)       | post        | /pins         | 201         |
| [핀 정보 수정](#핀-정보-수정) | put         | /pins/{pinId} | 200         |
| 핀 제거                | delete      | /pins/{pinId} | 204         |

## 🖥️ 기능 별 요청 / 응답 예시

### 핀 목록 조회

- **Request**

    ```
    Accept : Application/json
    ```

- **Response**

    ```json
    Content-Type : Application/json
    
    [
      {
        "id" : "핀 ID", 
        "name" : "핀 이름",
        "address" : "핀 주소",
        "description" : "핀 설명",
        "latitude" : "핀 위도",
        "longtitude" : "핀 경도"
      },
      {
        "id" : "핀 ID", 
        "name" : "핀 이름",
        "address" : "핀 주소",
        "description" : "핀 설명",
        "latitude" : "핀 위도",
        "longtitude" : "핀 경도"
      }
    ]
    ```

<br>

### 핀 상세 조회

- **Request**

    ```
    Accept : Application/json
    ```

- **Response**

    ```json
    Content-Type : Application/json
    
    {
      "id" : "핀 ID", 
      "name" : "핀 이름",
      "address" : "핀 주소",
      "description" : "핀 설명",
      "latitude" : "핀 위도",
      "longtitude" : "핀 경도",
      "updatedAt" : "2023-07-12" // 업데이트 일자
    }
    ```

<br>

### 핀 생성

- **Request**

    ```json
    Content-Type : Application/json
    
    {
      "topicId" : 1,
      "name" : "핀 이름",
      "address" : "핀 주소",
      "description" : "핀 설명",
      "latitude" : "핀 위도",
      "longtitude" : "핀 경도"
    }
    ```

- **Response**

    ```
    Location : /pin/{pinId}
    ```

<br>

### 핀 정보 수정

- **Request**

    ```json
    Content-Type : Application/json
    
    {
      "name" : "핀 이름",
      "description" : "핀 설명"
    }
    ```

- **Response**

    ```
    Location : /pin/{pinId}
    ```
