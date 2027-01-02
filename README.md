# Startellers SVG 자산

Startellers 웹과 어드민에서 사용하는 브랜드 로고, 서비스 아이콘, 타로 도안을 모았습니다.

| 경로 | 내용 | 공개 조건 |
| --- | --- | --- |
| `logos/` | Startellers 웹·어드민 심볼과 워드마크 | [사용 이력 기록용. 별도 사용 허락 없음](logos/NOTICE.md) |
| `icons/` | 서비스 아이콘 39종 | [보유한 권리의 범위에서 CC BY-SA 4.0](icons/LICENSE) |
| `tarot/` | 라이트·다크 테마별 정방향 78종, 역방향 78종, 공통 뒷면 1종 | [보유한 권리의 범위에서 CC BY-SA 4.0](tarot/LICENSE) |
| [`tarot/tarot-v2/`](tarot/tarot-v2/) | 다크·라이트·흑백 테마별 정방향 78종, 역방향 78종, 뒷면 1종 | [보유한 권리의 범위에서 CC BY-SA 4.0](tarot/LICENSE) |
| [`tarot/tarot-v3/`](tarot/tarot-v3/) | 라이트/다크 테마별 정방향 78종, 역방향 78종, 뒷면 1종 | [보유한 권리의 범위에서 CC BY-SA 4.0](tarot/LICENSE) |

## 출처와 적용 범위

- 웹·어드민 심볼은 각 앱의 `public/favicon.svg`에서 복사했습니다. [로고 사용 이력](logos/USAGE_HISTORY.md)에서 소스와 운영 반영 기록을 확인할 수 있습니다.
- Manrope 기반 워드마크는 Startellers 저장소의 `data/`에서 가져왔습니다. [심볼 결합형](logos/startellers-wordmark.svg)과 [글자 단독형](logos/startellers-wordmark-text.svg)은 각각 [흑백판과 반전판](logos/black-and-white/)을 제공합니다. 워드마크 바깥 배경은 투명합니다.
- 아이콘은 웹·어드민의 SVG 컴포넌트에서 내보냈습니다. 점성술 전통별 표장은 서비스 아이콘에 포함했습니다.
- 타로는 `packages/tarot-renderer`로 렌더링했습니다. 정방향은 카드 ID로, 역방향은 같은 ID 뒤에 `-reversed.svg`를 붙여 찾을 수 있습니다. 라이트 테마 앞면은 앤티크 브론즈 바깥선과 브론즈빛 회갈색 테두리 띠를 적용했습니다.
- 최초 내보내기의 서비스 코드 기준은 `eaeeffb`입니다. `b860901` 기준으로 오브와 타로 배열 아이콘 8종을 추가하고, 정의(08)·힘(11) 카드 도안을 갱신했습니다. 기존 코인 아이콘은 이전 공개 자산으로 보존합니다. 공개 일자는 실제 GitHub 릴리스에서 기록합니다.
- 서비스 코드 `5e63c7c`의 타로 메뉴 아이콘을 `icons/tarot-icon.svg`에 반영했습니다.
- [로고 흑백판](logos/black-and-white/) 2종은 검정과 흰색만 사용한 단색 도안입니다. 기본 파일은 흰 바탕에 검은 도안이며, `-inverted.svg` 파일은 검은 바탕에 흰 도안입니다. 로고 폴더의 공개 조건이 적용됩니다.
- 타로 v2는 Startellers 소스 `95e46d2`의 카드 프레임과 뒷면을 사용합니다. `black-and-white/`는 라이트판 도형과 배치를 바탕으로 흰 바탕과 검은 선을 적용하고 그라데이션과 질감을 제거한 버전입니다.
- 타로 v3의 중앙 도상은 서비스 저장소의 `docs/design/pages/tarot_card.fig`에 저장된 전체 덱 라이트/다크 시안에서 벡터로 추출했습니다. 세계 카드는 추가 고정궁 마크를 제거한 최종 시안을 사용합니다.
- v3의 프레임, 공통 마법진, 카드명과 역방향 표기에는 v2 SVG를 사용했습니다. 역방향은 같은 v3 중앙 도상에 v2의 회전과 위치 규칙을 적용했고, `card-back.svg`는 테마별 v2 파일을 그대로 복사했습니다. 라이트와 다크 각각 157개이며 흑백판은 v2에 있습니다. v3는 서비스 미배포 자산입니다.

## 라이선스 안내

Startellers가 이용을 허락할 수 있는 권리의 범위에서 `icons/`와 `tarot/`의 SVG에 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)을 적용합니다. 공유할 때는 Startellers와 원본 저장소, 라이선스를 표시해 주세요. 변경한 경우 변경 사실을 표시하고, 수정본을 공유할 때는 동일조건을 적용해 주세요.

`logos/`는 Startellers의 브랜드 사용 이력을 기록하기 위한 폴더입니다. 이 공개는 로고 복제·변형·브랜드 사용에 관한 별도 허락을 부여하지 않습니다. CC BY-SA 4.0의 적용 경로는 위 표에 명시되어 있습니다.
