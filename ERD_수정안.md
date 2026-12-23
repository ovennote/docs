# OVENOTE · ERD 수정안 (v2, 2026-12-11)

> 기준: 기획서 4-2절 ERD(v1) → API 명세서 v0.2, AI 설계안 v0.2, 시드 데이터(`data/seed/*.json`)에 맞춰 수정.
> 스택: Django 5.2 + DRF + SQLite. 필드 타입은 Django 모델 기준. 그림: `erd/ovenote_erd_v2.png` (원본 `ovenote_erd_v2.mmd`)
> 표기: 🆕 추가 · ✏️ 변경 · ❌ 삭제 · (그대로)는 표에서 생략하지 않고 한 줄로 묶음

---

## 한눈에 보기

| 구분 | 테이블 |
|---|---|
| 🆕 새 테이블 | **Recipe**(기본 레시피 189개), **LlmUsage**(AI 사용량·일일 제한) |
| ✏️ 크게 바뀜 | **AIAnalysis**(결과 형식), **VersionComparison → AIComparison**(페이지 단위 전체 버전 비교), **Version**(별점·추가 정보·휴지 종류), **ChatSession**(page → version) |
| ✏️ 필드 추가 | User, OvenProfile, Menu, SymptomTag, BakingPage, VersionPhoto, ChatMessage, Comment |
| 🔒 제약만 추가 | Follow, VersionSymptom, Like, Bookmark (중복 방지 UniqueConstraint) |
| 표 밖 | JWT 로그아웃은 `djangorestframework-simplejwt`의 `token_blacklist` 앱 테이블 사용(ERD에 안 그림) |

---

## 1. User (회원) — `accounts.User(AbstractUser)`

| 필드 | 변경 | Django 타입 | 비고 |
|---|---|---|---|
| id | | `BigAutoField` PK | |
| email | | `EmailField(unique=True)` | `USERNAME_FIELD = "email"` |
| password | | (AbstractUser 기본) | 해시 저장 |
| nickname | ✏️ unique 추가 | `CharField(max_length=20, unique=True)` | API `check-nickname` 때문 |
| profile_image | | `ImageField(upload_to="profiles/", blank=True)` | |
| bio | 🆕 | `CharField(max_length=200, blank=True)` | API `/users/me`에 있음 |
| region_nx, region_ny | ✏️ null 허용 | `PositiveSmallIntegerField(null=True)` | 위치 권한 거부 시 기본 지역. API는 lat/lon을 받아 서버가 격자 변환 |
| created_at | ✏️ | `date_joined` (AbstractUser 기본) | 따로 만들 필요 없음 |

> `username`은 쓰지 않으니 `username = None`으로 지우고 `UserManager`를 이메일 기준으로 작성.

## 2. OvenProfile (오븐 성향)

| 필드 | 변경 | Django 타입 | 비고 |
|---|---|---|---|
| user | | `OneToOneField(User, CASCADE, related_name="oven")` | |
| oven_type | | `CharField(max_length=30, blank=True)` | 컨벡션/전기/가스 등 |
| temp_offset | | `SmallIntegerField(default=0)` | 표기 대비 실제 ℃ 차 (음수 가능) |
| memo | | `TextField(blank=True)` | |
| updated_at | 🆕 | `DateTimeField(auto_now=True)` | API 응답 `updatedAt` |

### 2-1. BakingProfile (베이킹 취향) 🆕 OVENOTE-190

| 필드 | 변경 | Django 타입 | 비고 |
|---|---|---|---|
| user | 🆕 | `OneToOneField(User, CASCADE, related_name="baking")` | 행이 있으면 설문을 한 번 본 것(답했거나 건너뜀) |
| experience | 🆕 | `CharField(max_length=10, choices=first/some/regular/confident, blank=True)` | 베이킹 경험. 빈 값 = 답하지 않음 |
| interests | 🆕 | `JSONField(default=list, blank=True)` | 관심 있는 베이킹: `Menu.group` 이름 목록 |
| updated_at | 🆕 | `DateTimeField(auto_now=True)` | API 응답 `updatedAt` |

