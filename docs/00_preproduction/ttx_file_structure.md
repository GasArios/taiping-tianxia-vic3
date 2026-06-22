# 태평천하 파일 구조

이 문서는 Victoria 3 모드 **태평천하 太平天下**의 초기 작업 구조를 고정하기 위한 0.0 사전정리 문서다.

## 기본 원칙

- 게임이 정상적으로 읽을 수 있도록 바닐라 Victoria 3 폴더명을 따른다.
- 태평천하 전용 파일은 `ttx_` 접두사를 붙인다.
- 실제 게임 데이터는 바닐라 호환 경로에만 둔다.
- 참고 자료, 설계 문서, 보조 스크립트는 `docs`, `tools`, `scripts`에 둔다.
- v0.1에서는 전체 지도 교체를 피하고, 국가/역사/저널/모디파이어/외교부터 구현한다.
- v0.2 이후 지도 작업은 `map_data`, `gfx/map`, `history/states`, `history/pops`, `history/buildings`, `strategic_regions`, 로컬라이징을 함께 수정한다.

## 최상위 폴더

| 폴더 | 용도 |
| --- | --- |
| `.metadata` | 모드 메타데이터. 추후 버전, 지원 게임 버전, 의존성, replace path를 정리한다. |
| `common` | 국가, 디시전, 저널, 모디파이어, AI, 세력 블록, 주 특성 등 핵심 스크립트 데이터. |
| `events` | 저널, 위기, 개혁, 지역 사건 이벤트. |
| `localization` | 한국어 우선 로컬라이징. 영어는 이후 대응. |
| `map_data` | state region 및 향후 지도 교체 작업. v0.1에서는 가능하면 비워둔다. |
| `gfx` | 국기, 문장, 이벤트 이미지, 저널 이미지, 지도 로케이터, 아이콘. |
| `gui` | 커스텀 UI가 필요할 때만 사용. 초기 버전에서는 피한다. |
| `content_source` | 런처/콘텐츠 소스 메타데이터가 필요할 때 사용. |
| `music` | 선택 음악 콘텐츠. v0.1 우선순위는 낮다. |
| `docs` | 설계, 구현 노트, 밸런스 표, 지도 노트. 게임은 읽지 않는다. |
| `scripts` | 검증/생성용 로컬 보조 스크립트. 게임은 읽지 않는다. |
| `tools` | 외부 작업 파일, 유틸리티, 참고 산출물. 게임은 읽지 않는다. |

## v0.1 핵심 경로

| 폴더 | 첫 파일 후보 |
| --- | --- |
| `common/country_definitions` | `ttx_countries.txt` |
| `common/flag_definitions` | `ttx_flags.txt` |
| `common/dynamic_country_names` | `ttx_dynamic_country_names.txt` |
| `common/dynamic_country_map_colors` | `ttx_map_colors.txt` |
| `common/history/countries` | `ttx_countries.txt` |
| `common/history/states` | `ttx_states.txt` |
| `common/history/pops` | `ttx_pops_east_asia.txt`, `ttx_pops_roman_world.txt` |
| `common/history/buildings` | `ttx_buildings_east_asia.txt`, `ttx_buildings_roman_world.txt` |
| `common/history/diplomacy` | `ttx_diplomacy.txt` |
| `common/history/military_formations` | `ttx_military_formations.txt` |
| `common/history/military_deployments` | `ttx_military_deployments.txt` |
| `common/history/power_blocs` | `ttx_power_blocs.txt` |
| `common/static_modifiers` | `ttx_static_modifiers.txt` |
| `common/journal_entries` | `ttx_journal_entries_korea.txt`, `ttx_journal_entries_rome.txt` |
| `common/decisions` | `ttx_decisions_korea.txt`, `ttx_decisions_rome.txt` |
| `common/scripted_triggers` | `ttx_scripted_triggers.txt` |
| `common/scripted_effects` | `ttx_scripted_effects.txt` |
| `common/script_values` | `ttx_script_values.txt` |
| `events` | `ttx_korea_events.txt`, `ttx_rome_events.txt`, `ttx_world_events.txt` |
| `localization/korean` | `ttx_l_korean.yml`, 필요하면 주제별 분리 |
| `localization/english` | `ttx_l_english.yml`, 이후 번역 대응 |

## v0.2 이후 지도 경로

| 폴더 | 용도 |
| --- | --- |
| `map_data/state_regions` | 주 정의. 만주/한반도/중국 세분화 시 필수. |
| `gfx/map/map_object_data` | 도시, 농장, 광산, 벌목, 항구 로케이터. |
| `gfx/map/spline_network` | 지도 수정 후 도로/철도 스플라인이 필요할 때 사용. |
| `common/strategic_regions` | state 분할 후 전략 지역 재배치. |
| `common/state_traits` | 한국, 만주, 중국, 로마권 지역 특성. |
| `common/geographic_regions` | 화북, 화남, 요동, 말라카 등 커스텀 지역 판정. |

## 파일명 규칙

안정적인 `ttx_` 접두사를 사용한다.

- `ttx_countries.txt`
- `ttx_states.txt`
- `ttx_pops_east_asia.txt`
- `ttx_buildings_east_asia.txt`
- `ttx_journal_entries_korea.txt`
- `ttx_decisions_korea.txt`
- `ttx_korea_events.txt`
- `ttx_l_korean.yml`

## 초기 태그 규칙

| 기획상 국가 | 초기 추천 태그 |
| --- | --- |
| 남고려 | `SKR` |
| 북고려 | `NKR` |
| 일본 | `JAP` |
| 북연 | `BEI` 또는 충돌 검토 후 커스텀 태그 |
| 동진 | `JIN` 사용 가능 여부 확인 후 결정 |
| 로마 | `BYZ` 임시 사용 또는 커스텀 태그 검토 |

## Replace Path 방침

정확히 어떤 파일을 대체할지 확정되기 전까지는 `.metadata`에 `replace_paths`를 넣지 않는다.

향후 후보:

- `common/history/states`
- `common/history/pops`
- `common/history/buildings`
- `common/history/diplomacy`
- `common/history/countries`
- `map_data/state_regions`
- `common/strategic_regions`

v0.1에서는 가능한 한 좁은 파일 단위 추가/오버라이드를 우선하고, 전체 폴더 교체는 지도 작업이 시작되는 v0.2 이후로 미룬다.
