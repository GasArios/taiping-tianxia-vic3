# 0.1C 주 ID 기반 임시 판도 1차

## 목적

인게임 디버그 모드에서 확인한 주 ID 목록을 바탕으로 남고려권, 북고려권, 동진권, 일본권의 임시 판도를 넓힌다.
이번 단계는 프로빈스 단위 정밀 국경이 아니라 바닐라 주 단위의 1차 가시화 작업이다.

## 태그 방침

- `SKR`: 남고려 직할
- `NKR`: 북고려 직할
- `MGL`: 몽골국, 북고려 종속국
- `KAZ`: 가자흐 속령, 북고려 종속국
- `KOK`: 돌궐국, 북고려 종속국
- `KHI`: 히바, 북고려 종속국
- `KWS`: 북고려령 극서, 북고려 종속국, 신규 임시 태그
- `JIN`: 동진
- `JAP`: 일본 직할
- `PHI`: 일본령 필리핀, 일본 식민지
- `BIC`: 일본령 천축, 일본 회사령

## 중복 처리

입력 목록에는 중복 ID와 소유권 충돌 ID가 일부 있었다.
이번 패스에서는 종속국으로 따로 지정된 지역을 북고려 직할보다 우선했다.

- `448 STATE_AKMOLINSK`: 북고려 직할 입력과 가자흐 속령 입력이 겹쳐 `KAZ`로 배정
- `441 STATE_URALSK`: 가자흐 속령 입력과 북고려령 극서 입력이 겹쳐 `KAZ`로 배정
- `583`, `567`, `445`, `439`: 같은 목록 안의 반복 입력은 중복 제거
- `500 STATE_JIANGSU`: 동진 목록에서 제거로 지정되어 `CHI`로 되돌림
- `STATE_SAKHALIN`: 에조치 제거를 위해 기존 `EZO` 소유분만 `JAP`로 이전

## 주요 배치

### 북고려 직할

- `STATE_AMUR`
- `STATE_OKHOTSK`
- `STATE_TRANS_BAIKAL`
- `STATE_BURYATIA`
- `STATE_IRKUTSK`
- `STATE_YAKUTSK`
- `STATE_KOLYMA`
- `STATE_KAMCHATKA`
- `STATE_CHUKOTKA`
- `STATE_UPPER_YENISEYSK`
- `STATE_KRASNOYARSK`
- `STATE_TOMSK`
- `STATE_OB`
- `STATE_SURGUT`
- `STATE_TOBOLSK`
- `STATE_URAL`
- `STATE_CHELYABINSK`

### 북고려 종속국

- `MGL`: `STATE_ALTAI`, `STATE_TUVA`, `STATE_ULIASTAI`, `STATE_URGA`, `STATE_HINGGAN`
- `KAZ`: `STATE_SEMIRECHE`, `STATE_AKMOLINSK`, `STATE_SYRDARYA`, `STATE_AKTOBE`, `STATE_URALSK`
- `KOK`: `STATE_FERGANA`, `STATE_KIRGHIZIA`, `STATE_JETISY`
- `KHI`: `STATE_KHIVA`, `STATE_TURKMENIA`, `STATE_MERZ`
- `KWS`: `STATE_UFA`, `STATE_PERM`, `STATE_GALICH`, `STATE_NENETSIA`, `STATE_VYATKA`, `STATE_KAZAN`, `STATE_SAMARA`, `STATE_ASTRAKHAN`, `STATE_TARTARIA`, `STATE_CHUVASHIA`, `STATE_NIZHNY_NOVGOROD`

### 동진

- `STATE_SOUTHERN_ANHUI`
- `STATE_FORMOSA`

`STATE_JIANGSU`는 이번 입력의 제거 지시에 따라 동진에서 빼고 `CHI`로 되돌렸다.

### 일본권

- `JAP`: `STATE_HOKKAIDO`
- `PHI`: `STATE_LUZON`, `STATE_VISAYAS`, `STATE_MINDANAO`
- `BIC`: `STATE_EAST_BENGAL`, `STATE_ARAKAN`, `STATE_MANDALAY`, `STATE_ASSAM`, `STATE_WEST_BENGAL`, `STATE_BIHAR`, `STATE_ORISSA`

## 구현 파일

- `common/history/states/00_states.txt`
- `common/history/buildings/09_central_asia.txt`
- `common/history/buildings/10_india.txt`
- `common/history/buildings/11_east_asia.txt`
- `common/history/buildings/12_indonesia.txt`
- `common/history/buildings/14_siberia.txt`
- `common/history/buildings/15_russia.txt`
- `common/history/pops/09_central_asia.txt`
- `common/history/pops/10_india.txt`
- `common/history/pops/11_east_asia.txt`
- `common/history/pops/12_indonesia.txt`
- `common/history/pops/14_siberia.txt`
- `common/history/pops/15_russia.txt`
- `common/history/diplomacy/00_subject_relationships.txt`

## 다음 확인 포인트

- 실제 게임에서 새 종속국들이 시작 화면과 외교창에 정상 표시되는지 확인한다.
- `STATE_URALSK`, `STATE_AKMOLINSK`, `STATE_JIANGSU`, `STATE_SAKHALIN`은 사용자가 지도 확인 후 재조정할 가능성이 높다.
- 일본령 천축은 현재 `BIC` 태그를 임시 재사용하므로, 향후 전용 태그와 식민지 구조를 만들 수 있다.