## 3. Follow (팔로우)

| 필드 | 변경 | Django 타입 |
|---|---|---|
| follower, following | | `ForeignKey(User, CASCADE, related_name=...)` |
| created_at | | `DateTimeField(auto_now_add=True)` |
| 제약 | 🆕 | `UniqueConstraint(follower, following)` + `CheckConstraint(~Q(follower=F("following")))` 자기 자신 팔로우 금지 |

## 4. Menu (메뉴) — 시드 22개 + 분류표 새 메뉴 19개 (OVENOTE-172)

| 필드 | 변경 | Django 타입 | 비고 |
|---|---|---|---|
| name | ✏️ unique | `CharField(max_length=30, unique=True)` | |
| category | 🆕 | `CharField(max_length=10, choices=[("제과","제과"),("제빵","제빵"),("기타","기타")])` | 대분류. 시드 `category`, 분류표가 덮어씀 |
| group | 🆕 | `CharField(max_length=30, blank=True)` | 중분류 (쿠키·구움과자, 식사빵…). `data/seed/menu_taxonomy.json` (OVENOTE-172) |
| sort_order | 🆕 | `PositiveIntegerField(default=0)` | 분류표 순서. `Meta.ordering = ["sort_order", "id"]` |
| aliases | 🆕 | `JSONField(default=list)` | 시드 `aliases`(예: 꼬끄). YouTube 레시피 메뉴 매칭·검색용 |
| image_url | 🆕 | `URLField(blank=True)` | API `/menus` 응답 `imageUrl` |

## 5. SymptomTag (실패 증상 태그) — 시드 86개

| 필드 | 변경 | Django 타입 | 비고 |
|---|---|---|---|
| menu | | `ForeignKey(Menu, CASCADE, related_name="symptoms")` | |
| name | | `CharField(max_length=30)` | |
| description | 🆕 | `CharField(max_length=200)` | API `/menus/{id}/symptoms`에 내려감 |
| common_causes → **causes** | ✏️ 이름·타입 | `JSONField(default=list)` | 시드가 문자열 배열 |
| fixes | 🆕 | `JSONField(default=list)` | 시드 개선법. RAG 증상 시드와 같은 내용 |
| 제약 | 🆕 | `UniqueConstraint(menu, name)` | |

## 6. Recipe (기본 레시피) — 🆕 새 테이블, 약 189개

YouTube 61개 · TheMealDB · 팀 초안 레시피를 한 테이블에 넣고 `source_type`으로 구분. 베이킹 페이지 시작(“기본 레시피로 시작”), 메뉴 화면 추천에 사용.

| 필드 | Django 타입 | 비고 |
|---|---|---|
| menu | `ForeignKey(Menu, SET_NULL, null=True, related_name="recipes")` | TheMealDB는 메뉴 매칭이 안 될 수 있어 null 허용 |
| title | `CharField(max_length=100)` | |
| servings | `CharField(max_length=50, blank=True)` | "꼬끄 약 20쌍"처럼 문자열 |
| ingredients | `JSONField(default=list)` | `[{name, amount, unit}]` — Version과 같은 형식 |
| steps | `JSONField(default=list)` | 문자열 배열 |
| oven_temp | `PositiveSmallIntegerField(null=True)` | 시드 `bake.ovenTemp` |
| bake_minutes | `PositiveSmallIntegerField(null=True)` | |
| rest_minutes | `PositiveSmallIntegerField(null=True)` | |
| rest_type | `CharField(max_length=5, choices=REST_TYPES, blank=True)` | Version과 같은 선택지 |
| source_type | `CharField(max_length=10, choices=[seed, youtube, themealdb])` | |
| source_name | `CharField(max_length=100)` | YouTube 채널명 / "TheMealDB" / 팀 입력 |
| source_url | `URLField(blank=True)` | 영상 링크 · 원문 링크 (출처 표시, NF07) |
| image_url | `URLField(blank=True)` | |
| verified | `BooleanField(default=False)` | 시드 초안은 검수 전 false |
| created_at | `DateTimeField(auto_now_add=True)` | |

