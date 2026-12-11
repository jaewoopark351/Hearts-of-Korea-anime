# Hearts of Korea 하츠 오브 코리아 Anime

Hearts of Iron IV의 **하츠 오브 코리아**에 애니메이션풍 초상과 삽화, 한국군 음성을 더하는 서브모드입니다. 본체의 중점, 이벤트, 결정과 게임 규칙 위에 시청각 자산을 적용합니다.

## 포함 자산

초기 저장소 `81b5b22` 기준으로 DDS 188개와 WAV 20개를 포함합니다.

| 자산 | 저장소 경로 |
| --- | --- |
| 한국·일본 인물 초상 | `gfx/leaders/KOR/`, `gfx/leaders/JAP/` |
| 이벤트·뉴스 그림 | `gfx/event_pictures/` |
| 중점·국민정신·결정 아이콘 | `gfx/interface/goals/`, `gfx/interface/ideas/`, `gfx/interface/decisions/` |
| 한국군 유닛 음성 | `sound/kor/` |
| 한국군 보병 3D 외형 | `gfx/models/units/`, `gfx/entities/` |

## 설치와 호환성

1. 플레이할 하츠 오브 코리아 본체를 준비합니다. 이 저장소에서 대조한 본체는 `하츠 오브 코리아 Hearts of Korea[1.19 호환](씹덕 모드 제작자 개정)`이며 `Korean Language`를 의존성으로 선언합니다.
2. 로컬 개발본을 쓸 때는 Paradox Launcher에 이 저장소 폴더를 가리키는 모드 항목을 등록합니다. 본체와 **Hearts of Korea 하츠 오브 코리아 anime**를 같은 플레이세트에 넣고, 자산 교체를 확인할 때 본체 뒤에 서브모드를 배치합니다.
3. 적용 여부는 사용 중인 게임 버전과 본체 조합에서 초상·아이콘·음성을 직접 확인합니다. 로컬 소스 대조와 별개로 런처 로드 순서 및 실제 표시·재생 검증이 남아 있습니다.

현재 [서브모드 descriptor](descriptor.mod)는 HOI4 `1.12.*`를 선언하고, 본체 descriptor는 `1.19.*`를 선언합니다. 서브모드에는 기존 Hearts of Korea 이름, `Gookppong Generals`, 1.19 계승판, Road to 56 호환판 이름이 의존성으로 함께 기록되어 있습니다. 각 조합의 호환성은 미검증입니다.

서브모드의 `replace_path` 여섯 경로 중 중점·국민정신·결정·이벤트 그림 폴더에는 현재 본체에만 있는 파일이 있습니다. 해당 경로의 표시 누락 여부도 호환성 확인 항목입니다.

## 출처와 크레딧

- **하츠 오브 코리아 원작과 기여자** — 원작 Workshop `2898629778`. 현재 서브모드가 대조하는 본체는 계승판 `3793992662`입니다.
- **Hearts of Korea 하츠 오브 코리아 Anime** — 이 저장소의 [descriptor](descriptor.mod)에 기록된 Workshop ID는 `2905927886`입니다.
- **Anime History** — Workshop `1862018480`. 시각 스타일과 모드 구조를 살펴본 참고 프로젝트입니다. 현재 서브모드의 개별 그림·음성에 대한 원출처와 재배포 조건은 별도 확인이 필요합니다.

### 다즐링 한국 보병 모델

