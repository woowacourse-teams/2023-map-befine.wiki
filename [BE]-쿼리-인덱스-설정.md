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

SELECT
FROM Location
WHERE ST_Contains(ST_Buffer(:coordinate, :distance), l.coordinate.coordinate)
```
![image](https://github.com/woowacourse-teams/2023-map-befine/assets/97426362/ddaaa619-8178-4fda-bcd9-63d225aa51ca)

- 공간 인덱스 적용
- 기준 데이터 : 101,813 개

### 공간 인덱스 적용 전
- 1km 이내 (40건) - 0.20068475
- 3km 이내 (300건) - 0.20049575
### 공간 인덱스 적용 후
- 1km 이내 (40건) - 0.00388475
- 3km 이내 (300건) - 0.02058175

최소 10배의 성능 향상 확인됨.

![image](https://github.com/woowacourse-teams/2023-map-befine/assets/97426362/1785adb5-aa89-4844-a8fd-b347b322a010)