> 탐색 API는 API 명세 4-1장 `GET /recipes/?menuId&q`, `GET /recipes/{recipeId}/`로 구현(OVENOTE-37). 수집 데이터의 휴지 종류 '냉장'은 '휴지'로 맞춰 저장. '이 레시피로 시작'은 `POST /pages/`의 `baseRecipeId`로 `BakingPage.base_recipe`에 저장(OVENOTE-143, `/start` API는 두지 않음).

## 7. BakingPage (베이킹 페이지 = 시리즈)

| 필드 | 변경 | Django 타입 | 비고 |
|---|---|---|---|
| user | | `ForeignKey(User, CASCADE, related_name="pages")` | |
| menu | | `ForeignKey(Menu, PROTECT)` | |
| base_recipe | 🆕 | `ForeignKey(Recipe, SET_NULL, null=True, blank=True)` | 기본 레시피로 시작한 경우 |
| forked_from_id → **forked_from_version** | ✏️ | `ForeignKey("Version", SET_NULL, null=True, blank=True, related_name="forks")` | API 포크는 **버전** 단위(`POST /versions/{id}/fork`, `forkedFrom.versionId`) |
| forked_from_nickname | 🆕 | `CharField(max_length=20, blank=True)` | 원본이 지워져도 "○○님 레시피에서 시작" 유지 |
| title | | `CharField(max_length=100)` | |
| cover_image → cover_image_url | ✏️ | `URLField(blank=True)` | 바깥 주소로 정한 커버(`PATCH coverImageUrl`) |
| cover_image | 🆕 | `ImageField(upload_to="covers/%Y/%m/", blank=True)` | 직접 올린 커버 사진(`POST /pages/{id}/cover/`, OVENOTE-16). 있으면 `cover_image_url`보다 먼저 씀. 둘 중 하나만 남김 |
| goal | ✏️ 선택 | `CharField(max_length=200, blank=True)` | 목표는 버전마다 따로 있음. 페이지 목표는 선택 (API 미반영 → 추가 필요) |
| status | | `CharField(max_length=10, choices=[("ing","진행 중"),("done","완료")], default="ing")` | API 미반영 → `PATCH /pages/{id}`에 추가 필요 |
| created_at / updated_at | 🆕 updated_at | `auto_now_add` / `auto_now` | |
| ~~극복 배지~~ | 컬럼 없음 | — | 성공한 기록(결과 `success` 또는 별 5개)이 있으면 자동, 첫 기록부터 성공이면 '한 번에 성공'. 쿼리: `bakings/outcome.py` `badge_annotations()` (OVENOTE-179) |

## 8. Version (버전 게시글)

