## 최신 토픽 목록 조회

```java
Hibernate: 
    select
    from
        topic t1_0 
    order by
        t1_0.last_pin_updated_at desc
```

- 기준 데이터 : 약 3000개 
  - index : (is_deleted) - 0.00641725s
  - index : (is_deleted,last_pin_updated_at) - 0.0021435s

- 3배의 성능 차이로 인해 (is_deleted, last_pin_updated_at)로 인덱스 설정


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