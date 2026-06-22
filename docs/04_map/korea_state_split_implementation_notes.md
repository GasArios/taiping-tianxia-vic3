# 한반도 주 세분화 구현 노트

작성일: 2026-06-21

이 문서는 `태평천하` 모드의 한반도 주 세분화 1차 구현을 나중에 다시 수정할 때 참고하기 위한 작업 기록이다.

## 구현 요약

바닐라 한반도 5개 주를 `STATE_TTX_*` 접두어를 가진 11개 주로 교체했다. 기존 바닐라 주 키인 `STATE_SEOUL`, `STATE_BUSAN`, `STATE_YANGHO`, `STATE_SARIWON`, `STATE_PYONGYANG`는 모드 내부 참조에서 제거했다.

새 주 ID는 `9000~9010`을 사용한다.

| 주 키 | ID | 한국어명 | 시작 소유국 | 농지 |
|---|---:|---|---|---:|
| `STATE_TTX_PYONGYANG` | 9000 | 상경 평양 | 남고려 `SKR` | 45 |
| `STATE_TTX_NAMGYEONG` | 9001 | 남경 | 남고려 `SKR` | 82 |
| `STATE_TTX_SEOBUKGYE` | 9002 | 서북계 | 남고려 `SKR` | 86 |
| `STATE_TTX_SAKBANGGYE` | 9003 | 삭방계 | 남고려 `SKR` | 55 |
| `STATE_TTX_CHAEKSEONGJU` | 9004 | 책성주 | 북고려 `NKR` | 51 |
| `STATE_TTX_GWANNAE` | 9005 | 관내도 | 남고려 `SKR` | 102 |
| `STATE_TTX_MYEONGJU` | 9006 | 명주도 | 남고려 `SKR` | 76 |
| `STATE_TTX_HANSAN` | 9007 | 한산도 | 남고려 `SKR` | 132 |
| `STATE_TTX_HAEYANG` | 9008 | 해양도 | 남고려 `SKR` | 287 |
| `STATE_TTX_SANNAM` | 9009 | 산남도 | 남고려 `SKR` | 142 |
| `STATE_TTX_JEJU` | 9010 | 남해도호부 | 남고려 `SKR` | 43 |

`STATE_TTX_CHAEKSEONGJU`만 한반도 내 북고려 소유 주로 두었다. 이는 사용자의 설정상 책성주가 북고려의 전진 거점/북방계 영토라는 점을 반영한 것이다.

## 중요한 구현 결정

### `STATE_TTX_*` 접두어 사용

처음에는 기존 바닐라 주 키를 재사용할 수도 있었지만, 이 모드는 장기적으로 토탈 컨버전에 가깝기 때문에 새 키를 사용하는 편이 낫다고 판단했다.

새 주 키를 쓰면 다음 장점이 있다.

- 바닐라 5주 체계와 새 11주 체계를 명확히 분리할 수 있다.
- 나중에 중국/만주/일본까지 주 경계를 갈아엎을 때 ID와 키 관리가 쉬워진다.
- 기존 주 키의 의미가 달라지는 혼란을 줄인다.

단점도 있다.

- 바닐라 이벤트, 저널, 회사, 인물 템플릿 등이 옛 주 키를 참조할 수 있으므로 호환 패치가 필요하다.

그래서 이번 구현에서는 옛 키를 새 대표 주로 치환한 최소 호환 파일을 추가했다.

### 헥스 오타 보정

사용자 설계표의 `7BEA93`은 바닐라 한반도 프로빈스에 존재하지 않았다. 실제 바닐라 프로빈스 집합에는 `7BEA9E`가 있으므로 `x7BEA9E`로 보정했다.

이 프로빈스는 `STATE_TTX_PYONGYANG`의 단독 프로빈스로 사용한다.

### 농지 수치

농지 총합은 사용자의 설계표를 그대로 유지했다.

- 총 `arable_land`: 1101
- 참고용으로, 바닐라 한반도 5주 총합은 405였고, 참고 모드의 한반도 9주 총합은 685였다.

따라서 현재 한반도 농지 총량은 의도적으로 강한 편이다. 밸런스 조정 단계에서 고려가 너무 강해지면 `STATE_TTX_HAEYANG`, `STATE_TTX_SANNAM`, `STATE_TTX_HANSAN`부터 낮추는 것이 좋다.

### 전략지역과 지리지역

새 전략지역 `region_korea`를 추가했다.

`geographic_region_korea`도 기존 바닐라 5주가 아니라 새 11주를 참조하도록 교체했다. 일본의 한국 관련 저널이나 “한반도 전체” 조건문이 새 주를 인식하게 하기 위해 필요하다.

`geographic_region_east_asia`에는 `sr:region_korea`를 추가했다.

## 주요 수정 파일

### 주 경계

- `map_data/state_regions/11_east_asia.txt`