| 필드 | 변경 | Django 타입 | 비고 |
|---|---|---|---|
| page | | `ForeignKey(BakingPage, CASCADE, related_name="versions")` | |
| version_no | | `PositiveSmallIntegerField()` | 서버가 자동 증가 |
| ingredients | | `JSONField(default=list)` | `[{name, amount, unit}]` |
| steps | | `JSONField(default=list)` | |
| oven_temp | | `PositiveSmallIntegerField()` | 표기 온도. 실제 온도는 OvenProfile로 계산 |
| bake_time → **bake_minutes** | ✏️ 이름 | `PositiveSmallIntegerField()` | API `bakeMinutes` |
| rest_time → **rest_minutes** | ✏️ 이름 | `PositiveSmallIntegerField(null=True, blank=True)` | |
| rest_type | 🆕 | `CharField(max_length=5, choices=[("휴지","휴지"),("발효","발효"),("건조","건조")], blank=True)` | F06 휴지·발효·건조 구분 |
| air_temp → **temperature** | ✏️ 이름 | `FloatField(null=True)` | ℃ |
| humidity | | `FloatField(null=True)` | % |
| env_source | 🆕 | `CharField(max_length=4, choices=[KMA, USER], default="KMA")` | 날씨 자동값을 사용자가 고쳤는지 |
| goal | | `CharField(max_length=200, blank=True)` | |
| outcome | 🆕 | `CharField(max_length=7, choices=[fail, partial, success], default="fail")` | 이번 결과 (OVENOTE-179). 증상 태그는 fail만 필수 |
| symptom_note → **symptom_text** | ✏️ 이름 | `TextField(blank=True)` | 결과 메모. fail·partial은 필수(API 검사), success는 선택 |
| symptoms | 🆕(M2M 선언) | `ManyToManyField(SymptomTag, through="VersionSymptom")` | |
| additional_info | 🆕 | `TextField(blank=True)` | 되묻기 답변이 붙는 곳(직접 수정 가능) |
| rating | 🆕 | `PositiveSmallIntegerField(null=True, blank=True, validators=[1~5])` | 사용자 자기평가 별점. AI 달성도 점수 대체 |
| is_public | | `BooleanField(default=True)` | |
| created_at / updated_at | | `auto_now_add` / `auto_now` | |
| 제약 | 🆕 | `UniqueConstraint(page, version_no)`, `CheckConstraint(rating__gte=1, rating__lte=5)` | |

## 9. VersionSymptom (버전 ↔ 증상 N:M)

| 필드 | 변경 | Django 타입 |
|---|---|---|
| id | 🆕 | Django through 모델은 단일 PK 필요 |
| version | | `ForeignKey(Version, CASCADE)` |
| tag | | `ForeignKey(SymptomTag, PROTECT)` |
| 제약 | 🆕 | `UniqueConstraint(version, tag)` |

## 10. VersionPhoto (결과 사진)

| 필드 | 변경 | Django 타입 | 비고 |
|---|---|---|---|
| version | ✏️ null 허용 | `ForeignKey(Version, CASCADE, null=True, related_name="photos")` | API는 **먼저 업로드(`POST /images`) → 글 작성 시 `imageIds`로 연결** |
| uploader | 🆕 | `ForeignKey(User, CASCADE)` | 남의 imageId 연결 방지 |
| image | | `ImageField(upload_to="versions/%Y/%m/")` | JPG·PNG, 10MB (NF08) |
| order | | `PositiveSmallIntegerField(default=0)` | 앞 3장만 AI 분석 |
| created_at | 🆕 | `DateTimeField(auto_now_add=True)` | 연결 안 된 사진 정리용 |

## 11. AIAnalysis (버전 AI 분석 결과)

| 필드 | 변경 | Django 타입 | 비고 |
|---|---|---|---|
| version | | `OneToOneField(Version, CASCADE, related_name="analysis")` | 버전당 1개, 재분석 시 덮어씀 |
| causes → **cause** | ✏️ | `TextField()` | 원인 1줄 |
| improvements | | `JSONField(default=list)` | 개선 1~2줄 |
| goal_score | ❌ 삭제 | — | 사용자 별점(Version.rating)으로 대체 |
| is_guess | 🆕 | `BooleanField(default=False)` | 되묻기 후 근거 부족 → "추정" 표시 |
| sources | 🆕 | `JSONField(default=list)` | `[{id, title}]` 근거 출처 칩 |
| recommendations | 🆕 | `JSONField(default=list)` | 같은 실패 극복 글 상위 3개 스냅샷 `[{versionId, similarity}]` (OVENOTE-119). 화면 정보는 조회 때 채움 |
| photo_ids | 🆕 | `JSONField(default=list)` | AI가 실제로 본 사진 id (앞 2장, OVENOTE-92) |
| photo_symptoms | 🆕 | `JSONField(default=list)` | 사진에서만 보인 증상 이름(태그에 없는 메뉴 증상, 최대 2개). 응답 `photoSymptoms` (OVENOTE-195) |
| content_hash | 🆕 | `CharField(max_length=64)` | 분석 입력 해시. **현재 글 해시와 다르면 analysisStale=true** |
| model / prompt_version | 🆕 | `CharField(max_length=50)` / `CharField(max_length=30)` | |
| analyzed_at → created_at | ✏️ | `DateTimeField(auto_now=True)` | |