2026-11-13에 한국 보병 외형을 [TRY RE HQ ANIME MOD 1.0](https://steamcommunity.com/sharedfiles/filedetails/?id=1171917559)의 다즐링으로 교체했습니다. 캐릭터는 《걸즈 앤 판처》의 다즐링이며, HOI4 모델 포팅은 [Milek의 3d Anime infantry model](https://steamcommunity.com/sharedfiles/filedetails/?id=2393210146)에서 왔습니다. 이 서브모드의 재배포 허가는 미확인입니다.

Workshop 설치본 `gfx/models/units`의 `ENG_infantry.mesh`와 메시가 참조하는 색상·노멀·광택 DDS 31개를 [다즐링 자산 폴더](gfx/models/units/darjeeling/)에 원본 바이트 그대로 복사했습니다. [모델 정의](gfx/entities/kor_infantry_trinity.gfx)에서 한국 보병의 소총·기관단총 메시가 이 파일을 사용합니다. 적용 대상은 `KOR_infantry_entity`, `KOR_infantry_2_entity`, `KOR_infantry_3_entity`입니다. 포병에 동반되는 보병도 첫 번째 엔티티를 사용합니다.

본체 보병과 뼈 33개의 이름·순서·부모 관계 및 장비 부착 뼈가 일치합니다. Blender에서 기존 소총·기관단총 이동과 공격 클립을 확인했습니다. 게임 내 표시와 총기 부착 위치는 미검증입니다.

### 이전 각청 시안

2026-11-13에 [Anime Units-Chinese](https://steamcommunity.com/sharedfiles/filedetails/?id=2604675336)의 각청 모델을 시안으로 사용했습니다. 원본은 HoYoverse, HOI4 모델 포팅은 Milek238, Workshop 모드 제작자는 Bitter Tenderness입니다. OpenAI ImageGen으로 의상과 머리 텍스처를 다시 그렸고 메시에서 앞머리와 눈 주변을 조정했습니다. Blender에서 대기 자세와 소총 이동·사격을 확인했습니다. 다즐링으로 전환하면서 시안을 외부 작업 백업에 보관했습니다.

### 본체 메시 기반 트리니티 시안

2026-11-13에 본체 `065b555`의 `KOR_infantry.mesh`를 바탕으로 남색 주름치마와 양갈래 장발을 Blender에서 모델링했습니다. [Anime Units-Chinese](https://steamcommunity.com/sharedfiles/filedetails/?id=2604675336)의 각청을 외형 참고로 사용했습니다. `KOR_infantry_diffuse.dds`는 본체의 색상 텍스처를 OpenAI ImageGen으로 다시 그리고, 기존 256×256 비압축 BGRA32 형식과 알파를 보존해 변환했습니다.

`KOR_infantry_trinity.mesh`는 본체의 뼈대와 충돌 형상을 사용했습니다. 이 시안의 메시와 텍스처는 다즐링 적용 후 저장소 밖 작업 백업으로 옮겼습니다. 기병·자전거·차량 탑승 모델은 본체의 기존 메시를 사용합니다.

Blender에서 내보낸 메시를 다시 열고 원본 뼈 33개와 기존 대기·이동·돌격·소총 사격·앉아 쏘기·기관단총 사격 애니메이션의 대표 프레임을 확인했습니다. 실제 게임 표시는 미검증입니다.

2026-11-11에 교체한 뉴스 삽화는 《블루 아카이브》 캐릭터와 본체의 사건 설명을 바탕으로 OpenAI ImageGen에서 생성했습니다. 그림은 가로 구도에 맞춰 잘라낸 뒤 397×153 DDS로 변환했습니다.

| 뉴스 | 그림과 연결 | 장면 |
| --- | --- | --- |
| 도쿄 함락 (`newsk.5`) | [newsk_event_010.dds](gfx/event_pictures/newsk_event_010.dds) · `GFX_newsk_event_010` | 고쿄 돌다리 앞에서 가면을 벗고 태극기를 든 와카모 |
| 신징 함락 (`newsk.18`) | [newsk_event_011.dds](gfx/event_pictures/newsk_event_011.dds) · `GFX_newsk_event_011` | 중국풍 건물 위로 보이는 기존 삽화의 헬리콥터와 흰 로봇 |
| 난징 함락 (`newsk.23`) | [newsk_event_002.dds](gfx/event_pictures/newsk_event_002.dds) · `GFX_newsk_event_002` | 새벽의 중산문 앞 히나와 아코 |
| 베이핑 함락 (`newsk.22`) | [newsk_event_018.dds](gfx/event_pictures/newsk_event_018.dds) · `GFX_newsk_event_018` | 천안문 앞 유우카와 노아, 여성 의장대 |

난징 삽화의 아코는 2026-11-11에 [《블루 아카이브 The Animation》 공식 아코 설정화](https://sh-anime.shochiku.co.jp/bluearchive-anime/character/amau-ako/)의 얼굴, 머리 장식과 헤일로를 참고해 ImageGen으로 다시 그렸습니다. 설정화는 제작 참고 자료로 사용했습니다.

도쿄는 [와카모 공식 소개](https://x.com/Blue_ArchiveJP/status/1484752717839237121)와 [일본 궁내청 고쿄 안내](https://sankan.kunaicho.go.jp/english/guide/koukyo.html)를 참고했습니다. 후속 편집에서는 [NEONMAX의 와카모 피규어 사진](https://www.neonmax.net/wakamo)과 [행정안전부 태극기 도안](https://www.mois.go.kr/frt/sub/a06/b08/nationalIcon_2_2/screen.do)을 참고해 얼굴과 깃발을 그렸습니다.

신징은 사용자가 첨부한 기존 서브모드 삽화를 바탕으로, ImageGen에서 중국풍 건물을 그려 배경 건물 영역에 적용했습니다. 기존 그림의 개별 원출처는 미확인입니다.

삽화는 기존 경로를 사용합니다. 도쿄와 신징은 본체와 같은 비압축 32비트 DDS입니다. 네 삽화의 이벤트 연결과 DDS 형식을 확인했습니다. 게임 버전 `1.19.4.2.2da5`에서 신징의 표시를 확인했으며, 도쿄·베이핑·난징의 게임 내 표시는 미검증입니다.

### 대선·쇼와 데모크라시·비전 1950·대한제국 사건 삽화

2026-11-12에 OpenAI ImageGen으로 투표 삽화 두 장을 다시 그렸고, 기존 서브모드의 해안·야경·광장 구도를 바탕으로 세 장을 편집했습니다. 기존 삽화의 개별 원출처는 미확인입니다.

| 사건 | 그림과 연결 | 장면 |
| --- | --- | --- |
| 1946년 제9대 대통령 선거 (`kor_events.71`) | [report_event_K004.dds](gfx/event_pictures/report_event_K004.dds) · `GFX_report_event_K004` | 여운형(모자를 벗은 노도카), 이강(드레스 하루카), 윤보선(사오리)의 후보 안내지 |
| 쇼와 데모크라시 (`newsj.3`) | [newsj_event_003.dds](gfx/event_pictures/newsj_event_003.dds) · `GFX_newsj_event_003` | 카호·미모리·나구사·카에데의 투표판 |
| 비전 1950 해군 완성 (`newsk.12`) | [newsk_event_008.dds](gfx/event_pictures/newsk_event_008.dds) · `GFX_newsk_event_008` | 기존 해안도로 앞의 함대와 갑판 위 오디세이아 학생들 |
| 명동성당 즉위식 (`newsk.17`) | [newsk_event_015.dds](gfx/event_pictures/newsk_event_015.dds) · `GFX_newsk_event_015` | 기존 야경을 바탕으로 그린 마코토와 만마전 일행의 행렬 |
| 은장도의 밤 (`newsk.26`) | [newsk_event_017.dds](gfx/event_pictures/newsk_event_017.dds) · `GFX_newsk_event_017` | 기존 광장을 밤으로 바꾸고 게헨나와 트리니티 모브들의 충돌을 그림. 후속 편집에서 양측 모브의 눈을 앞머리와 그림자로 가림 |

대선 삽화는 서브모드의 노도카·하루카·사오리 초상에 맞췄습니다. 쇼와 삽화는 [카호](https://x.com/Blue_ArchiveJP/status/1643886488676077568), [미모리](https://x.com/Blue_ArchiveJP/status/1490521019236626435), [나구사](https://x.com/Blue_ArchiveJP/status/1924314158402830736), [카에데](https://x.com/Blue_ArchiveJP/status/1517337541346619394)의 공식 소개를 참고했습니다. 비전 1950은 서브모드에서 그린 미나토 초상, 명동성당은 이은 초상과 기존 경복궁 즉위식 삽화의 만마전 일행을 참고했습니다.

대선은 210×176 투명 외곽을 유지한 비압축 BGRA32 DDS, 나머지는 397×153 비압축 BGRA32 DDS입니다. 본체 스프라이트의 경로, DDS 규격과 표시 크기 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 지도자 중점 아이콘

2026-11-12에 기존 방패의 형태와 색을 참고해 중점 아이콘 네 장을 OpenAI ImageGen으로 다시 그렸습니다. 캐릭터의 머리, 복장, 장식은 《블루 아카이브》 일본 공식 소개 그림을 참고했습니다. 이전 아이콘의 개별 제작 출처는 미확인입니다.

| 중점 | 캐릭터 참고 자료 | 아이콘 |
| --- | --- | --- |
| 여운형 주석 (`KOR_yeo_woon_hyung_as_the_leader`) | [노도카 공식 소개](https://x.com/Blue_ArchiveJP/status/1386530752360173571) | [focus_kor_korea_yeo_woon_hyung_as_the_leader.dds](gfx/interface/goals/focus_kor_korea_yeo_woon_hyung_as_the_leader.dds) |
| 박헌영 주석 (`KOR_park_heon_young_as_the_leader`) | [토모에 공식 소개](https://x.com/Blue_ArchiveJP/status/1463704456760299520) | [focus_kor_korea_park_heon_young_as_the_leader.dds](gfx/interface/goals/focus_kor_korea_park_heon_young_as_the_leader.dds) |
| 김구 대통령 (`KOR_president_kim_gu`) | [나기사 공식 소개](https://x.com/Blue_ArchiveJP/status/1627503590750433283) | [focus_kor_president_kim_gu.dds](gfx/interface/goals/focus_kor_president_kim_gu.dds) |
| 이승만 재선 (`KOR_syngman_rhee_reelected`) | [미카 공식 소개](https://x.com/Blue_ArchiveJP/status/1398851690242088960) | [focus_kor_syngman_rhee_reelected.dds](gfx/interface/goals/focus_kor_syngman_rhee_reelected.dds) |

후속 편집에서 노도카와 토모에의 모자를 벗기고 가려졌던 머리 부분을 다시 그렸습니다.
토모에는 사용자가 첨부한 그림을 참고해 머리와 어깨의 비율, 고개 각도와 웃는 표정을 다시 그렸습니다. 첨부 그림의 개별 제작 출처는 미확인입니다.

본체와 같은 100×88 비압축 32비트 DDS로 변환해 테두리의 반투명 픽셀을 보존했습니다. 각 중점의 기본 그림과 광택 마스크가 같은 DDS를 참조하는 것을 확인했고, 최종 파일을 원본 크기로 열어 확인했습니다. 게임 내 표시는 미검증입니다.

### 대한제국 분기 중점 아이콘

2026-11-12에 본체와 서브모드의 기존 문장을 참고해 세 장을 OpenAI ImageGen으로 다시 그렸습니다. 화해 아이콘은 왼쪽부터 린·나기사·노도카를 배치했습니다. 린의 복장과 얼굴은 [공식 소개](https://x.com/Blue_ArchiveJP/status/1356074850909999105)를 참고했고, 나기사와 노도카는 위에 기록한 공식 소개 그림을 참고했습니다. 계연수 중점 두 장의 첫 제작에는 [유우카 공식 소개](https://x.com/Blue_ArchiveJP/status/1353175798992179200)와 [교체 전 계연수 초상](https://github.com/jaewoopark351/Hearts-of-Korea-anime/blob/237728a5b45ee3e2942aa027019b60e4d8b9362d/gfx/leaders/KOR/Portrait_KOR_Yeonsu_Gye.dds)을 참고했습니다. 기존 수녀 차림 그림의 개별 제작 출처는 미확인입니다.

| 중점 | 아이콘 | 장면 |
| --- | --- | --- |
| 공화주의자들과의 화해 (`KOR_nomination_prime_minister`) | [focus_kor_nomination_prime_minister.dds](gfx/interface/goals/focus_kor_nomination_prime_minister.dds) | 파란 원형 문장 속 안창호(린), 김구(나기사), 여운형(노도카) |
| 제국섭정 계연수 (`KOR_imperial_regent_gyeyeonsu`) | [focus_kor_imperial_regent_gyeyeonsu.dds](gfx/interface/goals/focus_kor_imperial_regent_gyeyeonsu.dds) | 열린 월계관 속 시스터후드 복장의 사쿠라코 |
| 계연수 축출 (`KOR_oppose_gyeyeonsu`) | [focus_kor_oppose_gyeyeonsu.dds](gfx/interface/goals/focus_kor_oppose_gyeyeonsu.dds) | 보라색 문장과 교차한 칼 장식 위로 보이는 사쿠라코 |

유우카가 들어갔던 축출 아이콘은 당시 후속 편집에서 베일 바깥으로 나온 옆머리를 정리했습니다. 두 계연수 중점의 인물은 이후 OpenAI ImageGen으로 다시 그려, 아래 계연수 대형 초상과 같은 시스터후드 복장의 사쿠라코로 교체했습니다.

세 장 모두 100×88 비압축 32비트 DDS이며, 본체의 기존 경로를 사용합니다. 기본 그림과 광택 마스크의 연결 및 실제 크기의 DDS 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 왕의 귀환 중점과 인물 초상

2026-11-12에 《블루 아카이브》의 캐릭터 디자인을 참고해 OpenAI ImageGen으로 다시 그렸습니다. 왕의 귀환은 기존 중점의 왕관과 월계 장식을 참고했습니다. 기존 자산의 개별 제작 출처는 미확인입니다.

| 대상 | 캐릭터 | 교체 파일 | 캐릭터 참고 자료 |
| --- | --- | --- | --- |
| 왕의 귀환 (`KOR_return_of_the_king`) | 하누마 마코토 | [중점](gfx/interface/goals/focus_kor_return_of_the_king.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1749280823805870118) |
| 이강 (`KOR_Gang_Lee`) | 이구사 하루카(드레스) | [대형](gfx/leaders/KOR/Portrait_KOR_Gang_Lee.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/2058397620327129204) |
| 유일한 (`KOR_Ilhan_Yu`) | 우시오 노아 | [소형](gfx/interface/ideas/idea_KOR_Ilhan_Yu.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1573507606278459392) |
| 손원일 (`KOR_Wonil_Son`) | 미소노 미카(수영복) | [대형](gfx/leaders/KOR/Portrait_KOR_Wonil_Son.dds) · [소형](gfx/interface/ideas/idea_KOR_wonil_son.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1949318904779878694) |
| 이규갑 (`KOR_Gyugap_Lee`) | 오디세이아 미나토 | [대형](gfx/leaders/KOR/Portrait_KOR_Gyugap_Lee.dds) · [소형](gfx/interface/ideas/idea_KOR_Gyugap_Lee.dds) | [게임 스프라이트](https://www.reddit.com/r/BlueArchive/comments/1vytq4a/jp_spoiler_all_new_character_sprites_in_the/) |
| 권기옥 (`KOR_Giok_Gwon`) | 와일드헌트 에리 | [대형](gfx/leaders/KOR/Portrait_KOR_Giok_Gwon.dds) · [소형](gfx/interface/ideas/idea_KOR_Giok_Gwon.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1957291422039916600) |
| 안창남 (`KOR_Changnam_Ahn`) | 와일드헌트 미요 | [소형](gfx/interface/ideas/idea_KOR_changnam_ahn.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1969597863455048085) |
| 김정렬 (`KOR_Jeongryeol_Kim`) | 케이 | [소형](gfx/interface/ideas/idea_KOR_Jeongryeol_Kim.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/2015621284898775451) |
| 최성학 (`KOR_Seonghak_Choi`) | 나나미 | [대형](gfx/leaders/KOR/Portrait_KOR_Seonghak_Choi.dds) · [소형](gfx/interface/ideas/idea_KOR_Seonghak_Choi.dds) | [게임 스크린샷](https://pomzero.hatenablog.com/entry/2026/09/01/205518) |
| 최용덕 (`KOR_Yongdeuck_Choi`) | 와일드헌트 미리아(기숙사 감독) | [소형](gfx/interface/ideas/idea_KOR_Yongdeok_Choi.dds) | [게임 스크린샷](https://pomzero.hatenablog.com/entry/2025/08/23/200211) |

본체 `cdc022e`에 연결된 기존 경로를 사용합니다. 중점은 100×88, 대형 초상은 156×210, 소형 초상은 65×67 비압축 32비트 DDS입니다. 소형은 기존 종이와 그림자, 투명 여백을 보존하고 인물 영역을 교체했습니다. 본체의 연결, DDS 헤더와 알파, 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 이은 초상

2026-11-12에 [하누마 마코토 공식 소개](https://x.com/Blue_ArchiveJP/status/1749280823805870118)와 서브모드의 기존 초상을 참고해 OpenAI ImageGen으로 다시 그렸습니다. 후속 요청에 따라 황제와 장군의 대형 초상은 첨부된 금장 모자와 예복 차림의 마코토 그림으로 통일했습니다. 이전 초상의 개별 제작 출처는 미확인입니다.

| 화면 | 스프라이트 | 파일 |
| --- | --- | --- |
| 황제 대형과 시민 영향력 창 | `GFX_Portrait_KOR_Eun_Lee` | [Portrait_KOR_Eun_Lee.dds](gfx/leaders/KOR/Portrait_KOR_Eun_Lee.dds) |
| 장군 대형 | `GFX_Portrait_KOR_Eun_Lee_general` | [Portrait_KOR_Eun_Lee_general.dds](gfx/leaders/KOR/Portrait_KOR_Eun_Lee_general.dds) |
| 장군 소형 | `GFX_Portrait_KOR_Eun_Lee_general_small` | [idea_KOR_Eun_Lee_general.dds](gfx/interface/ideas/idea_KOR_Eun_Lee_general.dds) |

본체 `cdc022e`의 이은(`KOR_Eun_Lee`) 연결과 같은 경로를 사용합니다. 대형 두 장은 156×210, 소형은 65×67 비압축 32비트 DDS입니다. 장군 소형은 모자를 벗은 마코토 그림을 사용하며 원본의 종이, 그림자, 알파를 보존했습니다. 두 대형 DDS의 파일 해시와 실제 크기의 미리보기를 대조했습니다. 게임 내 표시는 미검증입니다.

### 계연수·염동진·박승직 초상

2026-11-12에 세 초상을 OpenAI ImageGen으로 다시 그렸습니다. 사쿠라코는 시스터후드 기본 복장, 토키는 SMILE BASE CAFE의 공식 협업 「Autumn Code」 가을 사복을 참고했습니다. 히로미는 와일드헌트 사감대 복장의 게임 스크린샷을 참고했습니다. 이전 초상의 개별 제작 출처는 미확인입니다.

| 인물 | 캐릭터 | 교체 파일 | 디자인 참고 |
| --- | --- | --- | --- |
| 계연수 (`KOR_Yeonsu_Gye`) | 우타즈미 사쿠라코 | [대형](gfx/leaders/KOR/Portrait_KOR_Yeonsu_Gye.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1622792666521157637) |
| 염동진 (`KOR_Dongjin_Yeom`) | 아스마 토키(사복) | [소형](gfx/interface/ideas/idea_KOR_Dongjin_Yeom.dds) | [공식 협업](https://smilebase.co.jp/10210/) |
| 박승직 (`KOR_Seungjik_Park`) | 와일드헌트 히로미 | [소형](gfx/interface/ideas/idea_KOR_Seungjik_Park.dds) | [게임 스크린샷](https://pomzero.hatenablog.com/entry/2025/08/23/200211) |

본체 `cdc022e`에 연결된 기존 경로를 사용합니다. 계연수 대형은 156×210, 염동진과 박승직 소형은 65×67 비압축 32비트 DDS입니다. 계연수 대형은 시민 영향력 창에서 공유하며, 염동진과 박승직 소형은 정치고문 화면에서 사용합니다. 소형의 종이, 그림자, 투명 영역을 보존했습니다. 스프라이트 연결, DDS 형식과 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 한국 신규 모집 과학자와 김두봉 초상

2026-11-12에 《블루 아카이브》의 캐릭터 자료를 참고해 OpenAI ImageGen으로 아홉 장을 그렸습니다. 과학자 초상은 본체 작업 트리 `cdc022e`에서 추가된 한국 전용 남녀 슬롯과 스프라이트에 같은 상대 경로로 연결합니다. 남성 슬롯에도 요청된 블루 아카이브 캐릭터 그림을 사용하므로 모집 인물의 이름과 성별은 본체 목록의 구분을 따릅니다.

| 대상 | 캐릭터 | 교체 파일 | 디자인 참고 |
| --- | --- | --- | --- |
| female_01 | 아즈마 미라이 | [대형](gfx/leaders/scientists/HOK_KOR/portrait_HOK_KOR_scientist_female_01.dds) | [게임 스프라이트](https://bluearchive.wikiru.jp/?%E3%83%9F%E3%83%A9%E3%82%A4) |
| female_02 | 시라이시 우타하 | [대형](gfx/leaders/scientists/HOK_KOR/portrait_HOK_KOR_scientist_female_02.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1352450997054914560) |
| female_03 | 네코즈카 히비키 | [대형](gfx/leaders/scientists/HOK_KOR/portrait_HOK_KOR_scientist_female_03.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1352813334752497671) |
| female_04 | 토요미 코토리(안경 벗음) | [대형](gfx/leaders/scientists/HOK_KOR/portrait_HOK_KOR_scientist_female_04.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1352088620920832001) · [안경을 벗은 얼굴](https://x.com/Blue_ArchiveJP/status/1698531591793090648) |
| male_01 | 쿠로사키 코유키 | [대형](gfx/leaders/scientists/HOK_KOR/portrait_HOK_KOR_scientist_male_01.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1632214513197137920) |
| male_02 | 코세키 우이 | [대형](gfx/leaders/scientists/HOK_KOR/portrait_HOK_KOR_scientist_male_02.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1495231862805262341) |
| male_03 | 엔도 시미코 | [대형](gfx/leaders/scientists/HOK_KOR/portrait_HOK_KOR_scientist_male_03.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1347377530701967361) |
| male_04 | 아라마키 야쿠모 | [대형](gfx/leaders/scientists/HOK_KOR/portrait_HOK_KOR_scientist_male_04.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1989891753294664178) |
| 김두봉 (`KOR_Dubong_Kim`) | 미요시 타카네 | [소형](gfx/interface/ideas/idea_KOR_Dubong_Kim.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1989543975699845158) |

후속 편집에서는 기존 투명 초상화 뒤에 OpenAI ImageGen으로 그린 학교별 배경을 합성했습니다. 미라이는 밀레니엄 유사과학부 연구실, 우타하·히비키·코토리는 밀레니엄 엔지니어부 작업실, 코유키는 밀레니엄 세미나실을 사용합니다. 우이·시미코는 트리니티 고서관, 야쿠모는 레드윈터 출판부 편집실을 사용합니다.

과학자 8장은 156×210, 김두봉은 65×67 비압축 BGRA32 DDS입니다. 과학자 초상은 기존 인물의 위치와 불투명 영역의 색을 유지하고 반투명 윤곽을 배경에 합성했습니다. 김두봉 소형의 종이와 그림자, 알파는 기존 서브모드 자산에서 보존했습니다. 같은 상대 경로의 본체 연결과 최종 DDS 형식을 확인했습니다. 과학자 초상은 원본 크기와 명단의 약 0.4배 표시 크기로 확인했습니다. 애니 초상의 게임 내 표시는 미검증입니다.

### 한국 신규 모집 첩보원과 윤봉길 초상

2026-11-12에 《블루 아카이브》 공식 캐릭터 자료를 참고해 OpenAI ImageGen으로 아홉 장을 그렸습니다. 신규 모집 첩보원 여덟 명은 본체 작업본의 검은 중절모·코트·정장과 불투명 회색 배경을 참고해 드라마 《도깨비》의 저승사자 복장을 입혔습니다. 윤봉길의 메구 초상에도 저승사자 복장과 검은 중절모를 적용했습니다. 고글을 빼고, 고개를 숙인 무표정에 메구 기준 오른쪽 눈을 앞머리로 가렸습니다. 포니테일은 모자 챙 아래 목덜미 쪽으로 내렸습니다. [《도깨비》 공식 인물 소개](https://tvn.cjenm.com/ko/dokebi/character/)

| 대상 | 캐릭터 | 교체 파일 | 디자인 참고 |
| --- | --- | --- | --- |
| female_01 | 니키 안나 | [portrait_HOK_KOR_operative_female_01.dds](gfx/leaders/operatives/HOK_KOR/portrait_HOK_KOR_operative_female_01.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/2101507177118892342) |
| female_02 | 이치노세 아스나 | [portrait_HOK_KOR_operative_female_02.dds](gfx/leaders/operatives/HOK_KOR/portrait_HOK_KOR_operative_female_02.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1881914740307558717) |
| female_03 | 쿠다 이즈나 | [portrait_HOK_KOR_operative_female_03.dds](gfx/leaders/operatives/HOK_KOR/portrait_HOK_KOR_operative_female_03.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1362990372146700292) |
| female_04 | 나카츠카사 키리노 | [portrait_HOK_KOR_operative_female_04.dds](gfx/leaders/operatives/HOK_KOR/portrait_HOK_KOR_operative_female_04.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1805118746912260126) |
| male_01 | 카스미자와 미유 | [portrait_HOK_KOR_operative_male_01.dds](gfx/leaders/operatives/HOK_KOR/portrait_HOK_KOR_operative_male_01.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1510814671909298176) |
| male_02 | 무로카사 아카네(안경 벗음) | [portrait_HOK_KOR_operative_male_02.dds](gfx/leaders/operatives/HOK_KOR/portrait_HOK_KOR_operative_male_02.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/2038089449905729923) |
| male_03 | 시라스 아즈사 | [portrait_HOK_KOR_operative_male_03.dds](gfx/leaders/operatives/HOK_KOR/portrait_HOK_KOR_operative_male_03.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1395953346301763588) |
| male_04 | 사유리 | [portrait_HOK_KOR_operative_male_04.dds](gfx/leaders/operatives/HOK_KOR/portrait_HOK_KOR_operative_male_04.dds) | [오디세이아 공식 소개 영상](https://www.youtube.com/watch?v=hTpD_SHfCGY) |
| 윤봉길 (`KOR_bonggil_yoon`) | 시모쿠라 메구 | [portrait_KOR_operative_Bonggil_Yoon.dds](gfx/leaders/KOR/portrait_KOR_operative_Bonggil_Yoon.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1619168626946510848) |

신규 모집 초상은 본체 `f1282d7` 기반 작업 트리의 한국 전용 남녀 슬롯과 스프라이트를 같은 상대 경로로 사용합니다. 모집 이름과 성별은 본체 슬롯을 따릅니다. 윤봉길은 고정 첩보원용 `GFX_portrait_bonggil_yoon`에 연결됩니다. 아홉 장 모두 156×210 불투명 BGRA32 DDS입니다. 파일 연결과 규격, 원본 및 모집 목록 크기 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 한국 신규 육군 장군·사단장 초상 8번

2026-11-13에 한국 육군의 무작위 초상 8번을 시이나 츠무기로 교체했습니다. OpenAI ImageGen으로 와일드헌트 교복, 머리띠, 헤일로를 참고해 대형을 그렸습니다. [《블루 아카이브》 공식 소개 이미지](https://blue-utils.me/static/img/intro/JP/ja/tsumugi.jpg) · [공식 모집 공지](https://bluearchive.jp/news/newsJump/696)

본체 `065b555`의 `GFX_Portrait_Korea_Generic_land_8`과 `GFX_Portrait_Korea_Generic_land_8_small`이 참조하는 기존 파일을 교체했습니다. 대형은 기존 156×210 BGRA32 DDS와 알파를 유지했습니다. 소형은 같은 그림을 기존 사진 영역에 넣고 종이·그림자·투명 외곽을 보존해 본체와 같은 65×67 BGRA32 DDS로 저장했습니다. 두 파일의 연결, DDS 규격과 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다. [대형](gfx/leaders/KOR/Portrait_KOR_Generic_land_8.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_land_8.dds)

같은 날 새 첨부 그림을 바탕으로 크림색 식물 문양 헤일로, 청색 눈과 모자·가슴의 방패 문양을 살려 OpenAI ImageGen에서 1086×1448 원본을 다시 그렸습니다. 새 첨부 그림의 제작자와 배포 허용 범위는 미확인입니다. 기존 대형·소형 경로에 적용하고 DDS 규격과 알파, 소형 종이 틀과 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 한국 육군·해군 무작위 초상

2026-11-13에 아래 네 초상을 OpenAI ImageGen으로 새로 그렸습니다. 무츠키·나츠·미모리는 공식 복장을 참고했고, 주리는 처음에 짙은 보라색 드레스로 그렸고, 후속 요청에서 사용자가 첨부한 그림을 참고해 흰 새틴 드레스와 검은 목 리본, 별자리 헤일로, 야간 연회장 배경을 살린 상반신 초상으로 다시 그렸습니다. 이후 사용자가 첨부한 확대 구도를 참고해 얼굴과 뿔이 화면을 더 채우도록 대형을 다시 그렸으며, 소형에서도 눈이 보이도록 인물 위치를 조정했습니다. 첨부 그림의 개별 제작 출처는 미확인입니다. 이전 초상과 소형 종이의 개별 제작 출처는 미확인입니다.

| 슬롯 | 캐릭터 | 교체 파일 | 디자인 참고 |
| --- | --- | --- | --- |
| 육군 2 | 아사기 무츠키(드레스) | [대형](gfx/leaders/KOR/Portrait_KOR_Generic_land_2.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_land_2.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/2058382817441235322) |
| 육군 3 (이전) | 우시마키 주리(드레스) | [대형](gfx/leaders/KOR/Portrait_KOR_Generic_land_3.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_land_3.dds) | [기본 복장 공식 소개 이미지](https://blue-utils.me/static/img/intro/GL/en/juri.jpg) · 사용자 첨부 흰 드레스 그림 |
| 육군 9 (이전) | 유토리 나츠(밴드) | [대형](gfx/leaders/KOR/Portrait_KOR_Generic_land_9.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_land_9.dds) | [공식 소개](https://x.com/Blue_ArchiveJP/status/1929010072388251739) |
| 해군 3 | 미즈하 미모리(수영복) | [대형](gfx/leaders/KOR/Portrait_KOR_Generic_navy_3.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_navy_3.dds) | [공식 소개 이미지](https://blue-utils.me/static/img/intro/JP/ja/mimori_swimsuit.jpg) |

본체 `065b555`의 무작위 초상 목록과 스프라이트가 참조하는 기존 파일을 교체했습니다. 육군 2번의 대형·소형은 고정 장군 최용건(`KOR_Yonggeon_Choe`)도 공유합니다. 대형은 기존 156×210 BGRA32와 알파를 유지했고, 소형은 종이·그림자·투명 외곽을 보존해 본체와 같은 65×67 BGRA32로 저장했습니다. 스프라이트 연결, DDS 규격과 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

2026-11-13에 육군 7번에 사용자가 첨부한 그림을 적용한 뒤, 같은 그림을 참고해 OpenAI ImageGen으로 1086×1448 원본을 다시 그려 대형·소형에 적용했습니다. 첨부 그림의 제작 출처는 미확인입니다. 본체 `065b555`에서 무작위 육군 장군과 남일(`KOR_Il_Nam`)이 이 초상을 사용하며, 최덕신을 지도자로 생성하는 결정도 대형을 공유합니다. 대형은 기존 156×210 BGRA32의 알파를 유지했고, 소형은 얼굴을 확대해 기존 종이 틀에 합성한 뒤 65×67 BGRA32로 저장했습니다. 연결 경로와 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다. [대형](gfx/leaders/KOR/Portrait_KOR_Generic_land_7.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_land_7.dds)

2026-11-13에 사용자 첨부 그림의 제복과 트리니티 교표를 참고해 육군 6번 초상의 1086×1448 원본을 OpenAI ImageGen으로 새로 그렸습니다. 첨부 그림의 제작 출처는 미확인입니다. 본체 `065b555`의 무작위 육군 초상 목록에 연결된 대형과 대응 소형을 교체했습니다. 대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 얼굴을 확대하고 기존 종이 틀과 투명 외곽을 유지했습니다. 연결 경로와 실제 크기 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다. [대형](gfx/leaders/KOR/Portrait_KOR_Generic_land_6.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_land_6.dds)

### 육군 무작위 초상 3번·홍범도 초상

2026-11-13에 사용자가 첨부한 그림 두 장을 바탕으로 OpenAI ImageGen에서 1086×1448 초상 원본을 각각 다시 그렸습니다. 육군 무작위 초상 3번은 보라색 벚꽃 헤일로와 모자 챙을 잡는 자세를, 홍범도는 산호색 머리와 흰 리본, 금빛 고리 헤일로를 살렸습니다. 홍범도 그림은 세로 초상 규격에 맞게 배경을 양옆으로 넓혔습니다. 두 첨부 그림의 제작자와 배포 허용 범위는 미확인입니다.

| 대상 | 본체 연결 | 교체 파일 |
| --- | --- | --- |
| 육군 무작위 초상 3번 | `portraits/00_portraits_KOR.txt`와 `interface/random_portraits_HoK.gfx`의 `GFX_Portrait_Korea_Generic_land_3` 및 `GFX_Portrait_Korea_Generic_land_3_small` | [대형](gfx/leaders/KOR/Portrait_KOR_Generic_land_3.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_land_3.dds) |
| 홍범도 (`KOR_Beomdo_Hong`) | `common/characters/KOR.txt`와 `interface/characters_HoK.gfx`의 `GFX_Portrait_KOR_Beomdo_Hong` 및 `GFX_Portrait_KOR_Beomdo_Hong_small` | [대형](gfx/leaders/KOR/Portrait_KOR_Beomdo_Hong.dds) · [소형](gfx/interface/ideas/idea_KOR_Beomdo_Hong.dds) |

본체 `065b555`의 스프라이트 경로와 대형 156×210, 소형 65×67 비압축 BGRA32 DDS 규격을 대조했습니다. 소형은 얼굴 중심으로 잘라 기존 종이 틀에 합성했습니다. DDS 헤더와 알파, 소형의 사진 영역 바깥 픽셀을 보존했고 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

2026-11-14에 홍범도 대형 초상에서 얼굴이 더 크게 보이도록, 전날 제작 원본을 참고해 OpenAI ImageGen으로 다시 그린 1086×1448 얼굴 확대 그림을 대형·소형에 적용했습니다. 산호색 머리, 흰 리본, 금빛 고리 헤일로와 제복을 유지하고 머리와 어깨 중심의 구도로 당겼습니다. 사용자 첨부 원본의 제작자·배포 허용 범위는 이전 기록처럼 미확인입니다. 본체 `065b555`의 기존 스프라이트와 DDS 경로는 유지했습니다. 대형 156×210과 소형 65×67 비압축 BGRA32 DDS의 헤더·알파를 보존했고, 소형은 얼굴 중심으로 잘라 종이 틀·그림자와 사진 영역 바깥 픽셀을 유지했습니다. 실제 크기 미리보기와 정적 연결·형식 검증을 완료했으며 게임 내 표시는 미검증입니다.

같은 날 후속 요청에 따라 머리가 조금 작게 보이고 어깨와 주변 배경이 더 드러나도록 구도를 넓힌 1086×1448 그림을 홍범도 대형·소형에 적용했습니다. 직전 얼굴 확대 그림과 전날 제작 원본을 참고해 OpenAI ImageGen으로 다시 그렸으며, 소형은 새 그림의 얼굴을 중심으로 잘랐습니다. 본체 `065b555`의 기존 연결과 대형 156×210·소형 65×67 비압축 BGRA32 규격을 따랐습니다. 두 DDS의 헤더·알파와 소형 종이 틀·사진 영역 바깥 픽셀을 보존했고 실제 크기 미리보기와 정적 검증을 완료했습니다. 게임 내 표시는 미검증입니다.

### 육군 무작위 초상 9번·4번

2026-11-13에 사용자가 첨부한 그림을 바탕으로 OpenAI ImageGen에서 1086×1448 초상 원본 두 장을 다시 그렸습니다. 9번은 분홍색 포니테일, 고리 헤일로와 모자 챙을 잡는 자세를 살렸습니다. 4번은 한쪽 눈을 가린 앞머리, 벚꽃 헤일로와 머리 장식, 옷깃을 잡는 자세를 살렸습니다. 첨부 그림의 제작자와 배포 허용 범위는 미확인입니다.

| 대상 | 본체 스프라이트 | 교체 파일 |
| --- | --- | --- |
| 육군 무작위 초상 9번 | `GFX_Portrait_Korea_Generic_land_9` 및 `GFX_Portrait_Korea_Generic_land_9_small` | [대형](gfx/leaders/KOR/Portrait_KOR_Generic_land_9.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_land_9.dds) |
| 육군 무작위 초상 4번·류경수 (`KOR_Gyeongsu_Ryu`) | `GFX_Portrait_Korea_Generic_land_4` 및 `GFX_Portrait_Korea_Generic_land_4_small` | [대형](gfx/leaders/KOR/Portrait_KOR_Generic_land_4.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_land_4.dds) |

본체 `065b555`의 `portraits/00_portraits_KOR.txt`, `interface/random_portraits_HoK.gfx`, 류경수가 정의된 `common/characters/KOR.txt`를 대조했습니다. 대형은 156×210, 소형은 65×67 비압축 BGRA32 DDS입니다. 4번 소형은 기존 DXT1에서 본체의 BGRA32 규격으로 맞췄습니다. 소형은 얼굴 중심으로 잘라 종이 틀에 합성했습니다. 네 파일의 기존 알파와 소형 사진 영역 바깥 픽셀을 보존했고 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

같은 날 새 첨부 그림을 바탕으로 OpenAI ImageGen에서 9번과 4번의 1086×1448 원본을 각각 다시 그렸습니다. 9번은 모자·넥타이·완장에 금색 세 고리 문양을, 4번은 모자와 가슴 방패에 금색 `百鬼夜行` 글자를 넣었습니다. 새 첨부 그림의 제작자와 배포 허용 범위는 미확인입니다. 두 초상의 기존 대형·소형 경로에 적용했고 DDS 헤더와 알파, 소형의 종이 틀을 보존했습니다. 새 원본의 문양과 글자, 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 육군 무작위 초상 5번

2026-11-13에 사용자가 첨부한 그림을 바탕으로 OpenAI ImageGen에서 1086×1448 원본을 다시 그렸습니다. 금발 땋은 머리와 목에 건 헤드폰, 보라색 헤일로와 모자 챙을 잡는 자세를 살렸습니다. 첨부 그림의 제작자와 배포 허용 범위는 미확인입니다. [대형](gfx/leaders/KOR/Portrait_KOR_Generic_land_5.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_land_5.dds)

본체 `065b555`의 무작위 육군 초상에 `GFX_Portrait_Korea_Generic_land_5`가 연결됩니다. 군사 이론가 신태영(`KOR_Taeyeong_Shin`)도 `GFX_Portrait_Korea_Generic_land_5_small`을 사용합니다. 대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 얼굴 중심으로 잘라 종이 틀에 합성하고, DXT1에서 본체와 같은 BGRA32로 저장했습니다. 두 파일의 기존 알파와 소형 사진 영역 바깥 픽셀을 보존했고 연결과 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 해군 무작위 초상 2번

2026-11-13에 사용자가 첨부한 그림을 바탕으로 OpenAI ImageGen에서 1086×1448 원본을 다시 그렸습니다. 짙은 남색 머리, 연두색 눈, 꽃무늬 수영복과 여름 하늘을 살렸습니다. 후속 수정에서 스노하라 슌(수영복)의 공식 소개 이미지를 참고해 헤일로를 다시 그렸습니다. 청록색과 연보라색이 이어지는 네 꽃잎 윤곽과 안쪽 마름모를 살리고, 위쪽 꽃잎이 잘리지 않도록 구도를 맞췄습니다. 첨부 그림의 제작자와 배포 허용 범위는 미확인입니다. [대형](gfx/leaders/KOR/Portrait_KOR_Generic_navy_2.dds) · [소형](gfx/interface/ideas/idea_KOR_generic_navy_2.dds) · [스노하라 슌(수영복) 공식 소개](https://x.com/Blue_ArchiveJP/status/2068544525019357433)

본체 `065b555`의 무작위 해군 초상 목록은 `GFX_Portrait_Korea_Generic_navy_2`를 사용합니다. 대응 소형 `GFX_Portrait_Korea_Generic_navy_2_small`은 해군 이론가 박옥규(`KOR_Okgyu_Park`)와 정긍모(`KOR_Geungmo_Jeong`)의 정의에도 연결됩니다. 정긍모의 고문 역할은 본체에서 주석 처리돼 있습니다.

대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 얼굴을 중심으로 기존 종이 틀에 합성하고 DXT1에서 본체와 같은 BGRA32로 저장했습니다. 기존 알파와 사진 영역 바깥 픽셀을 보존했고 본체 연결과 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

같은 날 사용자가 첨부한 확대 구도를 바탕으로 OpenAI ImageGen에서 1086×1448 원본을 다시 그렸습니다. 대형은 얼굴이 더 크게 보이도록 배치하고 첨부와 같이 헤일로 윗부분을 화면 밖에 뒀습니다. 소형은 두 눈이 종이 틀에 가리지 않도록 얼굴 중심으로 잘랐습니다. 기존 DDS 규격과 알파, 소형 사진 영역 바깥 픽셀을 보존했습니다. 실제 크기의 미리보기를 확인했으며 게임 내 표시는 미검증입니다.

소형은 대형의 고해상도 원본을 참고해 OpenAI ImageGen에서 인물과 하늘을 한 장면으로 다시 그렸습니다. 두 눈과 귀가 보이도록 구도를 잡고, 기존 그림의 색이 남아 있던 가장자리까지 새 그림을 합성했습니다. 65×67 BGRA32 DDS의 알파와 종이 틀을 보존했으며 실제 크기의 전후 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 조선임시인민위원회 초상

2026-11-13에 기존 단체 초상의 인물을 OpenAI ImageGen으로 다시 그렸습니다. 노도카·토모에·체리노가 앞줄에 서고, 미노리·시구레·메루·모미지가 뒤에 섭니다. 마리나는 제외했습니다. 두 그림에 같은 인물을 배치하고 각 원본의 깃발 디자인과 배경을 살렸습니다. 기존 단체 그림의 개별 제작 출처는 미확인입니다. [노도카](https://blue-utils.me/static/img/intro/JP/ja/nodoka.jpg) · [토모에](https://blue-utils.me/static/img/intro/JP/ja/tomoe.jpg) · [체리노](https://blue-utils.me/static/img/intro/JP/ja/cherino.jpg) · [미노리](https://blue-utils.me/static/img/intro/JP/ja/minori.jpg) · [시구레](https://blue-utils.me/static/img/intro/JP/ja/shigure.jpg) · [메루](https://blue-utils.me/static/img/intro/JP/ja/meru.jpg) · [모미지](https://blue-utils.me/static/img/intro/JP/ja/momiji.jpg)

본체 `065b555`에서 일반 초상은 `GFX_Portrait_KOR_provisional_peoples_committee`를 통해 지도자 화면과 시민 영향력 창에 표시됩니다. `_anarchist`의 호출처와 두 초상의 소형 파일 연결은 확인되지 않았습니다. 두 대형 DDS의 기존 156×210 BGRA32 규격과 알파를 보존했고, 실제 크기에서 인물과 깃발을 확인했습니다. 게임 내 표시는 미검증입니다. [일반 초상](gfx/leaders/KOR/Portrait_KOR_provisional_peoples_committee.dds) · [무정부주의 초상](gfx/leaders/KOR/Portrait_KOR_provisional_peoples_committee_anarchist.dds)

### 일본 백귀야행 초상

2026-11-13에 일본 인물 여섯 명과 일본 민족해방위원회의 초상을 OpenAI ImageGen으로 그렸습니다. 《블루 아카이브》 일본 공식 소개 카드의 얼굴, 머리, 헤일로를 참고하고, 개인 초상에는 기존 육군·해군 역할에 맞춘 제복을 입혔습니다. 위원회는 원래 회의실과 일장기, 서류가 놓인 탁자 구도에 백귀야행 학생들을 배치했습니다. 소개 카드는 디자인 참고용이며 기존 개별 초상의 제작자는 미확인입니다. 무타구치 렌야와 후세 다쓰지는 교체 대상에서 제외했습니다.

| 대상 | 캐릭터 | 교체 파일 | 디자인 참고 |
| --- | --- | --- | --- |
| 기무라 마사토미 | 미즈하 미모리 | [대형](gfx/leaders/JAP/Portrait_Japan_Masatomi_Kimura.dds) · [소형](gfx/interface/ideas/idea_Japan_Masatomi_Kimura.dds) | [미모리](https://blue-utils.me/static/img/intro/JP/ja/mimori.jpg) |
| 요나이 미쓰마사 | 쿠와카미 카호 | [본체 대형](gfx/leaders/JAP/Portrait_Japan_Mitsumasa_Yonai.dds) · [본체 소형](gfx/interface/ideas/idea_Japan_Mitsumasa_Yonai.dds) · [바닐라 대형](gfx/leaders/JAP/portrait_JAP_mitsumasa_yonai.dds) · [군직 소형](gfx/interface/ideas/portrait_JAP_mitsumasa_yonai_military_small.dds) · [민간 소형](gfx/interface/ideas/portrait_JAP_mitsumasa_yonai_civilian_small.dds) · [수감 소형](gfx/interface/ideas/portrait_JAP_mitsumasa_yonai_civilian_imprisoned.dds) | [카호](https://blue-utils.me/static/img/intro/JP/ja/kaho.jpg) |
| 요시다 신 | 후와 렌게 | [대형](gfx/leaders/JAP/Portrait_Japan_Shin_Yoshida.dds) · [소형](gfx/interface/ideas/idea_Japan_Shin_Yoshida.dds) | [렌게](https://blue-utils.me/static/img/intro/JP/ja/renge.jpg) |
| 미야자키 시게사부로 | 키류 키쿄 | [대형](gfx/leaders/JAP/Portrait_Japan_Sigesaburo_miyazaki.dds) · [소형](gfx/interface/ideas/idea_Japan_Sigesaburo_miyazaki.dds) | [키쿄](https://blue-utils.me/static/img/intro/JP/ja/kikyou.jpg) |
| 구리바야시 다다미치 | 고료 나구사 | [대형](gfx/leaders/JAP/Portrait_Japan_Tadamichi_kuribayashi.dds) · [소형](gfx/interface/ideas/idea_Japan_Tadamichi_kuribayashi.dds) | [나구사](https://blue-utils.me/static/img/intro/JP/ja/nagusa.jpg) |
| 야마구치 다몬 | 아마치 니야 | [기존 대형](gfx/leaders/JAP/Portrait_Japan_Tamon_Yamaguchi.dds) · [바닐라 대형](gfx/leaders/JAP/portrait_JAP_tamon_yamaguchi.dds) · [소형](gfx/interface/ideas/portrait_JAP_tamon_yamaguchi_small.dds) | [니야](https://blue-utils.me/static/img/intro/JP/ja/niya.jpg) |
| 일본 민족해방위원회 | 백귀야행 단체 | [대형](gfx/leaders/JAP/portrait_Japan_jnlc.dds) | 위 개인 소개 카드와 [카에데](https://blue-utils.me/static/img/intro/JP/ja/kaede.jpg) · [치세](https://blue-utils.me/static/img/intro/JP/ja/chise.jpg) · [유카리](https://blue-utils.me/static/img/intro/JP/ja/yukari.jpg) · [시즈코](https://blue-utils.me/static/img/intro/JP/ja/shizuko.jpg) |

본체 `065b555`의 일본 민주 분기 캐릭터와 `interface/characters_HoK.gfx`를 기준으로 대조했습니다. 위원회에는 대형만 연결됩니다. 야마구치의 기존 대형과 요나이의 본체 해군용 스프라이트에는 현재 호출이 확인되지 않았습니다. 두 인물은 바닐라 `common/characters/JAP.txt`가 가리키는 대형·소형에도 같은 그림을 넣었습니다. 요나이 수감 소형은 본체 `common/decisions/JAP.txt`의 호출과 No Compromise, No Surrender의 스프라이트를 따릅니다.

대형 156×210, 소형 65×67 BGRA32 DDS의 헤더와 알파를 유지했습니다. 소형은 사진 영역에만 같은 그림을 합성해 종이·그림자·투명 외곽과 수감 철창을 보존했습니다. 경로, DDS 규격과 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 이범석 초상

2026-11-13에 사용자가 첨부한 쿠로다테 하루나 그림을 이범석(`KOR_Beomseok_Lee`)의 초상으로 적용한 뒤, 같은 그림을 참고해 OpenAI ImageGen으로 1086×1448 원본을 다시 그려 대형·소형에 적용했습니다. 첨부 그림의 제작 출처는 미확인입니다. 본체 `065b555`에서 민간 지도자와 육군 지휘관이 같은 대형을 사용하고, 육군 지휘관에는 소형도 연결됩니다. [대형](gfx/leaders/KOR/Portrait_KOR_Beomseok_Lee.dds) · [소형](gfx/interface/ideas/idea_KOR_beomseok_lee.dds)

대형은 상반신 구도를 156×210 BGRA32 DDS로 맞췄습니다. 소형은 얼굴을 더 크게 잘라 기존 종이 틀에 합성하고, 본체와 같은 65×67 BGRA32 DDS로 저장했습니다. 기존 소형의 사진 영역 바깥 픽셀과 알파를 보존했습니다. 연결 경로, DDS 규격과 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 김책 전용 초상

2026-11-13에 사용자 첨부 그림을 김책 전용 초상으로 적용한 뒤, 같은 그림을 참고해 OpenAI ImageGen으로 1086×1448 원본을 다시 그려 대형·소형에 적용했습니다. 첨부 그림의 제작 출처는 미확인입니다. 대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 얼굴을 확대하고 기존 종이 틀과 알파를 유지했습니다. [대형](gfx/leaders/KOR/Portrait_KOR_Chaek_Kim.dds) · [소형](gfx/interface/ideas/idea_KOR_Chaek_Kim.dds)

본체 `065b555`에서 `KOR_Chaek_Kim`은 육군 공용 `GFX_Portrait_Korea_Generic_land_1`과 `GFX_Portrait_Korea_Generic_land_1_small`을 사용합니다. 공용 대형은 무작위 육군 초상 목록에도 있습니다. 위 전용 파일에는 현재 본체 호출이 확인되지 않았습니다. DDS 규격과 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 홍사익 초상

2026-11-13에 사용자가 첨부한 그림의 검은 드레스, 붉은 헤일로, 인사하는 자세를 참고해 OpenAI ImageGen으로 1086×1448 원본을 새로 그렸습니다. 첨부 그림의 제작 출처는 미확인입니다. 본체 `065b555`에서 육군 지휘관 홍사익(`KOR_Saik_Hong`)이 대형과 소형을 사용합니다. [대형](gfx/leaders/KOR/Portrait_KOR_Saik_Hong.dds) · [소형](gfx/interface/ideas/idea_KOR_Saik_Hong.dds)

같은 날 후속 요청에서 새 첨부 그림을 참고해 제복 차림으로 다시 그렸습니다. 검은 제복과 붉은 장식, 윙크와 손동작을 살렸고, 첨부 화면에 표시된 다운로드 버튼은 제거했습니다. 이후 OpenAI ImageGen으로 모자, 넥타이, 완장과 배경 깃발의 게헨나 문양을 트리니티 교표로 교체한 1086×1448 그림을 대형과 소형에 적용했습니다. 새 첨부 그림의 제작 출처는 미확인입니다. [트리니티 공식 교표](https://pbs.twimg.com/media/EqDSnHiVQAAsjMh.jpg)

대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 얼굴을 확대해 기존 종이 틀에 합성했습니다. 종이 틀과 알파, 본체 연결 경로, 실제 크기 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 송호성 초상

2026-11-13에 사용자가 첨부한 그림의 제복, 모자 챙을 잡는 자세와 연두색 월계관 헤일로를 참고해 OpenAI ImageGen으로 1086×1448 원본을 새로 그렸습니다. 첨부 그림의 제작 출처는 미확인입니다. 본체 `065b555`에서 육군 지휘관 송호성(`KOR_Hoseong_Song`)이 대형과 소형을 사용합니다. [대형](gfx/leaders/KOR/Portrait_KOR_Hoseong_Song.dds) · [소형](gfx/interface/ideas/idea_KOR_Hoseong_Song.dds)

같은 날 모자, 넥타이, 완장과 배경 깃발의 게헨나 문양을 OpenAI ImageGen으로 트리니티 교표로 교체한 그림을 대형과 소형에 적용했습니다. [트리니티 공식 교표](https://pbs.twimg.com/media/EqDSnHiVQAAsjMh.jpg)

대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 얼굴을 확대해 기존 종이 틀에 합성했습니다. DDS 헤더와 알파, 종이 틀, 본체 연결 경로와 실제 크기 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 김신 초상

2026-11-13에 사용자가 첨부한 공군 제복, 경례 자세와 분홍색 헤일로를 참고해 OpenAI ImageGen으로 1086×1448 원본을 새로 그렸습니다. 첨부 그림의 제작 출처는 미확인입니다. 기존 대형과 소형을 교체했습니다. [대형](gfx/leaders/KOR/Portrait_KOR_Sin_Kim.dds) · [소형](gfx/interface/ideas/idea_KOR_Sin_Kim.dds)

본체 `065b555`에서 김신(`KOR_Sin_Kim`)의 항공전 이론가 화면은 `GFX_Portrait_KOR_Sin_Kim_small`을 사용합니다. 대형 DDS의 본체 호출은 확인되지 않았습니다. 대형은 156×210, 소형은 65×67 BGRA32 DDS이며 소형의 기존 종이와 투명 외곽을 보존했습니다. DDS 규격과 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 김석원 초상

2026-11-13에 마지막으로 첨부된 금발 캐릭터의 제복과 붉은 헤일로를 참고해 OpenAI ImageGen으로 1086×1448 원본을 새로 그렸습니다. 첨부 그림의 제작 출처는 미확인입니다. 본체 `065b555`에서 육군 지휘관과 고위 지휘부에 등장하는 김석원(`KOR_Seokwon_Kim`)의 대형과 소형을 교체했습니다. [대형](gfx/leaders/KOR/Portrait_KOR_Seokwon_Kim.dds) · [소형](gfx/interface/ideas/idea_KOR_Seokwon_Kim.dds)

대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 얼굴을 확대해 기존 종이 틀에 합성했습니다. 기존 알파와 사진 영역 바깥 픽셀을 보존했고, 본체 연결과 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 오광선·이응준 초상

2026-11-13에 사용자가 첨부한 그림을 참고해 오광선과 이응준의 초상 원본을 OpenAI ImageGen으로 각각 1086×1448로 새로 그렸습니다. 오광선은 짧은 남색 머리와 청록색 헤일로를, 이응준은 은발과 흰 토끼 귀, 파란 헤일로를 살렸습니다. 첨부 그림의 제작 출처는 미확인입니다.

| 대상 | 교체 파일 |
| --- | --- |
| 오광선 (`KOR_Gwangseon_Oh`) | [대형](gfx/leaders/KOR/Portrait_KOR_Gwangseon_Oh.dds) · [소형](gfx/interface/ideas/idea_KOR_Gwangseon_Oh.dds) |
| 이응준 (`KOR_Eungjun_Lee`) | [대형](gfx/leaders/KOR/Portrait_KOR_Eungjun_Lee.dds) · [소형](gfx/interface/ideas/idea_KOR_Eungjun_Lee.dds) |

본체 `065b555`에서 두 인물의 육군 초상에 대형과 소형이 연결됩니다. 대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 얼굴을 확대해 기존 종이 틀에 합성했습니다. DDS 헤더와 알파, 소형 사진 영역 바깥 픽셀을 보존했고 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 김학규 초상

2026-11-13에 사용자가 첨부한 그림을 참고해 OpenAI ImageGen으로 1086×1448 원본을 새로 그렸습니다. 주황빛 땋은 머리, 여우 귀, 금빛 헤일로와 제복 문장을 살렸습니다. 첨부 그림의 제작 출처는 미확인입니다. 본체 `065b555`에서 김학규(`KOR_Hakgyu_Kim`)의 육군 지휘관 초상에 연결된 두 파일을 교체했습니다. [대형](gfx/leaders/KOR/Portrait_KOR_Hakgyu_Kim.dds) · [소형](gfx/interface/ideas/idea_KOR_Hakgyu_Kim.dds)

대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 얼굴 중심으로 잘라 기존 종이 틀에 합성했습니다. DDS 헤더와 알파, 소형 사진 영역 바깥 픽셀을 보존했고 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 이준식·박시창 초상

2026-11-13에 사용자가 첨부한 그림을 참고해 OpenAI ImageGen으로 1086×1448 원본을 각각 새로 그렸습니다. 이준식은 붉은 꽃 모양 헤일로와 모자 장식을, 박시창은 한쪽 눈을 가리는 금발과 청록색 헤일로를 살렸습니다. 첨부 그림의 제작 출처는 미확인입니다.

| 대상 | 교체 파일 |
| --- | --- |
| 이준식 (`KOR_Junsik_Lee`) | [대형](gfx/leaders/KOR/Portrait_KOR_Junsik_Lee.dds) · [소형](gfx/interface/ideas/idea_KOR_Junsik_Lee.dds) |
| 박시창 (`KOR_Sichang_Park`) | [대형](gfx/leaders/KOR/Portrait_KOR_Sichang_Park.dds) · [소형](gfx/interface/ideas/idea_KOR_Sichang_Park.dds) |

본체 `065b555`의 육군 초상 연결을 확인했습니다. 대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 기존 종이 틀에 얼굴 중심으로 합성했습니다. DDS 헤더와 알파, 소형 사진 영역 바깥 픽셀을 보존했고 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 권준 초상

2026-11-13에 사용자가 첨부한 그림을 참고해 OpenAI ImageGen으로 1086×1448 원본을 새로 그렸습니다. 은발, 색이 다른 두 눈, 검은 헤일로를 살렸습니다. 첨부 그림의 제작 출처는 미확인입니다. 본체 `065b555`에서 권준(`KOR_Jun_Gwon`)의 육군 지휘관 초상에 연결된 두 파일을 교체했습니다. [대형](gfx/leaders/KOR/Portrait_KOR_Jun_Gwon.dds) · [소형](gfx/interface/ideas/idea_KOR_Jun_Gwon.dds)

대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 얼굴 중심으로 잘라 기존 종이 틀에 합성했습니다. DDS 헤더와 알파, 소형 사진 영역 바깥 픽셀을 보존했고 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 황근출 초상

2026-11-13에 사용자가 첨부한 그림을 참고해 OpenAI ImageGen으로 1086×1448 원본을 새로 그렸습니다. 분홍색이 섞인 금발과 날개 달린 헤일로, 모자챙에 손을 댄 자세를 살렸습니다. 첨부 그림의 제작 출처는 미확인입니다. 본체 `065b555`에서 황근출(`KOR_Geunchul_Hwang`)의 지휘관 초상에 `Hyunjoon_Shin` 이름의 두 파일이 연결됩니다. [대형](gfx/leaders/KOR/Portrait_KOR_Hyunjoon_Shin.dds) · [소형](gfx/interface/ideas/idea_KOR_Hyunjoon_Shin.dds)

대형은 156×210 BGRA32 DDS입니다. 소형은 65×67 DXT1을 본체와 같은 BGRA32로 변환하고 사진 영역에만 새 그림을 합성했습니다. 기존 종이 틀과 투명도, 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 김좌진 초상

2026-11-13에 사용자가 첨부한 그림을 바탕으로 OpenAI ImageGen에서 1086×1448 초상 원본을 다시 그렸습니다. 보라색 양갈래 머리, 푸른 고리 헤일로, 모자 챙을 잡는 자세와 제복의 흰색 문양을 살렸습니다. 첨부 그림의 제작자와 배포 허용 범위는 미확인입니다. [대형](gfx/leaders/KOR/Portrait_KOR_Jwajin_Kim.dds) · [소형](gfx/interface/ideas/idea_KOR_Jwajin_Kim.dds)

본체 `065b555`에서 김좌진(`KOR_Jwajin_Kim`)의 육군 초상은 `GFX_Portrait_KOR_Jwajin_Kim`과 `GFX_Portrait_KOR_Jwajin_Kim_small`을 사용합니다. 대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 두 눈이 보이도록 얼굴 중심으로 잘라 기존 종이 틀에 합성했습니다. DDS 헤더와 알파, 소형의 사진 영역 바깥 픽셀을 보존했고 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 안중근 초상

2026-11-14에 사용자가 첨부한 그림을 바탕으로 OpenAI ImageGen에서 1086×1448 초상 원본을 다시 그렸습니다. 분홍색 머리와 뿔, 붉은 헤일로, 검정·적색 제복과 모자·소매의 문양을 살렸습니다. 첨부 그림의 제작자와 배포 허용 범위는 미확인입니다. [대형](gfx/leaders/KOR/Portrait_KOR_Junggeun_Ahn.dds) · [소형](gfx/interface/ideas/idea_KOR_Junggeun_Ahn.dds)

본체 `065b555`에서 안중근(`KOR_Junggeun_Ahn`)의 육군 초상은 `GFX_Portrait_KOR_Junggeun_Ahn`과 `GFX_Portrait_KOR_Junggeun_Ahn_small`을 사용합니다. 대형은 156×210, 소형은 65×67 BGRA32 DDS입니다. 소형은 얼굴을 중심으로 잘라 기존 종이 틀에 합성했습니다. DDS 헤더와 알파, 소형의 사진 영역 바깥 픽셀을 보존했고 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

같은 날 새 첨부 그림을 바탕으로 초록색 눈과 파란색 네 꼭짓점 별 세 개로 이루어진 헤일로를 살려 OpenAI ImageGen에서 1086×1448 원본을 다시 그렸습니다. 새 첨부 그림의 제작자와 배포 허용 범위는 미확인입니다. 두 DDS를 교체하면서 기존 알파와 소형 종이 틀을 보존했고 실제 크기의 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다.

### 민주주의의 병기창 삽화

2026-12-05에 사용자가 승인한 OpenAI ImageGen 그림 두 장을 적용했습니다. 본체의 AI 생성 공장 사진을 구도와 작업 장면의 참고로 삼아, 여성 블루 아카이브 모브들이 선반을 조작하고 금속 부품을 검사하는 컬러 삽화를 그렸습니다. 전경과 배경 모브의 눈은 모두 앞머리로 가렸습니다. 도구가 모델명은 공개하지 않았습니다.

| 화면 | 이벤트 · 스프라이트 | 교체 파일 · 규격 |
| --- | --- | --- |
| 국내 사건 | `HOK_KOR_democratic_arsenal.1` · `GFX_HOK_KOR_democratic_arsenal_domestic` | [domestic.dds](gfx/event_pictures/HOK_KOR/democratic_arsenal/domestic.dds) · 209×176 |
| 세계 뉴스 | `HOK_KOR_democratic_arsenal.2` · `GFX_HOK_KOR_democratic_arsenal_news` | [news.dds](gfx/event_pictures/HOK_KOR/democratic_arsenal/news.dds) · 397×153 |

본체 `9346b35` 기반 작업 트리의 `interface/HOK_KOR_democratic_arsenal.gfx`가 참조하는 동일 상대 경로를 사용합니다. 원본 전체를 Lanczos 방식으로 축소해 본체와 같은 비압축 BGRA32 DDS, 1프레임으로 저장했습니다. 국내 사건은 종이 테두리 바깥의 투명도를 보존했고 뉴스는 불투명입니다. 본체와 DDS 헤더 일치, 디코딩한 픽셀과 축소 PNG의 일치 및 실제 표시 크기 미리보기를 확인했습니다. 애니 서브모드 조합의 게임 내 표시는 미검증입니다.

PNG 제작 원본과 생성 기록은 `C:\hoi\test\anime-democratic-arsenal-illustrations-20261205\`, 변환 레시피와 확인 자료는 `C:\hoi\test\anime-democratic-arsenal-apply-20261205\`에 보존했습니다. 파일별 참고 이미지, 생성 프롬프트, 원본·최종 DDS 해시와 매핑은 [제작 기록](docs/democratic-arsenal-assets.json)에 남겼습니다.

### 병무청 소집 사건 삽화

2026-12-05에 사용자가 승인한 입영통지서 그림을 적용했습니다. OpenAI ImageGen으로 《블루 아카이브》 게헨나 여성 모브들의 행군 장면을 생성한 뒤, 같은 도구로 앞줄 모브들이 `입영통지서`를 들도록 편집했습니다. 전경과 배경 인물의 눈은 앞머리와 모자 그림자로 가렸습니다. 도구가 모델명은 공개하지 않았습니다. 외부 캐릭터 그림을 생성 입력으로 내려받아 사용하지 않았으며, 블루 아카이브의 캐릭터 디자인 권리는 각 권리자에게 있습니다.

| 화면 | 이벤트 · 스프라이트 | 교체 파일 · 규격 |
| --- | --- | --- |
| 병무청 추가 소집 사건 1~5차 | `HOK_KOR_MMA.1`~`.5` · `GFX_HOK_KOR_mma_callup_event_march` | [report_event_korean_war_march.dds](gfx/event_pictures/HOK_KOR/mma_callup/report_event_korean_war_march.dds) · 210×176 |

본체 `c67b3f5` 위의 미커밋 `events/HOK_KOR_mma_callup.txt`와 `interface/HOK_KOR_mma_callup_event_pictures.gfx`가 사용하는 동일 상대 경로입니다. 승인된 그림 전체를 Lanczos 방식으로 축소하고 본체 DDS의 알파를 그대로 적용했습니다. 원본의 128바이트 헤더를 보존한 비압축 BGRA32 DDS, 1프레임이며 mipmap은 없습니다. 본체 사진의 RGB는 사용하지 않았습니다. 이벤트·스프라이트 정의와 descriptor는 변경하지 않았습니다.

DDS 헤더·알파의 본체 일치, 디코딩 픽셀의 변환본 일치, 5개 사건의 연결 및 실제 크기 미리보기를 확인했습니다. 210×176에서도 중앙의 통지서 제목과 모브의 눈 가림을 확인했으며 작은 본문 글자는 판독 대상으로 삼지 않았습니다. 애니 서브모드 조합의 게임 내 표시는 미검증입니다.

생성 원본 두 장은 `C:\hoi\test\anime-mma-gehenna-illustration-20261205\`, 변환 레시피·미리보기·검증 자료와 변경 전 README는 `C:\hoi\test\anime-mma-gehenna-apply-20261205\`에 보존했습니다. 생성·편집 프롬프트, 입력·최종 파일 해시와 매핑은 [제작 기록](docs/mma-callup-assets.json)에 남겼습니다.

### 아시아 연합 창설 뉴스 삽화

2026-12-11에 사용자가 승인한 OpenAI ImageGen 그림을 적용했습니다. 경복궁풍 외교 행사장에서 미카·나기사·세이아가 아시아 연합 창설 조인식에 참석하는 장면입니다. 기존 서브모드의 다과회 그림은 캐릭터와 그림체 참고로 사용했고, 개별 원작자·원출처와 재배포 허용 범위는 미확인입니다. 새 그림의 캐릭터 디자인 권리는 《블루 아카이브》의 각 권리자에게 있으며, 도구가 모델명은 공개하지 않았습니다.

본체 `9064e1b`의 `events/NewsEvents_KOR__013_newsk_13.txt` → `GFX_newsk_event_003` → `interface/eventpictures_HoK__02_korean_news.gfx`가 참조하는 [newsk_event_003.dds](gfx/event_pictures/newsk_event_003.dds)를 같은 경로에서 교체했습니다. 이 그림은 ‘아시아 연합을 선언한 대한민국’(`newsk.13`)과 ‘김구 대통령’(`newsk.6`) 뉴스가 공유하므로 두 뉴스에 함께 적용됩니다.

승인된 2025×776 원본 전체를 자르지 않고 Lanczos 방식으로 397×153에 축소했습니다. 기존 서브모드 DXT1을 본체와 같은 비압축 BGRA32 DDS로 바꿨으며, 불투명 알파·단일 프레임·mip 1단계를 유지했습니다. 하위 mipmap은 없습니다. 본체와 128바이트 헤더 일치, 디코딩 픽셀과 축소 PNG 일치, 두 뉴스의 연결 및 실제 표시 크기 미리보기를 확인했습니다. 이벤트·스프라이트 정의와 descriptor는 변경하지 않았으며, 게임 내 표시는 미검증입니다.

제작 원본은 `C:\hoi\test\20261211-asian-union-art\`, 변환 레시피·미리보기·변경 전 DDS와 문서 백업은 `C:\hoi\test\20261211-asian-union-apply\`에 보존했습니다. 생성 프롬프트·참고 이미지·원본과 최종 파일 해시·공유 연결은 [제작 기록](docs/asian-union-news-assets.json)에 남겼습니다.

### 제2공화국 선포·서울 해방·서울 함락 뉴스 삽화

2026-12-11에 사용자가 승인한 OpenAI ImageGen 그림 세 장을 적용했습니다. 제2공화국 선포는 하루나·아코·이오리·치나츠의 기본 복장을 공식 소개와 애니메이션 설정화에 맞춰 교정한 최종본입니다. 서울 해방은 태극기를 든 나기사와 학교 깃발을 든 미네를 공식 소개 그림에 맞춰 다시 그린 최종본이며, 태극기 도안도 참고 자료로 교정했습니다. 서울 함락은 기존 경복궁·일장기 사진의 구도를 컬러 애니메이션풍으로 다시 그리고 우는 게헨나·트리니티 학생들을 배치한 그림입니다. 도구가 모델명은 공개하지 않았습니다.

| 뉴스 | 그림과 연결 | 장면 |
| --- | --- | --- |
| 국가재건최고회의의 대한민국 제2공화국 선포 (`newsk.8`) | [newsk_event_005.dds](gfx/event_pictures/newsk_event_005.dds) · `GFX_newsk_event_005` | 게헨나풍 행사장에서 중앙의 하루나와 히나·아코·이오리·치나츠 |
| 서울 해방 (`newsk.28`) | [newsk_event_020.dds](gfx/event_pictures/newsk_event_020.dds) · `GFX_newsk_event_020` | 나기사·미네와 게헨나·트리니티 학생들의 깃발 행진, 중앙 태극기 |
| 서울 함락 (`newsk.11`) | [newsk_event_009.dds](gfx/event_pictures/newsk_event_009.dds) · `GFX_newsk_event_009` | 일장기가 걸린 경복궁과 점령을 슬퍼하는 학생들 |

본체 `9064e1b`의 해당 뉴스 이벤트와 `interface/eventpictures_HoK__02_korean_news.gfx`가 참조하는 기존 상대 경로를 유지했습니다. 세 그림은 각각 해당 뉴스 하나에만 연결됩니다. 원본 전체를 자르지 않고 Lanczos 방식으로 397×153에 축소해 본체와 같은 비압축 BGRA32 DDS, 불투명 알파, 단일 프레임과 mip 1단계로 저장했습니다. 하위 mipmap은 없습니다. 005는 기존 DXT1에서 BGRA32로 바꿨고 020·009는 기존 비압축 형식을 유지했습니다. 이벤트·스프라이트 정의, ID, 게임 규칙과 descriptor는 변경하지 않았습니다.

공식 자료는 캐릭터와 복장 참고로 사용했습니다. 《블루 아카이브》 캐릭터와 공식 그림의 권리는 각 권리자에게 있으며, 이전 서브모드 그림과 사진 참고 자료의 개별 제작자·원출처·재배포 허용 범위는 미확인 상태를 보존합니다. 초기 생성·태극기 교정·복장 및 인물 교정 프롬프트, 공식 자료 링크와 파일별 원본·최종 해시는 [제작 기록](docs/news-005-020-009-assets.json)에 남겼습니다.

DDS 헤더의 본체 일치, 디코딩 픽셀과 승인 원본 축소본의 일치, 세 뉴스의 연결과 실제 표시 크기 미리보기를 확인했습니다. 게임 내 표시는 미검증입니다. 초기 제작 원본은 `C:\hoi\test\20261211-news-005-020-009-art\`, 최종 인물 교정 원본은 `C:\hoi\test\20261211-news-character-corrections\`, 변경 전 파일 백업·변환 레시피·미리보기·검증 자료는 `C:\hoi\test\20261211-three-news-apply\`에 보존했습니다.

개발 작업 위치와 검증 범위는 [AGENTS.md](AGENTS.md)를 참고하세요.