바닐라 `11_east_asia.txt`를 모드에 복사한 뒤, 기존 한반도 5개 주 정의를 새 11개 주 정의로 교체했다.

### 전략지역/지리지역

- `common/strategic_regions/east_asia_strategic_regions.txt`
- `common/geographic_regions/04_geographic_regions_asia.txt`

`region_korea`를 신설하고 한반도 주들을 `region_northeast_asia`에서 분리했다.

### 시작 소유권

- `common/history/states/00_states.txt`

남고려는 책성주를 제외한 한반도 주를 소유한다. 책성주는 북고려가 소유한다.

### 시작 건물/팝

- `common/history/buildings/11_east_asia.txt`
- `common/history/pops/11_east_asia.txt`

기존 한반도 5주 시작 건물과 팝을 새 11주로 분산했다.

시작 팝 총합은 기존 한반도 총합과 거의 동일하게 유지했다.

- 기존 한반도 팝 총합: 16,202,232명
- 새 한반도 팝 총합: 16,202,210명

22명 차이는 분배 과정의 반올림/정수 조정 때문이다.

### 로컬라이징

- `localization/korean/map/ttx_korea_states_l_korean.yml`
- `localization/english/map/ttx_korea_states_l_english.yml`

새 주명, 허브명, `region_korea`, `geographic_region_korea` 로컬라이징을 추가했다.

일본식 동적 주명 호환용 키도 최소한으로 추가했다.

### 바닐라 참조 호환 패치

새 `STATE_TTX_*` 키를 쓰면 바닐라 한국 관련 파일들이 옛 `STATE_SEOUL` 등을 찾을 수 있다. 이를 막기 위해 다음 파일들을 바닐라에서 복사한 뒤, 옛 한반도 주 키를 새 대표 주 키로 치환했다.

- `common/country_definitions/00_countries.txt`
- `common/journal_entries/07_korea_colonization.txt`
- `events/japan_events/ep2_korea_colonization.txt`
- `events/meiji_restoration.txt`
- `events/soi_events/00_ep1_korea_events.txt`
- `common/laws/00_colonial_affairs.txt`
- `common/company_types/00_companies_soi.txt`
- `common/company_types/00_companies_ep2.txt`
- `common/character_templates/country_kor.txt`
- `common/scripted_effects/00_dynamic_state_names_asia.txt`

이 호환 패치는 “완성된 고유 컨텐츠”가 아니라, 새 주 키 때문에 바닐라 컨텐츠가 깨지는 것을 막는 임시 안전장치다. 나중에 일본의 한반도 식민 저널, 한국 회사, 한국 인물 템플릿을 `태평천하` 세계관에 맞게 다시 쓰면 이 파일들은 재검토해야 한다.

## 검증 기록

정적 검증 결과:

- 새 한반도 주 11개 정의 확인
- 주 ID `9000~9010` 중복 없음
- 한반도 프로빈스 63개 사용
- 한반도 프로빈스 중복 없음
- `x7BEA93` 오타 없음
- 모드 내부에서 옛 한반도 주 키 참조 없음
- 주요 수정 파일 중괄호 균형 통과
- 시작 건물 블록의 building/production method 이름 존재 확인

아직 하지 않은 것:

- 실제 게임 실행 검증
- 맵 에디터/인게임에서 허브 위치 시각 검증
- 항구 허브가 실제 해안에 자연스럽게 뜨는지 검증
- 바닐라 한국 관련 저널이 새 11주 구조에서 의도대로 작동하는지 플레이 검증

## 나중에 수정할 때 주의할 점

1. `STATE_TTX_*` 키를 쓰므로 새 컨텐츠에서는 옛 `STATE_SEOUL`, `STATE_BUSAN`, `STATE_YANGHO`, `STATE_SARIWON`, `STATE_PYONGYANG`를 다시 쓰지 않는 것이 좋다.
2. 한반도 지리 조건은 가능하면 `geographic_region_korea`를 사용한다.
3. 책성주는 북고려 소유라는 예외가 있으므로 “남고려가 한반도 전체를 소유” 같은 조건을 만들 때 주의해야 한다.
4. 포트 허브는 아직 시각 검증 전이다. 특히 `STATE_TTX_MYEONGJU`, `STATE_TTX_SEOBUKGYE`, `STATE_TTX_GWANNAE`는 실제 맵에서 항구 위치가 이상하면 조정해야 한다.
5. 현재 농지 총합은 강하게 잡혀 있다. 밸런스가 과하면 남부 3주부터 조정한다.
6. 바닐라 호환 패치로 복사한 파일들은 나중에 DLC/게임 버전이 바뀌면 구버전 복사본이 될 수 있다. 업데이트 후에는 바닐라 변경분과 다시 비교해야 한다.
7. Victoria 3 로컬라이징 `.yml` 파일은 UTF-8 with BOM으로 저장해야 한다. BOM 없이 저장하면 인게임에서 `STATE_TTX_*` 같은 코드명이 그대로 표시될 수 있다.
