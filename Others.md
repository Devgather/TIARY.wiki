# 성능 최적화

## 실험 조건

### 공통

| 항목 | 값 |
| - | - |
| 애플리케이션 | 로컬 환경 (0.5vCPU, 0.461GiB RAM) |
| MySQL | Amazon RDS (2vCPU, 1GiB RAM) |
| Redis | 로컬 환경 (2vCPU, 0.5GiB RAM) |
| 테스트 시간 | 10분 |

### 최근 TIL 목록 조회

| 항목 | 값 |
| - | - |
| 데이터 개수 | 5,007,433 |
| Vusers | 2 |

### 프로필별 TIL 목록 조회

| 항목 | 값 |
| - | - |
| 데이터 개수 | 5 |
| Vusers | 100 |

### 프로필별 태그로 TIL 목록 조회

| 항목 | 값 |
| - | - |
| 데이터 개수 | 1 |
| Vusers | 100 |

### TIL 댓글 목록 조회

| 항목 | 값 |
| - | - |
| 데이터 개수 | 5 |
| Vusers | 100 |

## 생성 일자 인덱스 적용

### 기존 문제점

Pagination을 사용하는 API에서 생성 일자로 정렬을 수행하고 있었지만, 정렬 기준 컬럼인 생성 일자에 인덱스가 없어서 속도가 저하되는 문제가 있었습니다.

``` java
final Pageable pageable = PageRequest.of(page, size, Sort.by("createdDate").descending());
```

### 개선 사항

TIL, TILTag, Comment 테이블의 생성 일자 컬럼에 인덱스를 추가하였습니다. 이렇게 함으로써 정렬 시 탐색 속도가 향상되어 Pagination을 이용한 조회 속도가 빨라졌습니다.

``` sql
CREATE TABLE til
(
    id                 BIGINT       NOT NULL AUTO_INCREMENT,
    profile_id         BIGINT       NOT NULL,
    uuid               CHAR(36)     NOT NULL,
    title              VARCHAR(255) NOT NULL,
    content            LONGTEXT     NOT NULL,
    created_date       DATETIME     NOT NULL,
    last_modified_date DATETIME     NOT NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (profile_id)
        REFERENCES profile (id)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    UNIQUE INDEX (uuid),
    INDEX (created_date)
) ENGINE=InnoDB;

CREATE TABLE til_tag
(
    til_id             BIGINT   NOT NULL,
    tag_id             BIGINT   NOT NULL,
    uuid               CHAR(36) NOT NULL,
    created_date       DATETIME NOT NULL,
    last_modified_date DATETIME NOT NULL,
    PRIMARY KEY (til_id, tag_id),
    FOREIGN KEY (til_id)
        REFERENCES til (id)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    FOREIGN KEY (tag_id)
        REFERENCES tag (id)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    UNIQUE INDEX (uuid),
    INDEX (created_date)
) ENGINE=InnoDB;

CREATE TABLE comment
(
    id                 BIGINT       NOT NULL AUTO_INCREMENT,
    profile_id         BIGINT       NOT NULL,
    til_id             BIGINT       NOT NULL,
    uuid               CHAR(36)     NOT NULL,
    content            VARCHAR(255) NOT NULL,
    created_date       DATETIME     NOT NULL,
    last_modified_date DATETIME     NOT NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (profile_id)
        REFERENCES profile (id)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    FOREIGN KEY (til_id)
        REFERENCES til (id)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    UNIQUE INDEX (uuid),
    INDEX (created_date)
) ENGINE=InnoDB;
```

### 결과

<div align="center">
    <img src="https://github.com/user-attachments/assets/eb51591e-bd5c-4adb-8bc6-04d3d97e574f"/>
    <img src="https://github.com/user-attachments/assets/64f306e2-a83f-4d4e-aa48-d53c885622ce"/>
</div>

## 캐싱 도입

### 기존 문제점

최근 TIL 목록 조회는 다른 API들과 달리 대규모 데이터를 정렬하다 보니 수행 시간이 오래 걸리는 문제가 발생했습니다.

### 개선 사항

해당 문제를 해결하기 위해 Redis를 활용한 캐싱을 도입했습니다. 또한 TIL 관련 데이터에 변경이 발생할 때마다 캐시를 무효화하도록 구현하여 최신 데이터가 반영되도록 했습니다.

``` java
@CacheEvict(value = "recentTilList", cacheManager = "redisCacheManager", allEntries = true)
public TilWritingResponseDto writeTil(final String profileUuid, final TilWritingRequestDto requestDto) {
    ...
}

@Cacheable(value = "recentTilList", key = "#pageable", cacheManager = "redisCacheManager")
public RecentTilListReadResponseDto readRecentTilList(final Pageable pageable) {
    ...
}

@CacheEvict(value = "recentTilList", cacheManager = "redisCacheManager", allEntries = true)
public TilEditResponseDto updateTil(final String profileUuid, final String tilUuid, final TilEditRequestDto requestDto) {
    ...
}

@CacheEvict(value = "recentTilList", cacheManager = "redisCacheManager", allEntries = true)
public TilDeletionResponseDto deleteTil(final String profileUuid, final String tilUuid) {
    ...
}
```

### 결과

<div align="center">
    <img src="https://github.com/user-attachments/assets/8d4935bf-13aa-4790-a46f-3893780f6247"/>
    <img src="https://github.com/user-attachments/assets/17e2754b-b29d-466a-a06c-dd4a995dd784"/>
</div>