> 재분석 조건 변경: v1 `analyzed_at < Version.updated_at` → v2 `content_hash` 비교. 공개/비공개 전환이나 별점만 바꿨을 때 재분석이 열리지 않게 하려는 것. 되묻기(question)는 저장하지 않으므로 테이블 없음.

## 12. VersionComparison → **AIComparison** (비교 분석)

v1은 두 버전(base, target) 비교였지만, 결정사항은 **시리즈의 모든 버전 비교 + 새 버전 추가 시 재비교**.

| 필드 | 변경 | Django 타입 | 비고 |
|---|---|---|---|
| base_version_id, target_version_id | ❌ 삭제 | — | |
| page | 🆕 | `OneToOneField(BakingPage, CASCADE, related_name="comparison")` | 페이지당 최신 1개, 재비교 시 덮어씀 |
| version_ids | 🆕 | `JSONField(default=list)` | 비교에 포함된 버전 id |
| covered_version_count | 🆕 | `PositiveSmallIntegerField()` | `page.versions.count() > 이 값`이면 재비교 가능(`canRecompare`) |
| result → 3개로 분리 | ✏️ | `effective_changes`, `ineffective_changes`, `next_suggestion` 모두 `JSONField(default=list)` | API `Comparison` 형식 |
| is_public | 🆕 | `BooleanField(default=True)` | 비공개 버전 섞이면 작성자가 선택 |
| model / prompt_version | 🆕 | `CharField` | |
| created_at / updated_at | ✏️ | `default=timezone.now` / `auto_now` | 구현(OVENOTE-158): 재비교로 덮어쓸 때 created_at도 새 시각(AIAnalysis와 같음). 공개 여부만 바꾸면 updated_at만 바뀜 |

> 재비교 판단을 개수 대신 `set(version_ids) != 현재 버전 id 집합`으로 하면 "하나 지우고 하나 추가"도 잡힘(권장). → 구현(OVENOTE-158)은 집합 방식.

## 13. ChatSession / ChatMessage (베이킹 챗봇)

| 테이블 | 필드 | 변경 | Django 타입 | 비고 |
|---|---|---|---|---|
| ChatSession | user | | `ForeignKey(User, CASCADE)` | |
| | page_id → **version** | ✏️ | `ForeignKey(Version, SET_NULL, null=True, blank=True)` | API `POST /chat/sessions { versionId? }` "굽는 중" 모드. 본인 버전만 |
| | title | 🆕 | `CharField(max_length=100, blank=True)` | 대화 목록 표시용(첫 질문 앞부분) |
| | created_at / last_message_at | 🆕 last_message_at | `DateTimeField` | 목록 정렬 |
| | summary | 🆕 | `TextField(blank=True)` | 저장한 대화의 AI 요약 (OVENOTE-161) |
| | saved_at | 🆕 | `DateTimeField(null=True, blank=True)` | 저장 여부·시각. null이면 저장 안 함(화면에선 초기화, 서버엔 남음) |
| ChatMessage | session | | `ForeignKey(ChatSession, CASCADE, related_name="messages")` | |
| | role | ✏️ ai → assistant | `CharField(choices=[user, assistant])` | API 표기 |
| | content | | `TextField()` | |
| | sources | 🆕 | `JSONField(default=list)` | SSE meta 이벤트 출처 |
| | used_tools | 🆕 | `JSONField(default=list)` | |
| | created_at | | `auto_now_add` | |

> 챗봇은 **남의 글을 보지 않음**: 테이블 변경은 없고, 도구 조회를 `Version.objects.filter(page__user=request.user)`로 고정.

## 14. LlmUsage (AI 사용량) — 🆕 새 테이블

