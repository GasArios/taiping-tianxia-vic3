# 남고려 외부 영토 1차 구현 노트

작성일: 2026-06-21

이 문서는 `태평천하` 모드에서 남고려 `SKR`의 외부 영토와 종속권을 1차로 배치한 작업 기록이다.

## 구현 요약

1차 구현에서는 대만 `STATE_FORMOSA`를 동진 `JIN` 소유에서 남고려 `SKR` 소유로 변경했다.

알래스카/러시아 아메리카 컴퍼니 `ALK`는 한때 남고려 `SKR`의 종속 회사로 전환하는 실험을 진행했으나, 시작 시점 크래시를 유발할 수 있어 2026-06-22 안정화 패치에서 바닐라식 `RUS -> ALK` 관계로 되돌렸다.

## 수정 내용

### 대만 소유권

- `common/history/states/00_states.txt`
  - `STATE_FORMOSA`의 시작 소유국을 `c:JIN`에서 `c:SKR`로 변경했다.

- `common/history/pops/11_east_asia.txt`
  - `STATE_FORMOSA`의 `region_state:JIN`을 `region_state:SKR`로 변경했다.
  - 팝 문화/종교 구성은 변경하지 않았다.

- `common/history/buildings/11_east_asia.txt`
  - `STATE_FORMOSA`의 건물 region state를 `SKR`로 변경했다.
  - 어업, 차 플랜테이션, 바나나 플랜테이션, 항구의 시작 소유권을 `c:SKR`로 변경했다.

### 러시아 아메리카 컴퍼니

- `common/history/diplomacy/00_subject_relationships.txt`
  - 2026-06-22 안정화 패치에서 `RUS`의 `ALK` chartered company 관계를 복구했다.
  - 2026-06-22 안정화 패치에서 `SKR`의 `ALK` chartered company 관계를 제거했다.

주의: `ALK`를 직접 남고려계 신부여로 바꾸는 방식은 회사 소유국/종속국 히스토리 처리 순서와 충돌할 수 있다. 이후 신부여를 구현할 때는 `ALK`를 재활용하지 말고 새 태그, 예: `NBY`, 를 만들어 알래스카 소유권, 팝, 건물, 외교 관계를 한꺼번에 승계시키는 방식이 안전하다.

### 2026-06-22 안정화 롤백

크래시 로그에서 다음 문제가 확인되어 신부여 1차 실험을 되돌렸다.

- `common/history/countries/zz_ttx_new_buyeo_company.txt`의 `add_owned_country = c:ALK`가 `Invalid Country in scope`를 발생시켰다.
- 바닐라 북미 팝/건물 히스토리가 `c:ALK`를 찾지 못해 `Failed to scope to country by tag 'ALK'` 오류를 냈다.
- 남고려의 `신부여 순양전대`는 `region_pacific_coast`에 남고려 해군 HQ가 없어 생성에 실패했다.

따라서 안정화 패치에서는 다음을 적용했다.

- `zz_ttx_new_buyeo_company.txt` 삭제
- `ALK` 동적 국명은 러시아 아메리카 컴퍼니 계열로 복구
- `RUS -> ALK` chartered company 관계 복구
- `SKR -> ALK` chartered company 관계 제거
- `신부여 순양전대` 시작 편성 보류

## 함께 수정한 수도 문제

인게임에서 남고려의 수도 주가 `남경`으로 뜨던 문제는 `common/country_definitions/00_countries.txt` 안의 `SKR` 블록이 아직 옛 정의를 들고 있었기 때문이다.

이번 작업에서 `SKR`의 수도를 `STATE_TTX_PYONGYANG`으로 수정하고, 태평천하용 국가 정의와 맞춰 다음 항목도 정리했다.

- `country_type = recognized`
- `tier = empire`
- `cultures = { korean manchu }`
- 태평천하용 국가 색상

장기적으로는 `00_countries.txt` 전체 복사본을 계속 들고 가는 방식이 업데이트 충돌을 만들 수 있다. 다만 현재는 새 한반도 주 키와 바닐라 호환 패치를 위해 복사본을 쓰고 있으므로, 이 파일의 `SKR` 블록이 `ttx_countries.txt` 쪽 SKR 설정과 어긋나지 않게 유지해야 한다.

## 검증 기록

정적 검증 결과:

- `STATE_FORMOSA` 시작 소유권이 `c:SKR`로 변경됨을 확인했다.
- `STATE_FORMOSA` 팝 블록이 `region_state:SKR`로 변경됨을 확인했다.
- `STATE_FORMOSA` 건물 블록과 시작 건물 소유권이 `SKR`로 변경됨을 확인했다.
- 2026-06-22 안정화 패치 후 `ALK`의 종속 관계는 `RUS` 아래로 되돌렸고, `SKR`의 `ALK` 종속 관계는 제거했다.
- 변경한 5개 파일의 중괄호 개수 균형을 확인했다.

아직 하지 않은 것:

- 실제 인게임에서 대만이 남고려 소유로 뜨는지 확인
- 신부여를 새 태그 `NBY`로 만들지 여부 결정
- `NBY`를 만들 경우 알래스카 팝/건물/주 소유권/외교 관계를 함께 이관
- 대만의 문화, 홈랜드, 건물 규모가 남고려 해외 영토 설정에 맞는지 밸런스 검토
