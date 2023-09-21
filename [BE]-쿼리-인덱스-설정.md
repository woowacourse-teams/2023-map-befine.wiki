## 최신 토픽 목록 조회

```java
Hibernate: 
    select
    from
        topic t1_0 
    order by
        t1_0.last_pin_updated_at desc
```

- 기준 데이터 : 99000개


index | [Full Scan](#full-scan) | [(is_deleted)](#is_deleted) | [(last_pin_updated_at)](#last_pin_updated_at) | [(is_deleted, last_pin_updated_at)](#is_deletedlast_pin_updated_at)
-- | -- | -- | -- | --
duration | 0.126689s | 0.2327145s | 0.002079s | 0.0021435s
cost | 10133 | 5648 | 10133 | 5648


- duration과 cost 종합 고려, (is_deleted, last_pin_updated_at)로 선택

### full scan  
![full scan](https://github.com/woowacourse-teams/2023-map-befine/assets/112045553/49223fdd-e542-4fca-ac24-0c923c76194c)

## index 

### (is_deleted)
![is_deleted](https://github.com/woowacourse-teams/2023-map-befine/assets/112045553/d3f143ea-17f2-4377-a1da-6ccc67733493)

### (last_pin_updated_at)
![last_pin_updated_at](https://github.com/woowacourse-teams/2023-map-befine/assets/112045553/039866c1-a0d9-4768-95ff-c8af136277dd)


### (is_deleted,last_pin_updated_at)
![both](https://github.com/woowacourse-teams/2023-map-befine/assets/112045553/8c870861-4c5e-43a9-85e5-64f5e355556f)


## 근처 핀 목록 조회

```java

Hibernate: 
    select
    from
        location l1_0 
    where
        (
            6371000*acos((((cos(radians(?))*cos(radians(l1_0.latitude)))*cos((radians(l1_0.longitude)-radians(?))))+(sin(radians(?))*sin(radians(l1_0.latitude)))))
        )<=?
```

- 인덱스 미설정
- 공간 인덱스를 사용하기 위해선, 두 개의 좌표를 한 컬럼에 저장하는 별도의 데이터 타입(Point)으로 설정해주어야 함.
- 현재 테이블 구조
  - 위·경도 값을 별도로 저장
- 마이그레이션 비용으로 인한 추후 도입 예정.