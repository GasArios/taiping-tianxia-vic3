# 0.1B 바닐라 지도 프로토타입

## 목적

0.1B의 목표는 실제 게임 지도에서 `태평천하`의 핵심 국가들이 눈에 보이게 등장하도록 만드는 것이다.
이번 단계는 최종 판도 구현이 아니라, 바닐라 주 단위로 플레이 가능한 시각 프로토타입을 만드는 단계다.

## 구현 범위

### 고려 `SKR`

기존 한반도 소유권은 바닐라 고려를 유지했다.
추가로 만주 3개 주를 고려에 배정했다.

- `STATE_TTX_GUNGNAE`
- `STATE_TTX_JEONGSEO`
- `STATE_TTX_BUYEO`
- `STATE_TTX_HEUKSU`
- `STATE_NORTHERN_MANCHURIA`

### 북연 `BEI`

북연은 바닐라 `BEI` 태그를 재사용한다.
이번 단계에서는 화북 북부와 요동의 임시 주체로 배치했다.

- `STATE_BEIJING`
- `STATE_TTX_LIAOXI`
- `STATE_TTX_GUANDONG`
- `STATE_TTX_LIAODONG`

### 동진 `JIN`

동진은 신규 `JIN` 태그를 사용한다.
난징 산업권과 화남 해양권을 한 덩어리로 볼 수 있게 임시 배치했다.

- `STATE_NANJING`
- `STATE_SUZHOU`
- `STATE_JIANGSU`
- `STATE_ZHEJIANG`
- `STATE_FUJIAN`
- `STATE_GUANGDONG`
- `STATE_SHAOZHOU`
- `STATE_GUANGXI`
- `STATE_JIANGXI`
- `STATE_HUNAN`

`STATE_GUANGDONG`의 포르투갈 조차지 `POR` 블록은 보존했다.

### 로마 `BYZ`

로마는 바닐라 `BYZ` 태그를 재사용한다.
0.1B에서는 지중해 제국 전체를 구현하지 않고, 지도에서 로마가 확인되는 발판만 배치했다.

- `STATE_LAZIO`
- `STATE_EASTERN_THRACE`

로마의 본격적인 지중해 판도, 종속국, 보호국 구조는 0.1C 이후에 다룬다.

## 변경 파일

바닐라 파일을 복사한 뒤, 대상 주 블록 안에서만 소유국과 지역 주체를 패치했다.

- `common/history/states/00_states.txt`
- `common/history/buildings/11_east_asia.txt`
- `common/history/buildings/01_south_europe.txt`
- `common/history/pops/11_east_asia.txt`
- `common/history/pops/14_siberia.txt`
- `common/history/pops/01_south_europe.txt`

`.metadata/metadata.json`에는 `common/history/states` replace path를 추가했다.
`buildings`와 `pops`는 전체 폴더를 replace하지 않고, 같은 경로의 파일 오버레이로만 처리한다.
전체 폴더를 replace하면 아직 복사하지 않은 다른 지역의 바닐라 경제/POP 초기화가 빠질 수 있기 때문이다.

## 의도적으로 남긴 한계

- 중국 주 세분화는 아직 하지 않았다.
- 화북 10개국은 아직 구현하지 않았다.
- 일본 식민지, 천축, 신대륙, 동남아, 동유럽 판도는 아직 바닐라에 가깝다.
- 로마는 아직 진짜 제국 판도가 아니라 시각 확인용 발판이다.
- 외교, 종속국, 전쟁 목표, AI 전략은 아직 연결하지 않았다.

## 다음 단계 후보

1. 0.1C: 로마 직할지와 주요 종속국을 바닐라 주 기준으로 임시 구현한다.
2. 0.1D: 일본, 동진, 고려, 북연, 로마의 시작 외교 관계와 라이벌 구도를 잡는다.
3. 0.1E: 고려/로마 시작 디버프와 첫 저널을 지도 프로토타입 위에 얹는다.
4. 0.2A: 화북 분열을 바닐라 주 기준으로 먼저 실험한다.
5. 0.2B 이후: 중국/만주/한반도 세분화 지도 모드와의 병합 가능성을 검토한다.