NF03 "사용자별 일일 AI 요청 횟수 제한"을 세는 곳. 크레딧 소모 확인(AI 설계안 6장)도 겸함.

| 필드 | Django 타입 | 비고 |
|---|---|---|
| user | `ForeignKey(User, SET_NULL, null=True)` | |
| feature | `CharField(max_length=12, choices=[analysis, question, comparison, chat, embed, summary, draft])` | `draft`: 대화로 기록하기 값 제안 (OVENOTE-164) |
| model | `CharField(max_length=50)` | |
| input_tokens / output_tokens | `PositiveIntegerField()` | |
| credits | `DecimalField(max_digits=8, decimal_places=3)` | |
| created_at | `DateTimeField(auto_now_add=True)` | `Index(fields=["user", "created_at"])` |

> 일일 제한 카운트: `LlmUsage.objects.filter(user=u, feature="chat", created_at__date=today).count()` ≥ 30 → 429 `CHAT_LIMIT_EXCEEDED`. 분석·비교도 같은 방식으로 따로 한도 설정. LLM 실패(502) 건은 기록하지 않음.

## 15. Like / Comment / Bookmark

| 테이블 | 변경 | Django 타입 / 제약 |
|---|---|---|
| Like (버전 대상) | 🆕 id, created_at, 유니크 | `user FK`, `version FK(related_name="likes")`, `UniqueConstraint(user, version)` → 중복 하트 시 409 대신 그대로 반환 |
| Comment (버전 대상) | 🆕 updated_at | `user FK`, `version FK(related_name="comments")`, `content TextField(max_length=500)`, `created_at`, `updated_at`. 대댓글 없음(1단계) |
| Bookmark (페이지 대상) | 🆕 id, created_at, 유니크 | `user FK`, `page FK`, `UniqueConstraint(user, page)` |

---

## 기획서에서 같이 고칠 곳

| 위치 | 지금 | 수정 |
|---|---|---|
| F12 AI 분석 결과 고정 | 게시글 수정 시에만 재분석 | "분석에 쓰인 입력값(레시피·굽기·환경·목표·증상·사진·추가 정보)이 바뀐 경우에만 재분석" |
| F13 챗봇 | 오븐 성향·베이킹 페이지·과거 버전 참고 | "내 기록(공개·비공개) + 지식자료(NCS·재료 교재·증상 시드) + 오븐 성향 참고, 남의 글은 보지 않음" |
| F22 버전 비교 분석 | 이전 버전 대비 | "시리즈의 모든 버전을 비교. 새 버전이 추가되면 다시 비교 가능, 비공개 버전이 섞이면 결과 공개 여부 선택" |
| F23 목표 달성도 | AI가 점수 산출 | "버전마다 사용자가 별점 1~5(선택)로 자기평가하고 그래프로 표시" |
| F26 극복 배지 | 목표를 달성한 페이지 | "별 5개 버전이 있는 페이지에 자동 표시" |
| 4-2 테이블 설명 | VersionComparison: 두 버전 비교 | AIComparison: 시리즈 전체 버전 비교 / Recipe, LlmUsage 설명 추가 |
| 시드 fixture | 모델명 Symptom, SeedRecipe | SymptomTag, Recipe로 변경 (`erd/build_fixture.py`) |

## API 경로 통일 (12/11 결정: 기획서 방식)

| | 기획서 | 우리 명세서 v0.2 |
|---|---|---|
| 회원가입 | `/api/v1/accounts/signup/` | `/api/v1/auth/signup` |
| 토큰 재발급 | `/api/v1/accounts/token/refresh/` | `/api/v1/auth/refresh` |
| 끝 슬래시 | 있음 (`/users/me/`) | 없음 |

**결정:** 기획서 방식(`/accounts/...` + 끝 슬래시)으로 통일. Django 앱 이름(`accounts`)과 맞고, DRF 라우터와 `APPEND_SLASH` 기본값이 끝 슬래시라 설정을 덜 건드림. API 명세서 v0.3에 반영 완료.
