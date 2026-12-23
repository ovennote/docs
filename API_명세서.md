# OVENOTE · API 명세서 (v0.3, 2026-12-11)

> v0.2 변경: AI 설계안(`ai/AI_에이전트_설계안.md`) 회의 결정 반영. 버전 분석 결과/되묻기 분리, 되묻기 답변 API, 비교 분석을 시리즈 단위로, AI 목표 달성도 → 사용자 별점, 극복 배지 자동 부여, 챗봇 API 추가. 변경 이력은 맨 아래.

## 0. 공통 규칙
- Base URL: `/api/v1` · 모든 경로는 **끝 슬래시**를 붙임(Django `APPEND_SLASH`, DRF 라우터 기본값). 기획서와 통일
- 형식: JSON (`Content-Type: application/json`), 사진 업로드만 `multipart/form-data`
- 인증: JWT. 헤더 `Authorization: Bearer {accessToken}`. 표의 **인증** 열 — ✅ 필수 / ⭕ 선택(로그인 시 추가 정보 포함) / ❌ 불필요
- 페이지네이션: `?page=1&size=20` → 응답 `{ "items": [...], "page": 1, "size": 20, "total": 132 }`. `size` 기본 20·최대 50(넘기면 최대값으로), 탐색 목록(`GET /feed/`, `GET /recipes/`)만 최대 90. 범위를 넘는 `page`는 404 (v0.33)
- 시간: ISO-8601 (`2026-12-11T10:30:00+09:00`)
- 에러 응답: `{ "code": "POST_NOT_FOUND", "message": "게시글을 찾을 수 없습니다." }`
- 공통 상태코드: 200 OK / 201 Created / 204 No Content / 400 잘못된 요청 / 401 미인증 / 403 권한 없음(남의 비공개 글 등) / 404 없음 / 409 중복·충돌 / 502 외부 API(LLM·기상청) 실패
- 비공개 버전은 작성자 본인만 조회 가능. 남이 요청하면 404로 응답(존재 자체를 숨김)
- 요청 제한(429, 응답 헤더 `Retry-After`): 로그인 10회/분·회원가입 20회/시간·중복 확인 30회/분·토큰 재발급 30회/분(IP당), 사진 올리기 20회/분(사용자당, 버전 사진·프로필 사진·페이지 커버 합산). 그 밖의 제한은 각 장에 적음. IP는 nginx가 붙인 실제 접속 IP로 셈(사용자가 보낸 `X-Forwarded-For`는 믿지 않음)
- 올린 사진은 서버가 **위치(GPS) 등 EXIF·메타데이터를 지우고** 임의 파일명으로 다시 저장(세로 사진 회전은 픽셀에 반영). 사진 주소(`/media/...`)는 로그인 없이 열리므로
- 스택: Django(DRF) + Vue (AI 설계안 기준). 챗봇 답변만 SSE 스트리밍(`text/event-stream`), Vue는 `fetch` + `ReadableStream`으로 읽음

> 용어: **페이지(Page)** = 메뉴별 베이킹 시리즈 (`/pages/`), **버전(Version)** = 페이지 안의 ver1, ver2… 게시글 (`/versions/`)

---

## 1. 인증 / 회원 (필수)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| POST | `/accounts/signup/` | 회원가입 | `{ email, password, nickname }` | 201 `{ userId, email, nickname }` | ❌ |
| POST | `/accounts/login/` | 로그인 | `{ email, password }` | `{ accessToken, refreshToken, user: { userId, nickname, profileImageUrl } }` | ❌ |
| POST | `/accounts/logout/` | 로그아웃 (refresh 토큰 폐기) | `{ refreshToken }` | 204 | ✅ |
| POST | `/accounts/token/refresh/` | 액세스 토큰 재발급 | `{ refreshToken }` | `{ accessToken }` | ❌ |
| GET | `/accounts/check-email/?email=` | 이메일 중복 확인 | query | `{ available: true }` | ❌ |
| GET | `/accounts/check-nickname/?nickname=` | 닉네임 중복 확인 | query | `{ available: true }` | ❌ |
| GET | `/users/me/` | 내 정보 | - | `{ userId, email, nickname, profileImageUrl, bio, followerCount, followingCount }` | ✅ |
| PATCH | `/users/me/` | 내 정보 수정 | `{ nickname?, bio? }` | 수정된 내 정보 | ✅ |
| POST | `/users/me/profile-image/` | 프로필 사진 업로드 | multipart `image` | `{ profileImageUrl }` | ✅ |
| DELETE | `/users/me/` | 회원 탈퇴 | `{ password }` | 204 | ✅ |
| GET | `/users/{userId}/` | 프로필 조회 | - | `{ userId, nickname, profileImageUrl, bio, followerCount, followingCount, pageCount, isFollowing }` | ⭕ |
| GET | `/users/{userId}/pages/` | 해당 유저의 베이킹 페이지 목록 (공개 버전이 1개 이상인 페이지만, 본인은 전체). 최신순 | `?page&size` | `{ items: [PageSummary], page, size, total }` | ⭕ |

- 프로필 응답에 `email`은 없음. `pageCount`는 요청한 사람이 볼 수 있는 페이지 수로, `/users/{userId}/pages/`의 `total`과 같음
- 남이 보는 목록의 `versionCount`·`overcomeBadge`·`firstTryBadge`는 공개 버전만 셈 (비공개 성공 기록으로 배지가 붙지 않음)
- 없거나 탈퇴(비활성)한 회원은 404 `USER_NOT_FOUND` (2장 팔로우와 같은 기준)
- 회원 탈퇴 `DELETE /users/me/`: 본문 `{ password }` 필수, 틀리면 400 `WRONG_PASSWORD`(401이 아님: 프론트가 토큰 만료로 오인하지 않게), 사용자당 분에 5번. 탈퇴 = 비활성(`is_active=false`)
  - 지움: 내 베이킹 페이지(버전·사진·AI 분석, 거기 달린 댓글·좋아요·저장까지), 기록에 안 붙인 사진, 내가 누른 좋아요·저장, 팔로우(양쪽), AI 대화, 오븐 메모, 프로필 사진·소개·지역
  - 이메일·닉네임은 다른 값으로 바꿔 같은 이메일·닉네임으로 다시 가입할 수 있음. 비밀번호는 쓸 수 없게 됨
  - 남의 글에 단 댓글은 남고 작성자는 `nickname: "탈퇴한 회원"`, `profileImageUrl: null`로 내려감
  - 발급된 refresh 토큰은 모두 폐기, access 토큰은 바로 401

## 2. 팔로우 (필수)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/users/{userId}/follow/` | 팔로우 상태·수 (버튼·프로필 표시용) | - | `{ isFollowing, followerCount, followingCount }` | ⭕ |
| POST | `/users/{userId}/follow/` | 팔로우. 새로 팔로우하면 201, 이미 팔로우 중이면 200 | - | 위와 동일 (`isFollowing: true`) | ✅ |
| DELETE | `/users/{userId}/follow/` | 언팔로우. 안 하고 있어도 200 | - | 위와 동일 (`isFollowing: false`) | ✅ |
| GET | `/users/{userId}/followers/` | 팔로워 목록 (최근에 팔로우한 순) | `?page&size` | `{ items: [{ userId, nickname, profileImageUrl, isFollowing }], page, size, total }` | ⭕ |
| GET | `/users/{userId}/followings/` | 팔로잉 목록 (최근에 팔로우한 순) | `?page&size` | 위와 동일 | ⭕ |

- 목록의 `isFollowing`은 **로그인한 내가** 그 사람을 팔로우하는지 (비로그인이면 false)
- 자기 자신 팔로우는 400 `CANNOT_FOLLOW_SELF`, 없거나 탈퇴(비활성)한 회원은 404 `USER_NOT_FOUND`
- 탈퇴(비활성) 회원은 목록과 수에서 빠짐
- 피드 `type=following`(10장)은 내가 팔로우한 사람의 공개 버전만 보여 줌

## 3. 오븐 성향 메모 (2순위)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/users/me/oven/` | 내 오븐 메모 조회 | - | `{ ovenType, tempOffset, memo, updatedAt }` | ✅ |
| PUT | `/users/me/oven/` | 오븐 메모 저장(없으면 생성) | `{ ovenType: "컨벡션", tempOffset: 10, memo: "뒤쪽이 더 탐" }` | 저장된 값 | ✅ |

> `tempOffset`: 표기 온도 대비 실제 온도 차(℃). AI 분석 요청 시 서버가 자동으로 프롬프트에 포함.

### 3-1. 베이킹 취향 설문 (OVENOTE-190)

온보딩 1단계에서 받는 베이킹 경험·관심 베이킹. 두 항목 모두 건너뛸 수 있다. 본인만 보고, 공개 프로필에는 나오지 않는다.

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/users/me/baking-profile/` | 내 베이킹 취향 조회. 아직 설문을 보지 않았으면 빈 값 + `updatedAt: null` | - | `{ experience, experienceLabel, interests, updatedAt }` | ✅ |
| PUT | `/users/me/baking-profile/` | 저장(없으면 생성, 전체 교체). 빈 값으로 보내면 '건너뜀'으로 저장돼 `updatedAt`이 생김 | `{ experience: "regular", interests: ["쿠키·구움과자", "식사빵"] }` | 저장된 값 / 400 없는 `experience`·분류 | ✅ |

- `experience`: `first` 처음이에요 / `some` 몇 번 해 봤어요 / `regular` 꾸준히 굽고 있어요 / `confident` 자신 있어요 / `""` 답하지 않음. `experienceLabel`은 그 화면 문구
- `interests`: `GET /menus/`의 `group`(중분류) 이름 목록, 최대 20개. 공백·중복은 서버가 정리하고, 없는 분류가 있으면 400
- `updatedAt: null` = 설문을 한 번도 보지 않음(화면이 홈에서 한 번 안내). AI 반영(추천·분석·챗봇)은 AI 파트 작업

## 4. 메뉴 · 증상 태그 (필수, 기준 데이터)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/menus/` | 메뉴 목록 (마카롱, 식빵, 쿠키…). 분류표 순서(대분류 → 중분류 → 메뉴)로 41개 | - | `[{ menuId, name, category: "제과"\|"제빵"\|"기타", group: "쿠키·구움과자", imageUrl }]` | ❌ |
| GET | `/menus/{menuId}/symptoms/` | 메뉴별 실패 증상 태그 | - | `[{ symptomId, name: "피에 없음", description }]` | ❌ |
| GET | `/symptoms/` | 모든 메뉴의 증상 태그 (피드 '전체 메뉴'의 증상 필터용. 같은 이름이 여러 메뉴에 있으니 화면에서 이름으로 묶음) | - | `[{ symptomId, menuId, name }]` | ❌ |

> 메뉴·증상은 팀이 구축한 시드 데이터(유정 담당). 관리자용 CRUD는 범위 밖(가정).
- 증상 태그는 메뉴마다 6개 이상 + 맨 끝에 **`기타`**(목록에 없는 증상, 결과 메모로 설명). 두 목록 API 모두 메뉴 안에서 `기타`가 항상 마지막 (OVENOTE-177)
- `기타`는 AI 분석 주문서의 증상 이름 목록·사진 증상 후보, 극복 글 추천의 태그 겹침, 대시보드 '자주 만난 증상'에서 빠짐. `기타`만 고른 버전은 극복 글 추천이 없음

### 4-1. 기본 레시피 (ERD 6. Recipe)

팀 시드 22개 · YouTube 61개 · TheMealDB 106개(오븐 쓰는 것만) = 189개. 서버가 `manage.py load_recipes`로 적재(배포 때 자동). 베이킹 페이지를 시작할 때 '시작할 레시피'로 고르고, 재료·과정·굽기를 ver.1 작성 폼에 채워 씀.

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/recipes/` | 기본 레시피 목록. `menuId`(이 메뉴만), `q`(제목·메뉴 이름·출처 채널명, 50자). 팀 시드 → YouTube → TheMealDB 순. 화면은 한 쪽에 30·60·90개 | query + `page,size`(최대 90) | `{ items: [RecipeSummary], page, size, total }` | ❌ |
| GET | `/recipes/{recipeId}/` | 기본 레시피 상세 | - | `RecipeDetail` / 404 `RECIPE_NOT_FOUND` | ❌ |

```json
// RecipeSummary
{ "recipeId": 1, "menuId": 1, "menuName": "마카롱", "title": "기본 마카롱", "servings": "꼬끄 약 20쌍",
  "ovenTemp": 150, "bakeMinutes": 14, "ingredientCount": 4, "stepCount": 6,
  "sourceType": "seed", "sourceName": "OVENOTE 제공", "imageUrl": "", "verified": false }
// RecipeDetail = RecipeSummary + 아래 (재료·굽기는 VersionRequest와 같은 모양)
{ "ingredients": [ { "name": "아몬드가루", "amount": 100, "unit": "g" } ],
  "steps": ["아몬드가루와 슈가파우더를 함께 2번 체친다"],
  "bake": { "ovenTemp": 150, "bakeMinutes": 14, "restMinutes": 40, "restType": "건조" },
  "sourceUrl": "" }
```
- `sourceType`: `seed`(OVENOTE 제공) · `youtube` · `themealdb`. 화면에 `sourceName`과 `sourceUrl`(영상·원문 링크)로 출처를 꼭 표시(NF07)
- `menuId`·`menuName`: TheMealDB 레시피는 우리 메뉴와 안 맞으면 `null`
- `bake`: 굽기 정보가 없는 수집 레시피는 `null`. 값 일부만 `null`일 수도 있음
- 수집 데이터의 휴지 종류 '냉장'은 '휴지'로, '약간' 같은 양은 `amount: null, unit: "약간"`으로 맞춰 저장 → 그대로 버전 작성에 넣어도 검증 통과
- '이 레시피로 시작': 페이지를 만들 때 `POST /pages/`에 `baseRecipeId`를 함께 보냄(5장, OVENOTE-143). 별도 `/recipes/{id}/start` API는 두지 않음

### 4-2. 맞춤 레시피 추천 (OVENOTE-110·114)

내 최근 실패와 실력에 맞는 기본 레시피를 골라 줌. AI(LLM) 호출 없이 서버 규칙(레시피 난이도·핵심 기술 태그, OVENOTE-113)으로만 계산. 홈 '다음엔 이 레시피 어때요?' 영역에서 씀.

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/recipes/recommended/` | 나에게 맞춘 기본 레시피. 추천 점수 높은 순 | `size`(기본 4, 최대 8) | `{ items: [RecommendedRecipe] }` / 400 `size` 범위 밖 | ✅ |

```json
// RecommendedRecipe = RecipeSummary + 아래
{ "difficulty": "normal",   // easy(쉬움) · normal(보통) · hard(어려움)
  "reason": "피에 없음을 줄이는 마카로나주 연습 · 지금 실력에 맞는 보통 난이도" }
```
- 고르는 기준
  - 최근 베이킹 페이지 5개 중 아직 극복 못 한(별 5개 버전이 없는) 페이지의 메뉴·실패 증상 → 연습할 기술(증상과 이어진 기술을 메뉴 기본 기술보다 2배 무겁게)
  - 내 실력 = 극복한 페이지 수: 0개 쉬움 · 1~2개 보통 · 3개 이상 어려움
  - 점수 = 기술 겹침 0.6 + 난이도 맞음 0.3(같으면 1, 한 단계 위 0.6, 한 단계 아래 0.3) + 지금 도전 중인 메뉴 0.1
- 이미 `baseRecipeId`로 시작해 본 레시피는 빠짐. 한 메뉴에서 최대 2개, 같은 제목은 1개만
- 기록이 하나도 없는 새 사용자: 서로 다른 메뉴의 쉬운 레시피(팀 시드 먼저), `reason`은 `"새로 도전해 볼 쉬운 레시피"`
- `reason`은 ` · `로 이어진 1~2개 문장. 화면에서 나눠 보여 줘도 됨
- 결과는 저장하지 않고 부를 때마다 계산함 → 새 기록·별점이 쌓이면 바로 바뀜

## 5. 베이킹 페이지(시리즈) (필수)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| POST | `/pages/` | 페이지 생성 | `{ menuId, title: "나의 마카롱 도전기", coverImageUrl?, baseRecipeId? }` | 201 `PageDetail` | ✅ |
| GET | `/pages/{pageId}/` | 페이지 상세 + 버전 목록 (남이 보면 공개 버전만) | - | `PageDetail` (아래 예시) | ⭕ |
| PATCH | `/pages/{pageId}/` | 페이지 수정 | `{ title?, coverImageUrl? }` | 수정된 페이지 | ✅ 본인 |
| DELETE | `/pages/{pageId}/` | 페이지 삭제 (소속 버전 전체 삭제) | - | 204 | ✅ 본인 |
| POST | `/pages/{pageId}/cover/` | 커버 사진 올리기(교체) | multipart `image` (JPG·PNG, 10MB 이하) | `{ coverImageUrl }` | ✅ 본인 |
| DELETE | `/pages/{pageId}/cover/` | 커버 지우기 (올린 사진·커버 URL 모두) | - | 204 | ✅ 본인 |
| GET | `/users/me/pages/` | 내 페이지 목록 (비공개 포함) | `?page&size` | `{ items: [PageSummary] }` | ✅ |

```json
// PageDetail
{
  "pageId": 12, "title": "나의 마카롱 도전기",
  "menu": { "menuId": 1, "name": "마카롱" },
  "author": { "userId": 3, "nickname": "도연", "profileImageUrl": "..." },
  "coverImageUrl": "...", "hasCover": true,   // hasCover: 직접 정한 커버가 있으면 true, false면 최근 사진·메뉴 이미지 (v0.35)
  "baseRecipe": { "recipeId": 7, "title": "우유 마카롱", "sourceType": "youtube",
                  "sourceName": "한세 HANSE", "sourceUrl": "https://www.youtube.com/watch?v=..." },  // 기본 레시피로 시작 안 했으면 null
  "forkedFrom": { "versionId": 88, "authorNickname": "유정" },   // 포크 아니면 null
  "overcomeBadge": true,               // 성공한 기록(결과 만족 또는 별 5개)이 있으면 서버가 자동으로 true (13장)
  "firstTryBadge": false,              // 보이는 첫 기록부터 성공이면 true = '한 번에 성공', 아니면 '극복' (13장)
  "versions": [
    { "versionId": 101, "versionNo": 1, "isPublic": true, "thumbnailUrl": "...", "outcome": "fail", "rating": 2, "createdAt": "..." },
    { "versionId": 102, "versionNo": 2, "isPublic": false, "thumbnailUrl": "...", "outcome": "success", "rating": 5, "createdAt": "..." }
  ],
  "ingredientChanges": { "versionNos": [1, 2], "rows": [ ... ] },  // 버전별 재료 배합 변화(15장과 같은 형식). 보는 사람에게 보이는 버전만 (OVENOTE-168)
  "comparison": { ... }               // 저장된 비교 분석(8-2 형식). 없거나 남에게 비공개면 null
}
```

- `baseRecipeId`(선택, OVENOTE-143): '시작할 레시피'. 고른 메뉴의 레시피이거나 메뉴가 없는 레시피(TheMealDB 일부)만 됨 → 아니면 400 `{ baseRecipeId: ["고른 메뉴의 레시피가 아니에요."] }`. 만들 때만 정하고 `PATCH`로는 못 바꿈(`menuId`와 같음). 레시피가 지워지면 `baseRecipe: null`
- ver.1 재료·과정·굽기 채우기는 화면이 `GET /recipes/{id}/`로 함(서버가 버전을 대신 만들지 않음)
- 커버(`coverImageUrl`·`hasCover`, v0.35 OVENOTE-16): `hasCover`는 직접 정한 커버(올린 사진 또는 커버 URL)가 있는지. 올린 커버 사진 → `coverImageUrl`로 정한 주소 → 가장 최근 버전의 첫 사진(남에게는 공개 버전만) → 메뉴 기본 이미지 순. 커버는 한 가지만 남음: 사진을 올리면 예전 커버 URL을 비우고, `PATCH`로 `coverImageUrl`을 보내면(빈 값 포함) 올린 사진을 내림. 교체·삭제·페이지 삭제·회원 탈퇴 때 예전 사진 파일도 지움. 페이지 생성 화면은 `POST /pages/` 뒤에 이 API로 사진을 올림. 사진 올리기 제한(0장, 20회/분)에 함께 셈

## 6. 버전 게시글 (필수)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| POST | `/pages/{pageId}/versions/` | 버전 작성 (versionNo 자동 증가) | `VersionRequest` | 201 `{ versionId, versionNo }` | ✅ 본인 |
| GET | `/versions/{versionId}/` | 버전 상세 (저장된 AI 분석 포함) | - | `VersionDetail` | ⭕ (비공개는 본인만) |
| PUT | `/versions/{versionId}/` | 버전 수정. 분석 입력값이 바뀌면 `analysisStale=true` → 재분석 가능 | `VersionRequest` | 수정된 버전 | ✅ 본인 |
| PATCH | `/versions/{versionId}/visibility/` | 공개/비공개 전환 (재분석 영향 없음) | `{ isPublic: true }` | `{ isPublic }` | ✅ 본인 |
| DELETE | `/versions/{versionId}/` | 버전 삭제 | - | 204 | ✅ 본인 |
| POST | `/images/` | 사진 업로드 (게시글 작성 전 먼저 업로드) | multipart `images[]` (최대 5장) | `[{ imageId, url }]` | ✅ |

```json
// VersionRequest
{
  "ingredients": [ { "name": "아몬드가루", "amount": 100, "unit": "g" }, { "name": "흰자", "amount": 70, "unit": "g" } ],
  "steps": [ "머랭을 단단하게 올린다", "마카로나주 40회", "건조 30분" ],
  "bake": { "ovenTemp": 150, "bakeMinutes": 14, "restMinutes": 30, "restType": "건조" },
  "environment": { "temperature": 21.5, "humidity": 65, "source": "KMA" },   // 날씨 API로 채운 뒤 수정하면 source="USER"
  "goal": "쫀득한 꼬끄, 매끈한 윗면, 피에 있음",
  "outcome": "fail",                         // 결과: fail 실패 / partial 잘 됐지만 아쉬움 / success 만족. 선택, 기본 fail
  "symptomIds": [3, 5],                       // fail이면 1개 이상 필수, partial이면 선택, success면 비워야 함
  "symptomText": "피에가 안 생기고 속이 비었음", // 결과 메모. fail·partial이면 필수, success면 선택(잘 된 비결)
  "additionalInfo": null,                   // 되묻기 답변이 붙는 '추가 정보' (직접 수정도 가능)
  "rating": 2,                              // 사용자 자기평가 별점 1~5, 선택(null 가능)
  "imageIds": [501, 502],                   // 최대 5장 (AI 분석에는 앞 3장까지만 사용)
  "isPublic": true
}
```

```json
// VersionDetail (VersionRequest 필드 + 아래)
{
  "versionId": 101, "pageId": 12, "versionNo": 1,
  "author": { "userId": 3, "nickname": "도연" },
  "symptoms": [ { "symptomId": 3, "name": "피에 없음" } ],
  "images": [ { "imageId": 501, "url": "..." } ],
  "likeCount": 12, "commentCount": 4, "isLiked": false,
  "analysis": { ... } ,        // 저장된 AI 분석 결과(8-1 형식), 없으면 null. 되묻기는 저장 안 하므로 여기 안 나옴
  "analysisStale": false,      // 분석 이후 분석 입력값이 수정됐으면 true → '재분석' 버튼 노출
  "createdAt": "...", "updatedAt": "..."
}
```

## 7. 날씨 자동 입력 (필수)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/weather/current/?lat=37.50&lon=127.04` | 현재 기온·습도 (기상청 초단기실황, 서버가 위경도→격자 변환 후 호출) | query | `{ temperature: 21.5, humidity: 65, baseTime: "2026-12-11T10:00+09:00", source: "KMA" }` | ✅ |

> 프론트가 브라우저 위치 권한으로 위경도를 받아 호출. 거부 시 `lat`·`lon`을 둘 다 빼고 호출하면 서버가 기본 지역(서울)으로 조회. 기상청 키는 서버에만 보관.
> - 에러: `400` lat·lon 중 하나만 보냄 / 형식 오류, `400 LOCATION_OUT_OF_RANGE` 기상청 격자 밖 위치, `502 WEATHER_UNAVAILABLE` 기상청 호출 실패 → 프론트는 기온·습도 직접 입력으로 전환
> - 정각 자료가 아직 없으면 서버가 한 시간 전 자료로 재시도(`baseTime`으로 확인). 같은 격자·기준 시각은 10분 캐시, 사용자당 30회/분 제한

## 8. AI 분석 (필수: 버전 분석 / 2순위: 비교 분석)

AI 분석 버튼은 2개이고 따로 동작해요. 모델은 서버 환경변수(`ANALYSIS_MODEL`, 기본 `gpt-4o-mini`)로 정하며, 둘 다 LLM 1회 호출로 끝나요(tool calling 없음).

### 8-1. 버전 분석 (해당 버전만)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| POST | `/versions/{versionId}/analysis/` | 분석 요청 버튼. **그 버전만** 분석(이전 버전 안 봄). 분석이 없거나 `analysisStale=true`일 때만 실행 | - | 201 `{ type: "result", ... }` (저장) **또는** 200 `{ type: "question", questions }` (저장 안 함) | ✅ 본인 |
| POST | `/versions/{versionId}/analysis/answers/` | 되묻기 답변. 답변을 글의 `additionalInfo`에 붙이고(글 수정 취급) 바로 재분석 | `{ answers: ["뿔이 꼿꼿이 섬", "바닥 안 쳤음"] }` | 201 `{ type: "result", ... }` (항상 결과, 저장) | ✅ 본인 |
| GET | `/versions/{versionId}/analysis/` | 저장된 분석 조회 | - | `AnalysisResult` (없으면 404) | ⭕ (비공개 글은 본인만) |

- 입력: 레시피·굽기·환경·목표·증상·추가 정보 + **오븐 성향 메모**(실제 온도로 환산) + 사진(앞 2장, 저화질) + 지식자료 RAG. 서버가 자동으로 모음
- 증상 태그나 서술이 비어 있으면 **400 `SYMPTOM_REQUIRED`** (결과가 `partial`이면 서술만 있으면 됨, 주문서에 "실패 아님"을 적어 큰 변경을 줄임)
- 결과가 `success`(만족)인 기록은 **400 `OUTCOME_SUCCESS`** (고칠 점이 없어 분석하지 않음)
- 글 내용 해시(`contentHash`: 레시피·굽기·환경·목표·증상·추가 정보·사진 ID)가 저장된 분석과 같으면 **409 `ANALYSIS_ALREADY_EXISTS`** + 기존 결과 반환 (재생성 X). 응답: `{ code, message, analysis: AnalysisResult }`. 공개 여부·별점 변경은 해시에 안 들어감
- 같은 버전 분석이 이미 진행 중이면 **409 `ANALYSIS_IN_PROGRESS`** (더블클릭 방지)
- 되묻기는 **연속 1회까지**. 질문은 최대 3개(현재 프롬프트는 1개만 냄). 답변은 추가 정보 끝에 `AI 질문 답변: 답1 / 답2` 한 줄로 붙음
- 답변 뒤에도 AI가 또 물으면 되묻기를 반복하지 않고 `isGuess: true` 결과로 저장: `cause`는 "기록만으로는 원인을 하나로 좁히기 어려워요.", `improvements`에 다음 기록에 적을 내용(질문)
- LLM 호출 실패(1회 재시도 후) 또는 답 모양이 틀리면 **502 `LLM_ERROR`**, 저장 안 함 → 다시 요청 가능
- 분석 요청·답변은 사용자당 **10회/분** 제한(GMS 크레딧 보호)
- `sources`는 RAG로 찾은 참고자료. `id`는 순번(`R1`…), `title`은 본문 앞 40자
- `photos`(OVENOTE-92): AI가 실제로 함께 본 사진 `[{ imageId, url }]`(버전 사진과 같은 모양). 글의 앞 2장 중 열 수 있었던 것만, 보낸 순서대로. 지금도 글에 남아 있는 사진만 보여 주고, 이 필드가 생기기 전에 한 분석은 `[]`. 사진별 소견(`imageFindings`)은 v0.2에서 빠졌고 사진은 입력으로만 씀
- `photoSymptoms`(OVENOTE-195): 사진에서만 보인 증상 이름 목록(최대 2개). 이 메뉴 증상 태그 이름 중 사용자가 고르지 않은 것만. 사진이 없거나 따로 보인 게 없으면 `[]`, 이 필드가 생기기 전에 한 분석도 `[]`. 화면은 사진과 함께 '사진에서 보인 증상' 태그로 표시(OVENOTE-97). 원인 문장 끝의 "사진에서는 태그에 없는 '…'도 보여요."는 그대로 둠. 되묻기 뒤 추정 결과에도 유지, `LLM_MOCK`은 사진이 있으면 태그 안 고른 메뉴 증상 1개
- `recommendations`(OVENOTE-119): 같은 실패를 극복한 남의 공개 글 최대 3개. LLM·임베딩 없이 분석 결과를 저장할 때 계산
  - 후보: 같은 메뉴 · 증상 태그가 하나 이상 겹침 · 공개 버전 · 남의 페이지 · 극복 완료 페이지(공개 버전 중 별 5개)
  - `similarity`(0~1) = 증상 태그 겹침(자카드) 70% + 증상 설명 글자 2-gram 유사도 30%. 페이지당 가장 비슷한 버전 1개
  - 저장은 `{versionId, similarity}` 스냅샷, 조회할 때마다 지금도 공개·극복 완료인 글만 최신 정보로 채움(비공개·삭제·탈퇴·극복 해제된 글은 빠짐)
  - 11장 임베딩 검색이 생기면 글자 유사도를 임베딩 유사도로 바꿀 예정
- 개발용 목 모드: 서버 환경변수 `LLM_MOCK=result`(항상 결과) / `question`(처음엔 되묻기, 답변 뒤 결과) → GMS를 부르지 않고 `[테스트 응답]` 고정 응답, `model: "mock"`

```json
// AnalysisResult (type=result, 저장·고정 표시. 화면은 summary 한 문단, 근거(sources·photos)는 접어서)
{
  "analysisId": 900, "versionId": 101, "type": "result",
  "summary": "습도 65%에서 건조 30분이 짧아 표면 막이 안 생겨 피에가 형성되지 않음. 다음번에는 ‘건조 시간을 30분 → 45~60분으로 늘리기’부터 바꿔서 해 보고, 그래도 아쉬우면 ‘오븐 실제 온도가 160℃이므로 표기 온도를 150 → 140℃로 낮추기’도 해 보는 걸 추천드려요!",
                                                      // 원인 + 다음 시도를 이은 한 문단 (OVENOTE-170). 서버가 cause·improvements·isGuess로 만듦
  "cause": "습도 65%에서 건조 30분이 짧아 표면 막이 안 생겨 피에가 형성되지 않음",
  "improvements": [
    "건조 시간을 30분 → 45~60분으로 늘리기",
    "오븐 실제 온도가 160℃이므로 표기 온도를 150 → 140℃로 낮추기"
  ],
  "isGuess": false,                                   // 근거 부족 상태에서 낸 추정이면 true → '추정' 표시
  "sources": [ { "id": "R1", "title": "마카롱 피에가 생기지 않는 주된 원인은 건조 부족으로…" } ],
  "recommendations": [                                 // 같은 실패를 극복한 공개 글 상위 3개 (LLM 미사용, 11장 검색 로직)
    { "versionId": 230, "versionNo": 2, "pageId": 41, "pageTitle": "빵순의 마카롱 연구", "authorNickname": "빵순",
      "menuName": "마카롱", "symptoms": ["피에 없음"], "similarity": 0.86, "solvedInVersionId": 233 }
  ],
  "photos": [ { "imageId": 501, "url": "https://.../media/versions/2026/12/a1b2.jpg" } ],  // AI가 함께 본 사진 (앞 2장)
  "photoSymptoms": [ "꼬끄 갈라짐" ],                 // 사진에서만 보인 증상 (태그에 없는 메뉴 증상, 최대 2개)
  "model": "gpt-4o-mini", "promptVersion": "analysis-v1", "createdAt": "..."
}
// 되묻기 (type=question, 저장 안 함 → 분석 카드 자리에 질문 + 입력칸 표시)
{
  "type": "question",
  "questions": [ "머랭을 어느 정도까지 올렸나요? (뿔이 휘는 정도/꼿꼿이 서는 정도)", "팬닝 후 바닥을 쳐서 기포를 뺐나요?" ]
}
```

### 8-2. 비교 분석 (시리즈의 모든 버전)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| POST | `/pages/{pageId}/comparison/` | 비교 분석 버튼. 시리즈의 **모든 버전**(비공개 포함)의 변화표를 서버가 계산해 분석, 저장 | `{ isPublic?: true }` | 201 `Comparison` | ✅ 본인 |
| GET | `/pages/{pageId}/comparison/` | 저장된 비교 분석 조회 (남에게는 `isPublic=true`일 때만) | - | `Comparison` (없으면 404) | ⭕ |
| PATCH | `/pages/{pageId}/comparison/visibility/` | 비교 결과 공개 여부 변경 | `{ isPublic }` | `{ isPublic }` | ✅ 본인 |

- 버전이 2개 미만이면 **400 `NOT_ENOUGH_VERSIONS`**
- 비공개 버전이 하나라도 섞여 있으면 `isPublic` **필수**(없으면 400 `VISIBILITY_REQUIRED` → FE가 "비교 결과 공개할까요?" 선택창 표시). 전부 공개 버전이면 생략 시 공개
- 저장된 결과 이후 **새 버전이 추가되지 않았으면** **409 `COMPARISON_UP_TO_DATE`** + 기존 결과. 새 버전이 생기면(`버전 수 > coveredVersionCount`) 재비교 가능
- 변화표 입력값: 재료 g, 오븐 실제 온도, 시간, 휴지/건조, 기온·습도, 증상 태그, **별점**

> 구현(OVENOTE-158):
> - 검사 순서: 볼 수 없는 페이지 404 `PAGE_NOT_FOUND` → 남의 페이지 403 `NOT_PAGE_OWNER` → `isPublic` 형식 400 `{ isPublic: [...] }` → 400 `NOT_ENOUGH_VERSIONS` → 409 `COMPARISON_UP_TO_DATE` → 400 `VISIBILITY_REQUIRED` → AI 호출
> - **재비교 판단은 개수 대신 버전 id 집합**(ERD 12 권장): 저장된 `versionIds`와 지금 버전 id 집합이 다르면 재비교 가능. 그래서 "하나 지우고 하나 추가"도 재비교됨. 재비교하면 같은 결과(`comparisonId`)를 덮어쓰고 `createdAt`도 새 시각
> - `canRecompare`는 **페이지 주인에게만** 계산(남에게는 늘 `false`, 비공개 버전이 새로 생겼는지 드러내지 않게). 버전이 2개 미만이 되면 `false`
> - 같은 페이지를 동시에 두 번 요청하면 409 `ANALYSIS_IN_PROGRESS`, AI 실패(1회 재시도 후)는 502 `LLM_ERROR`(저장 안 함). 요청 제한은 버전 분석과 같은 `ai_analysis` 10회/분
> - GET: 결과가 없거나, 남이 볼 때 `isPublic=false`면 404 `COMPARISON_NOT_FOUND`. PATCH도 결과가 없으면 404 `COMPARISON_NOT_FOUND`
> - `PageDetail.comparison`(5장)도 같은 규칙으로 채움(없거나 남에게 비공개면 `null`)
> - 응답에 `promptVersion` 추가. `LLM_MOCK`이면 GMS를 부르지 않고, 코드가 계산한 바뀐 점으로 `[테스트 응답]` 문장을 만듦(`model: "mock"`)

```json
// Comparison
{
  "comparisonId": 77, "pageId": 12,
  "versionIds": [101, 102, 103], "coveredVersionCount": 3,
  "canRecompare": false,                         // 새 버전이 추가돼 재비교 가능하면 true
  "effectiveChanges": [ "ver1→ver2 건조 30→50분: '피에 없음' 해소, 별점 2→4" ],
  "ineffectiveChanges": [ "ver2→ver3 아몬드가루 100→110g: 변화 없음" ],
  "nextSuggestion": [ "오븐 온도 150→145℃로 윗면 갈변 줄이기" ],
  "isPublic": true, "model": "gpt-4o-mini", "promptVersion": "comparison-v2", "createdAt": "..."
}
```

## 9. 버전 비교 화면 (2순위)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/pages/{pageId}/compare/?versionIds=101,102,103` | 선택 버전들을 나란히 비교 (바뀐 필드 목록 포함, 별점 그래프용 데이터). AI 호출 없음 | query | `Compare` (아래) | ⭕ |

> 구현(OVENOTE-101):
> - `versionIds`: 같은 페이지의 버전 id **2~4개**를 쉼표로(중복은 한 번만). 개수·형식이 틀리면 400 `{ versionIds: [...] }`
> - 볼 수 없는 페이지 404 `PAGE_NOT_FOUND`. 다른 페이지의 버전이나 **남의 비공개 버전**이 섞이면 404 `VERSION_NOT_FOUND` (비공개 버전은 본인만 포함)
> - `versions`는 요청 순서와 상관없이 **버전 번호 순**
> - `diffFields`: 고른 버전 사이에 값이 하나라도 다른 칸. 재료는 이름별(`ingredients.설탕`, 한 버전에만 있어도 바뀐 것), 그 밖에 `bake.ovenTemp`·`bake.bakeMinutes`·`bake.restMinutes`·`bake.restType`·`environment.temperature`·`environment.humidity`·`steps`·`goal`·`symptoms`·`rating`. 기온·습도도 문턱값 없이 값이 다르면 바뀐 것(8-2 AI 비교 분석의 변화표와 다름)
> - `ratings`: 별점 추이 그래프용. 고른 버전만이 아니라 **요청한 사람이 볼 수 있는 이 페이지의 모든 버전**(Figma v2 · compare는 2개를 비교하면서 그래프는 ver.1~3을 보여 줌)

```jsonc
// Compare
{
  "versions": [
    { "versionId": 101, "versionNo": 2, "isPublic": true, "thumbnailUrl": "https://.../a.jpg",
      "ingredients": [{ "name": "설탕", "amount": 90, "unit": "g" }], "steps": ["..."],
      "bake": { "ovenTemp": 170, "bakeMinutes": 12, "restMinutes": 20, "restType": "휴지" },
      "environment": { "temperature": 22.5, "humidity": 60, "source": "KMA" },   // 없으면 null
      "goal": "덜 퍼지게", "symptoms": [{ "symptomId": 3, "name": "너무 퍼짐" }], "symptomText": "...",
      "rating": 3, "createdAt": "..." }
  ],
  "diffFields": ["ingredients.설탕", "bake.restMinutes", "rating"],
  "ratings": [{ "versionId": 100, "versionNo": 1, "rating": 2 }, { "versionId": 101, "versionNo": 2, "rating": null }]
}
```

## 10. 피드 · 하트 · 댓글 (필수)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/feed/?type=all&category=제과&group=쿠키·구움과자&menuId=1&symptomIds=3,5&q=퍼짐&sort=latest` | 공개 피드(Figma explore). 아래 쿼리 표 참고. 화면은 한 쪽에 30·60·90개 | query + `page,size`(최대 90) | `{ items: [FeedItem], page, size, total }` | ⭕ (following은 ✅) |
| POST | `/versions/{versionId}/likes/` | 하트. 이미 눌렀어도 200 | - | `{ isLiked: true, likeCount }` | ✅ |
| DELETE | `/versions/{versionId}/likes/` | 하트 취소. 안 눌렀어도 200 | - | `{ isLiked: false, likeCount }` | ✅ |
| GET | `/versions/{versionId}/comments/` | 댓글 목록 (오래된 순) | `?page&size` | `{ items: [Comment], page, size, total }` | ⭕ |
| POST | `/versions/{versionId}/comments/` | 댓글 작성 (앞뒤 공백 제거 후 1~500자) | `{ content }` | 201 Comment | ✅ |
| PATCH | `/comments/{commentId}/` | 댓글 수정 | `{ content }` | Comment | ✅ 본인 |
| DELETE | `/comments/{commentId}/` | 댓글 삭제 | - | 204 | ✅ 본인 |

**피드 쿼리**

| 이름 | 값 | 설명 |
|---|---|---|
| `type` | `all`(기본) \| `following` | `following`은 로그인 필요(없으면 401 `AUTH_REQUIRED`), 내가 팔로우한 사람의 글만 |
| `sort` | `latest`(기본) \| `popular` | `popular` = 하트 많은 순, 같으면 최신순 |
| `category` | `제과` \| `제빵` \| `기타` | 대분류 필터(OVENOTE-166·172). 메뉴를 고르지 않아도 그 분류의 기록만. `group`·`menuId`와 함께 오면 모두 맞아야 함. 다른 값은 400 |
| `group` | `/menus/`의 `group` | 중분류 필터(OVENOTE-172). 예: `쿠키·구움과자`, `식사빵`. 없는 값이면 빈 결과, 빈 값은 필터 없음 |
| `menuId` | 정수 | 메뉴(소분류) 필터 |
| `symptomIds` | `3,5` | 증상 태그 중 **하나라도** 붙은 버전 (최대 30개) |
| `q` | 50자 이내 | 페이지 제목·메뉴 이름·증상 태그 이름·증상 설명 부분 검색 |

```json
// FeedItem (피드 단위 = 공개된 버전 글, 로그인하면 내 글은 빠짐)
{ "versionId": 102, "pageId": 12, "versionNo": 3, "pageTitle": "조금 덜 달게, 초코칩 쿠키",
  "menuId": 1, "menuName": "초코칩 쿠키",
  "author": { "userId": 3, "nickname": "도연", "profileImageUrl": null },
  "thumbnailUrl": "http://.../media/...jpg", "symptoms": ["너무 퍼짐"],
  "resultText": "단맛이 더 편안해졌어요",
  "changes": [{ "field": "ingredient", "label": "설탕", "before": 80, "after": 70, "unit": "g" }],
  "rating": 4, "likeCount": 12, "commentCount": 4, "isLiked": false, "isBookmarked": false,
  "overcomeBadge": true, "createdAt": "..." }

// Comment
{ "commentId": 7, "versionId": 102, "author": { "userId": 5, "nickname": "버터노트", "profileImageUrl": null },
  "content": "저도 건조 시간 늘려 볼게요", "createdAt": "...", "updatedAt": "...", "isMine": false }
```

- `changes`: 같은 페이지의 **바로 앞 공개 버전** 대비 바뀐 값(16장 `RecipeChange`와 같은 형식). 비공개 버전은 건너뛰고, 앞 공개 버전이 없으면 `[]`
- `isBookmarked`: 북마크가 페이지 단위라 같은 페이지의 다른 버전 카드에도 같이 표시. `overcomeBadge`: 페이지의 공개 버전 중 별 5개가 있으면 true
- 볼 수 없는 버전(남의 비공개·없음)에 하트·댓글은 404 `VERSION_NOT_FOUND`, 그런 버전의 댓글 수정·삭제는 404 `COMMENT_NOT_FOUND`
- 남의 댓글 수정·삭제는 403 `NOT_COMMENT_OWNER` (버전 작성자도 남의 댓글은 못 지움)
- 댓글 작성은 사용자당 20회/분 (429)
- 버전 상세(6장)의 `likeCount`·`commentCount`·`isLiked`도 실제 값으로 내려감

## 11. "나도 같은 실패" 검색 (3순위, RAG)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/search/similar-failures/?q=속이 빔&menuId=1&symptomIds=3,5&overcomeOnly=true` | 글로 찾기. 메뉴·증상 태그·극복 여부로 거른 뒤 뜻이 비슷한 순 | query + `page,size` | `SimilarFailureList` | ⭕ (로그인하면 내 글 제외) |
| POST | `/versions/{versionId}/similar/` | **내** 기록과 비슷한 남의 실패 (같은 메뉴에서). 비공개 내 기록도 가능 | `{ overcomeOnly?: false }` + query `page,size` | `SimilarFailureList` | ✅ |

```json
{
  "items": [{
    // FeedItem(10장)과 같은 필드 + 아래 2개
    "versionId": 230, "pageId": 41, "versionNo": 2, "pageTitle": "빵순의 마카롱 연구", "menuName": "마카롱",
    "author": { "userId": 5, "nickname": "빵순", "profileImageUrl": null },
    "symptoms": ["피에 없음"], "resultText": "피에가 안 생기고 납작했어요", "overcomeBadge": true, "…": "…",
    "similarity": 0.87,           // 0~1, 1에 가까울수록 비슷
    "solvedInVersionId": 232      // 그 페이지에서 극복한(별 5개) 첫 공개 버전. 극복 전이면 null
  }],
  "page": 1, "size": 20, "total": 7,
  "method": "meaning"             // meaning: 임베딩 검색 / text: 글자 비교로 대신함(아래)
}
```

- `q`: 필수, 100자. `symptomIds`는 하나라도 겹치면 포함. 결과는 비슷한 순 **상위 30개까지**(`total` ≤ 30), **페이지(시리즈)당 가장 비슷한 버전 1개**(극복 글 추천과 같은 규칙)
- 검색 대상: 남의 **공개** 버전, 탈퇴하지 않은 사람 글만. 찾은 뒤 DB에서 지금도 공개인지 다시 확인
- 임베딩: `text-embedding-3-small`(지식자료 Chroma와 같은 모델). 공개 버전을 저장·수정할 때 서버가 색인(OVENOTE-79, `SIMILAR_INDEX_ENABLED`가 켜져 있을 때). 임베딩할 글 = 메뉴 + 증상 태그 + 증상 설명(+ 추가 정보 앞 200자)
- 크레딧: GET은 검색어 임베딩 1번. POST는 이미 색인된 내 글이면 저장된 좌표를 다시 써서 0번(비공개 글 등 색인에 없으면 1번)
- `method: "text"`: 색인이 꺼져 있거나(`SIMILAR_INDEX_ENABLED` 꺼짐 · `LLM_MOCK`) 임베딩 검색이 실패하면 글자(2-gram) 비교로 대신해요. GET은 검색어 조각이 글에 들어 있는 비율(0.3 이상), POST는 두 글의 자카드(0.05 이상)
- 요청 제한: 두 API 합쳐 사용자(비로그인은 IP)당 `20/min` → `429`
- 에러: `400` q 없음·100자 초과·symptomIds 형식, POST `404 VERSION_NOT_FOUND` 남의 글·없는 글
- 버전 분석 결과의 `recommendations`(8-1, 극복 글 추천)도 같은 임베딩 검색을 써요

## 12. 레시피 포크 (3순위)

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| POST | `/versions/{versionId}/fork/` | 남의 공개 버전에서 내 새 페이지 생성 (메뉴는 원본과 같음, 출처 저장). ver.1은 만들지 않음 | `{ title?: "유정님 마카롱 따라하기" }` | 201 `PageDetail` (`forkedFrom: { versionId, authorNickname }`) | ✅ |
| GET | `/versions/{versionId}/forks/` | 이 버전을 포크한 페이지 목록 (요청한 사람이 볼 수 있는 페이지만, 최신순) | `?page&size` | `{ items: [PageSummary], page, size, total }` | ⭕ |

- `title`을 비우면 `"{원본 작성자 닉네임}님 {메뉴} 따라하기"` (100자까지)
- **ver.1 초안은 서버가 만들지 않음** (OVENOTE-126): 버전은 증상·결과 메모가 필수라 굽기 전에는 만들 수 없음. 기본 레시피로 시작(5장 `baseRecipeId`)과 같이, 화면이 `GET /versions/{id}/`로 원본의 재료·과정·굽기만 ver.1 작성 폼에 채움(증상·사진·별점·분석은 안 가져옴)
- 에러: 남의 비공개·없는 버전 404 `VERSION_NOT_FOUND`, 내 버전 400 `CANNOT_FORK_OWN`
- 원본 버전이 비공개로 바뀌거나 삭제되면 `forkedFrom.versionId`는 `null`(링크만 숨김), `authorNickname`은 가져올 때의 닉네임으로 유지

## 13. 극복 완료 · 한 번에 성공 배지 (3순위)

별도 API 없음. 시리즈에 **성공한 기록(결과 `success` 또는 별점 5개)이 하나라도 있으면** 서버가 `overcomeBadge=true`로 자동 표시하고, 결과·별점을 바꾸거나 그 버전을 지우면 자동으로 해제해요. 그중 **보이는 첫 기록부터 성공**이면 `firstTryBadge=true`('한 번에 성공'), 실패·아쉬움을 거쳐 성공했으면 `false`('극복 완료'). `PageDetail`, `PageSummary`, `FeedItem`, 레시피북, 검색 결과에 두 필드가 같이 내려가요. 극복 글 추천·'나도 같은 실패' 검색의 '극복한 기록만'도 같은 기준이고, `success` 기록은 실패 글이 아니라서 '나도 같은 실패' 검색 후보에서 빠져요 (OVENOTE-179).

## 14. 베이킹 챗봇 (2순위)

내 기록(공개·비공개 전부) + 지식자료(NCS, BCcampus 재료 교재, 증상 시드) + 오븐 성향 메모만 참고하고, **남의 글은 보지 않아요.** 서버 도구 조회는 모두 `author = 로그인 사용자`로 고정돼요.

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| POST | `/chat/sessions/` | 새 대화 시작. 내 버전 화면에서 열면 `versionId`를 보내 "굽는 중" 모드(그 글 정보 자동 포함, 3문장 이내 답변) | `{ versionId?: 101 }` | 201 `{ sessionId, versionId, createdAt }` | ✅ |
| GET | `/chat/sessions/` | 내 대화 목록 (최근에 이야기한 순). `saved=true`면 저장한 대화만(저장한 순) | `?page&size&saved` | `{ items: [{ sessionId, title, versionId, lastMessageAt, summary, savedAt }], page, size, total }` | ✅ |
| GET | `/chat/sessions/{sessionId}/messages/` | 대화 기록 (오래된 순) | `?page&size` | `{ items: [{ messageId, role: "user"\|"assistant", content, sources, createdAt }], page, size, total }` | ✅ 본인 |
| POST | `/chat/sessions/{sessionId}/messages/` | 메시지 전송 → **SSE 스트림** 응답 | `{ content: "지금 윗면이 갈라지는데 온도 낮출까?" }` | `text/event-stream` (아래) | ✅ 본인 |
| GET | `/chat/sessions/{sessionId}/` | 대화 1개 (목록 한 줄과 같은 모양). 기록 화면이 저장한 요약을 다시 읽을 때 (OVENOTE-164) | - | 200 `{ sessionId, title, versionId, lastMessageAt, summary, savedAt }` | ✅ 본인 |
| DELETE | `/chat/sessions/{sessionId}/` | 대화 삭제 (메시지도 함께) | - | 204 | ✅ 본인 |
| POST | `/chat/sessions/{sessionId}/save/` | 대화 저장: AI가 2~3문장으로 요약해 대시보드에 남김 (OVENOTE-161) | - | 200 `ChatSaved` | ✅ 본인 |
| DELETE | `/chat/sessions/{sessionId}/save/` | 저장 취소(대시보드에서 빼기). 대화는 지우지 않음 | - | 204 | ✅ 본인 |
| POST | `/chat/sessions/{sessionId}/record-draft/` | 대화로 기록하기: 대화에서 정한 바꿀 값(굽기·재료)을 기준 버전과 비교해 제안 (OVENOTE-164) | `{ pageId?: 12 }` | 200 `ChatDraft` | ✅ 본인 |
| POST | `/chat/sessions/{sessionId}/record-page/` | 대화로 기록할 베이킹 페이지 찾기·만들기: 대화에 나온 메뉴 하나로 진행 중 페이지에 이어 쓰거나 새로 만듦 (OVENOTE-200, v0.39) | `{ menuId?: 1 }` | 200·201 `ChatRecordPage` | ✅ 본인 |

```
// SSE 응답 형식
event: delta
data: {"text": "지금 바로 "}

event: delta
data: {"text": "온도를 10℃ 낮추세요. ..."}

event: meta
data: {"messageId": 5012, "sources": [{"id": "N3", "title": "NCS 제과 - 머랭"}], "usedTools": ["search_baking_knowledge"]}

event: done
data: {}

// 실패 시 (delta가 몇 개 온 뒤에 올 수도 있음 → 화면은 받은 글을 버리고 에러를 보여 줌)
event: error
data: {"code": "LLM_ERROR", "message": "몽실이가 답하지 못했어요. 잠시 뒤 다시 보내 주세요."}
```

- `title`은 첫 질문 앞 40자(넘으면 `…`). 질문 전에는 빈 문자열
- 질문과 답은 **답이 끝까지 온 뒤에 함께 저장**해요. `error`가 오거나 중간에 연결이 끊기면 질문도 저장하지 않아요(다시 보내면 됨)
- "굽는 중" 모드가 아니어도 오븐 메모와 이 대화의 최근 6턴은 항상 참고해요
- 버전이 지워지면 대화는 남고 `versionId`만 `null`
- `content`는 1~1000자(앞뒤 공백 제거)
- 1일 제한: **오늘(KST 0시부터) 받은 답 수**가 `CHAT_DAILY_LIMIT`(기본 30, 서버 설정) 이상이면 **429** `{ code: "CHAT_LIMIT_EXCEEDED", message, limit, resetAt }`. 실패한 요청은 세지 않음
- 에러:
  - 404 `VERSION_NOT_FOUND`: 없는 버전, 남의 비공개 버전
  - 403 `NOT_VERSION_OWNER`: 남의 공개 버전으로 대화 시작
  - 404 `CHAT_SESSION_NOT_FOUND`: 없는 대화, 남의 대화
  - 409 `CHAT_IN_PROGRESS`: 같은 대화에서 앞 질문의 답이 아직 오는 중
  - 400: `content` 누락·길이 초과 (필드 에러)
- 도구 호출(OVENOTE-106·107): AI가 고르면 서버가 `search_baking_knowledge`(지식 검색) · `get_my_bake_history`(내 지난 기록) · `get_my_version_detail`(내 버전 상세) · `get_current_weather`(날씨)를 실행하고 다시 물어요(최대 2라운드). 쓴 도구는 `usedTools`, 지식 검색으로 찾은 자료는 `sources`에 담겨요. 도구를 쓰지 않은 답은 둘 다 `[]`
- 사진 첨부는 미정이라 요청에 넣지 않음(추가 시 `imageId` 1장, detail low)

> 대화 저장 (OVENOTE-161, 12/21 결정):
> - 챗봇 화면을 **나가면 대화가 초기화**돼요(화면이 지난 대화를 다시 불러오지 않음). 남기고 싶으면 **저장**하고, 저장한 대화만 요약과 함께 대시보드(15장 `savedChats`)에 보여요
> - 저장하지 않은 대화도 서버에서는 지우지 않아요. 1일 제한을 **저장된 답 수**로 세기 때문(지우면 나갔다 들어와 제한을 피할 수 있음)
> - 요약: GMS 1회(`feature: "summary"`, 실패 시 1회 재시도). 대화의 마지막 30개 메시지(각 400자까지)를 보내고, 답은 `{ title(20자 안으로 요청, 40자까지 저장), summary(2~3문장, 300자까지) }`. 저장하면 `title`이 AI가 정한 주제로 바뀜. `LLM_MOCK`이면 GMS 없이 `[테스트 요약]`
> - 저장한 뒤 새 메시지가 없으면 AI를 다시 부르지 않고 저장된 요약을 그대로 줘요. 새 메시지가 있으면 다시 요약해 덮어써요
> - 요청 제한: 버전 분석과 같은 `ai_analysis` 10회/분
> - 에러: 404 `CHAT_SESSION_NOT_FOUND`(없는·남의 대화), 400 `CHAT_EMPTY`(메시지가 없음), 409 `CHAT_SAVE_IN_PROGRESS`(같은 대화 저장 중), 502 `LLM_ERROR`(요약 실패, 저장 안 함)

```json
// ChatSaved
{ "sessionId": 31, "title": "마카롱 피에가 안 생길 때",
  "summary": "피에가 안 생겨 건조 시간을 물었고, 몽실이는 30분에서 50분으로 늘려 보라고 했어요. 다음에는 오븐 온도를 150℃로 유지해 볼 거예요.",
  "versionId": 101, "messageCount": 6, "savedAt": "2026-12-21T11:40:00+09:00" }
```

> 대화로 기록하기 (OVENOTE-164·165, 12/21 결정):
> - 챗봇 화면의 [이 대화로 기록하기] → 화면이 대화를 먼저 저장(`save/`)하고 새 버전 작성 화면으로 넘어가요. 작성 화면은 요약을 보여 주고 이 API로 **바꿔 볼 값 제안**을 받아요
> - 제안은 **저장하지 않고, 입력칸에 바로 넣지도 않아요.** 화면이 "이전 값 → 바꿀 값 + 이유"로 보여 주고, 사용자가 눌러야 칸에 들어가요(AI가 숫자를 잘못 뽑아도 기록이 틀어지지 않게)
> - 기준 버전: `pageId` 페이지의 최근 버전(내 페이지만, 버전이 없으면 `null` = 첫 기록). `pageId`를 빼면 대화가 보던 버전(`versionId`)
> - GMS 1회(`feature: "draft"`, 실패 시 1회 재시도). 기준 버전의 굽기·재료 + 대화 마지막 30개 메시지를 보내요. 대화에 숫자로 나온 값만 고르게 하고, 서버가 다시 검사해요: 범위(버전 작성과 같음: 온도 1~300, 굽기 1~600분, 휴지 0~1440분, 휴지 종류 `휴지`·`발효`·`건조`, 재료 양 0~100000)를 벗어나거나 기준과 같은 값은 버리고, 최대 10개
> - 재료 단위를 빼먹으면 기준 버전의 단위를 그대로 써요. 기준에 없는 재료는 `before: null`(새 재료)
> - 과정(`steps`, OVENOTE-202): 대화에 만드는 순서가 나왔으면 한 줄에 한 단계씩 순서대로 줘요(없으면 `[]`). 기준 버전의 과정도 AI에게 보내, 일부만 바꾸기로 했으면 바꾼 전체 순서를 줘요. 서버 검사: 번호를 떼고 200자·30단계까지, 단계마다 글자 쌍의 절반 이상이 대화나 기준 과정에 있어야 남기고, 남은 단계가 2개보다 적으면 `[]`. 화면은 [과정에 넣기]를 눌러야 칸에 넣어요
> - 같은 대화(마지막 메시지)·같은 기준 버전(수정 시각까지)이면 24시간 동안 AI를 다시 부르지 않아요. `LLM_MOCK`이면 GMS 없이 `[테스트 제안]`(온도 −10℃, 휴지 +30분, 첫 재료 −10%)과 `[테스트 과정]` 3줄
> - 요청 제한: `ai_analysis` 10회/분
> - 에러: 404 `CHAT_SESSION_NOT_FOUND`, 404 `PAGE_NOT_FOUND`, 403 `NOT_PAGE_OWNER`(남의 페이지), 400 `CHAT_EMPTY`(메시지가 없음), 409 `CHAT_DRAFT_IN_PROGRESS`(같은 대화 제안 중), 502 `LLM_ERROR`(제안 실패 → 화면은 직접 적게 안내)

```json
// ChatDraft. kind=bake면 field는 ovenTemp·bakeMinutes·restMinutes·restType, kind=ingredient면 field = 재료 이름
{ "sessionId": 31, "baseVersionId": 101, "baseVersionNo": 2,
  "suggestions": [
    { "kind": "bake", "field": "ovenTemp", "label": "굽기 온도", "unit": "℃", "before": 175, "beforeUnit": "℃", "after": 165, "reason": "퍼짐을 줄이려고 낮춰요" },
    { "kind": "bake", "field": "restType", "label": "휴지 종류", "unit": "", "before": null, "beforeUnit": "", "after": "휴지", "reason": "버터를 굳혀요" },
    { "kind": "ingredient", "field": "버터", "label": "버터", "unit": "g", "before": 100, "beforeUnit": "g", "after": 90, "reason": "조금 줄여요" }
  ],
  "steps": ["버터와 설탕을 섞어요", "반죽을 냉장고에서 30분 휴지해요", "165℃에서 12분 구워요"] }
```

> 대화로 기록할 페이지 (OVENOTE-200·201, 12/23 결정):
> - 기준 페이지 없이 [이 대화로 기록하기]를 누르면(베이킹 페이지가 없을 때 등) 화면이 대화를 저장한 뒤 이 API로 기록할 페이지를 정하고 바로 새 버전 작성 화면으로 가요
> - 정하는 순서: `menuId`(사용자가 고른 메뉴) → 대화가 보던 **내** 버전의 페이지 → 대화에 나온 메뉴. AI를 부르지 않고 글자로만 찾아요
> - 메뉴 찾기: 메뉴 이름·별칭(`Menu.aliases`)을 띄어쓰기 없이 찾아요. 긴 이름 안의 짧은 이름은 따로 세지 않고(바스크 치즈케이크 ⊃ 치즈케이크), 한 글자 이름(슈)은 별칭으로만, `기타`는 찾지 않아요. **내 질문**에서 먼저 찾고 없으면 몽실이 답에서 찾아요. 메뉴가 **하나**일 때만 정해요
> - 정한 메뉴에 진행 중(`ing`) 페이지가 있으면 최근에 고친 페이지에 이어 써요(200, `created: false`). 없으면 `나의 {메뉴} 연구` 제목으로 새로 만들어요(201). 두 번 눌러도 페이지는 하나
> - 메뉴를 정하지 못하면 200 `page: null`, `candidates`에 대화에 나온 메뉴(많이 나온 순, 없으면 `[]`). 화면은 메뉴만 고르게 한 뒤 `menuId`를 넣어 다시 불러요
> - 에러: 404 `CHAT_SESSION_NOT_FOUND`(없는·남의 대화), 400 `menuId`(없는 메뉴, 필드 에러)

```json
// ChatRecordPage
{ "sessionId": 31, "created": true, "candidates": [],
  "page": { "pageId": 12, "title": "나의 마카롱 연구", "menu": { "menuId": 1, "name": "마카롱" } } }
```

## 15. 대시보드 (2순위)

내 데이터만 보여 주므로 **비공개 버전까지 모두** 세요. 목표 달성도는 AI 점수가 아니라 사용자 별점(`rating`)이에요.

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/dashboard/?pageId=12` | 통계 카드 + 내 베이킹 전체 현황(`overview`) + 페이지별 기록 (+ 한 페이지의 그래프·배합표 `focus`) | query `pageId?` (없으면 가장 최근에 구운 페이지) | 아래 | ✅ |
| GET | `/users/me/versions/?page=1&size=3` | 내 버전 최신순 — 나의 연구실 '최근 베이킹 기록' (v0.38) | query `page?`·`size?` | `{items: [RecentVersion], page, size, total}` | ✅ |

> **12/21 개편 (OVENOTE-168·169):** 대시보드 화면은 노트 하나가 아니라 **사용자 전체 현황**을 보여 줘요(`overview`). 목표 달성도 그래프·재료 배합 변화표는 **노트(페이지) 상세**로 옮겨, 5장 `PageDetail.versions[].rating`·`ingredientChanges`로 그려요. `focus`·`pageId`는 호환을 위해 남겨 두었지만 화면은 더 이상 쓰지 않아요.

```json
{
  "stats": {
    "pageCount": 6,            // 베이킹 페이지
    "versionCount": 24,        // 누적 버전 (비공개 포함)
    "overcomeCount": 3,        // 성공한 페이지 = 결과 만족 또는 별 5개 기록이 있는 페이지 (한 번에 성공 포함)
    "firstTryCount": 1,        // 그중 첫 기록부터 성공한 페이지
    "versionsThisMonth": 14,   // KST 기준 이번 달에 쓴 버전
    "versionsLastMonth": 6     // 지난달 → "지난달보다 8번 더 구웠어요"는 프론트가 계산
  },
  "pages": [                   // 페이지별 기록, 마지막으로 구운 순
    { "pageId": 12, "title": "초코칩 쿠키", "menu": { "menuId": 3, "name": "초코칩 쿠키" },
      "status": "ing", "versionCount": 3, "overcome": false, "firstTry": false,
      "lastBakedAt": "2026-12-12T20:10:00+09:00",   // 버전이 없으면 페이지 생성 시각
      "latestVersionId": 103, "latestRating": 4 }    // 가장 최근 버전과 그 별점, 없으면 null (OVENOTE-168)
  ],
  "overview": {                // 내 베이킹 전체 현황 (OVENOTE-168)
    "inProgressCount": 4, "doneCount": 2,          // 페이지 진행 상태
    "averageRating": 3.6, "ratedCount": 20,       // 내 모든 버전 별점 평균(소수 첫째 자리), 없으면 null
    "analyzedVersionCount": 9,                     // AI 분석을 받은 버전 수
    "activity": [                                  // 이번 달 포함 최근 6개월(KST), 오래된 달부터
      { "month": "2026-07", "versionCount": 0, "averageRating": null },
      { "month": "2026-12", "versionCount": 14, "averageRating": 3.9 }
    ],
    "symptoms": [                                  // 자주 만난 증상 5개 (고른 버전 수 순)
      { "symptomId": 4, "name": "윗면 울퉁불퉁", "menuName": "마카롱", "count": 5, "resolved": false }
    ],
    "changes": {                                   // 내가 자주 바꾼 조건
      "comparedCount": 18,                         // 같은 페이지 안 이웃한 버전 쌍 수
      "items": [{ "field": "ingredient", "label": "재료 양", "count": 9 },
                { "field": "ovenTemp", "label": "온도", "count": 7 }]
    },
    "reactions": { "publicVersionCount": 15, "likesReceived": 12, "commentsReceived": 4,
                   "bookmarksReceived": 3, "followerCount": 2, "followingCount": 5 },
    "recipeBook": { "count": 7, "recent": [        // 레시피북에 담은 남의 페이지(지금 볼 수 있는 것만), 최근 3개
      { "pageId": 30, "title": "유정님 마카롱", "menu": { "menuId": 1, "name": "마카롱" },
        "author": { "userId": 5, "nickname": "유정", "profileImageUrl": null } } ] }
  },
  "focus": {                   // 페이지가 하나도 없으면 null
    "pageId": 12, "title": "초코칩 쿠키", "menu": { "menuId": 3, "name": "초코칩 쿠키" },
    "goal": "쫀득한 식감",
    "ratings": [               // 목표 달성도 그래프 (별점 안 준 버전은 null)
      { "versionId": 101, "versionNo": 1, "rating": 2 },
      { "versionId": 102, "versionNo": 2, "rating": null },
      { "versionId": 103, "versionNo": 3, "rating": 4 }
    ],
    "ingredientChanges": {     // 버전별 재료 배합 변화
      "versionNos": [1, 2, 3],
      "rows": [
        { "name": "버터", "values": [
          { "amount": 100, "unit": "g", "delta": null },
          { "amount": 90, "unit": "g", "delta": -10 },
          { "amount": 80, "unit": "g", "delta": -10 } ] },
        { "name": "초코칩", "values": [ null,
          { "amount": 50, "unit": "g", "delta": null },
          { "amount": 60, "unit": "g", "delta": 10 } ] }
      ]
    }
  },
  "recentVersion": {           // 메인 홈 '최근 남긴 기록'. 버전이 하나도 없으면 null
    "versionId": 103, "versionNo": 3, "pageId": 12, "pageTitle": "나의 초코칩 쿠키",
    "menu": { "menuId": 3, "name": "초코칩 쿠키" },
    "thumbnailUrl": "https://…/media/versions/103/1.jpg",  // 첫 사진, 없으면 null
    "resultText": "단맛이 더 편안해졌어요",
    "changes": [{ "field": "ingredient", "label": "설탕", "before": 80, "after": 70, "unit": "g" }],
    "isPublic": false, "hasAnalysis": true,
    "createdAt": "2026-12-12T20:10:00+09:00"
  },
  "savedChats": [ /* 최근 저장한 몽실이 대화 3개, 14장 ChatSaved 형식 */ ],
  "savedChatCount": 5
}
```

- `overview`(OVENOTE-168):
  - `symptoms[].resolved`: 그 증상이 나온 모든 페이지에서 **가장 최근 버전에는 더 이상 없으면** `true`(극복)
  - `changes`: 이웃한 두 버전마다 `recentVersion.changes`와 같은 규칙으로 바뀐 값을 구해, 온도·굽기 시간·휴지·발효 시간·재료 양 묶음별로 **바뀐 쌍 수**를 셈(한 쌍에서 재료가 3개 바뀌어도 1번). 한 번도 안 바꾼 묶음은 뺌
  - `reactions`: 내가 누른 좋아요·내가 단 댓글은 빼고 셈
- `savedChats`(OVENOTE-161): 최근 **저장한** 챗봇 대화 3개(저장한 순). 전체는 `GET /chat/sessions/?saved=true`. `savedChatCount`는 저장한 대화 전체 수

- `recentVersion`: 내 버전 중 **가장 최근에 쓴 것**(비공개 포함). `changes`는 같은 페이지의 **바로 앞 버전**(비공개 포함) 대비이며 형식·순서는 16장 `RecipeChange`와 같음. 첫 버전이면 `[]`. `hasAnalysis`는 저장된 AI 분석(8-1)이 있는지
- `GET /users/me/versions/`(OVENOTE-196): 내 버전 전체를 **쓴 순서 최신 먼저**(비공개 포함) 페이지네이션. 한 줄(`RecentVersion`)은 위 `recentVersion`과 같은 모양이고 `changes`도 같은 규칙(같은 페이지의 바로 앞 **버전 번호** 대비). `thumbnailUrl`은 첫 사진, 없으면 메뉴 기본 이미지. 버전이 없으면 `items: []`
- `values`는 `versionNos`와 같은 순서이고, 그 버전에 없는 재료는 `null`
- 재료는 이름(앞뒤 공백·대소문자 무시)으로 맞추고, 처음 나온 이름·순서로 행을 만들어요. 한 버전에 같은 재료가 두 번 있으면 첫 번째만 써요
- `delta`는 **바로 앞 버전**과 단위가 같고 둘 다 양이 있을 때만 계산, 아니면 `null`
- 에러: `400` pageId 형식 오류, `404 PAGE_NOT_FOUND` 없는 페이지 또는 남의 페이지

---

## 16. 레시피북 · 북마크 (2순위)

나만의 레시피북은 세 탭으로 나뉘어요.
- **완성 레시피:** 내 페이지 중 별 5개 버전이 있거나(극복 배지) 상태를 `done`으로 바꾼 것. 내 페이지라 비공개 버전까지 셈
- **북마크:** 내가 저장한 **남의** 페이지. 남에게 안 보이게 된 페이지(공개 버전 0개)는 목록·개수에서 빠지고, 다시 공개되면 돌아옴
- **AI 분석 이력:** 내 버전에 저장된 AI 분석 결과(8-1). 완성 레시피·북마크 탭 아래 '최근 AI 분석 노트'도 같은 API(`size=2`)를 씀

| 메서드 | URI | 설명 | 요청 | 응답 | 인증 |
|---|---|---|---|---|---|
| GET | `/recipe-book/?tab=completed` | 레시피북 목록. `tab=completed\|bookmarks`(기본 completed) | query + `page,size` | `{ completedCount, bookmarkCount, items: [RecipeBookItem], page, size, total }` | ✅ |
| POST | `/pages/{pageId}/bookmark/` | 북마크 저장 | - | `{ isBookmarked: true, bookmarkCount }` | ✅ |
| DELETE | `/pages/{pageId}/bookmark/` | 북마크 취소 | - | `{ isBookmarked: false, bookmarkCount }` | ✅ |
| GET | `/recipe-book/analyses/` | AI 분석 이력. 최근에 분석한 순 | `page,size` | `{ items: [AnalysisNote], page, size, total }` | ✅ |

```json
// RecipeBookItem
{ "pageId": 12, "title": "바닐라 마카롱",
  "menu": { "menuId": 1, "name": "마카롱" },
  "author": { "userId": 3, "nickname": "도연", "profileImageUrl": null },
  "coverImageUrl": "", "status": "done",
  "versionCount": 4, "latestVersionNo": 4, "overcomeBadge": true,
  "highlight": {                       // 버전이 없으면 null
    "versionId": 102, "versionNo": 4, "rating": 5, "thumbnailUrl": "...",
    "resultText": "매끈한 꼬끄를 완성했어요.", "createdAt": "...",
    "changes": [
      { "field": "restMinutes", "label": "건조", "before": 30, "after": 60, "unit": "분" },
      { "field": "ingredient", "label": "아몬드 가루", "before": 100, "after": 95, "unit": "g" }
    ]
  },
  "bookmarkedAt": null }               // 북마크 탭에서만 값이 있음
```

- 정렬: 완성 레시피는 최근에 구운 순, 북마크는 최근에 저장한 순
- `highlight`(카드 대표 버전): 별 5개를 받은 가장 최근 버전, 없으면 가장 최근 버전. 북마크 탭은 공개 버전 중에서만 고름
- `changes`: 대표 버전을 **바로 앞(보이는) 버전**과 비교. 순서는 온도(`ovenTemp`) → 굽기 시간(`bakeMinutes`) → 휴지·발효·건조 시간(`restMinutes`) → 재료(`ingredient`). 재료는 이름·단위가 같은데 양이 달라진 것만 넣음. 첫 버전이면 빈 배열
- `resultText`: 대표 버전의 증상·결과 설명(`symptomText`)
- 북마크 저장·취소는 두 번 눌러도 에러 없이 지금 상태를 돌려줌(하트와 같은 규칙). `bookmarkCount`는 그 페이지를 저장한 사람 수
- `PageDetail`(5장)에 `isBookmarked`(로그인 안 했거나 내 페이지면 false), `bookmarkCount` 추가
- 에러: `400` tab 값 오류 / `400 OWN_PAGE_BOOKMARK` 내 페이지 저장 시도 / `404 PAGE_NOT_FOUND` 없거나 볼 수 없는 페이지

```json
// AnalysisNote (OVENOTE-36)
{ "analysisId": 900, "versionId": 102, "versionNo": 3, "pageId": 12, "pageTitle": "초코칩 쿠키",
  "menu": { "menuId": 2, "name": "초코칩 쿠키" }, "thumbnailUrl": null,
  "cause": "휴지가 짧아 반죽이 퍼짐", "improvements": ["휴지 30분 → 60분"],
  "isGuess": false, "analysisStale": false, "createdAt": "..." }
```

- AI 분석 이력은 **내 버전의 분석만** 나옴(분석은 본인만 요청할 수 있음). 비공개 버전도 포함. 탭 개수는 세지 않음(Figma 'Tag / AI 분석 이력'에 숫자 없음)
- `createdAt`은 분석일. 다시 분석하면 새 시각이라 맨 앞으로 옴. `analysisStale`은 분석 뒤 글이 바뀌었는지(8-1과 같은 기준)
- 분석 결과는 버전당 1개만 남아서(다시 분석하면 덮어씀) 이력에도 버전마다 가장 최근 결과 1개만 보임

---

## 미정 규칙 (가정으로 작성함, 확정 필요)
1. **댓글:** 대댓글 없이 1단계 댓글만
2. **알림:** 이번 범위에서 제외 (팔로우·하트·댓글 알림 API 없음)
3. **피드 단위:** 페이지가 아니라 공개된 *버전 글* 하나하나가 피드에 뜸
4. **비공개 버전 포함 페이지:** 남에게는 공개 버전만 보이고, 공개 버전이 0개면 페이지 자체가 안 보임
5. **사진:** 버전당 최대 5장(AI 분석엔 앞 2장, v0.20), 서버 로컬/S3 저장 위치 미정
6. **챗봇:** 1일 메시지 제한 수치, 사진 첨부 여부 (AI 설계안 미정 항목)
7. **로그인:** 이메일+비밀번호만 (소셜 로그인 없음)

---

## 변경 이력
- **v0.40 (12/23)** `ChatDraft`(14장 record-draft)에 `steps` 추가: 대화에 나온 만드는 순서. 없으면 `[]` (OVENOTE-202·203)
- **v0.39 (12/23)** `POST /chat/sessions/{id}/record-page/` 추가(14장): 대화에 나온 메뉴로 기록할 페이지를 찾거나 만들어 [이 대화로 기록하기]가 바로 새 버전 작성으로 이어지게. 메뉴를 못 정하면 후보 메뉴 (OVENOTE-200·201)
- **v0.38 (12/23)** `GET /users/me/versions/` 추가(15장): 나의 연구실 '최근 베이킹 기록'용 내 버전 최신순 목록. 한 줄은 대시보드 `recentVersion`과 같은 모양 (OVENOTE-196·197)
- **v0.37 (12/23)** 버전 분석 결과(8-1 `AnalysisResult`)에 `photoSymptoms` 추가: 사진에서만 보인 증상(태그에 없는 메뉴 증상, 최대 2개). 버전 상세의 `analysis`에도 같이 (OVENOTE-195·97)
- **v0.36 (12/23)** 기본 레시피 출처 이름 `팀 직접 입력` → `OVENOTE 제공` (4장 예시·`sourceType` 설명). 배포 때 `load_recipes`가 기존 레시피도 갱신 (OVENOTE-193)
- **v0.35 (12/23)** 페이지 커버 사진 업로드(5장): `POST·DELETE /pages/{pageId}/cover/`(multipart `image`, JPG·PNG 10MB). 커버 우선순위 = 올린 사진 → `coverImageUrl` → 최근 버전 첫 사진 → 메뉴 기본 이미지. PageSummary·PageDetail에 `hasCover`. 레시피북(16장) `coverImageUrl`도 올린 사진을 씀 (OVENOTE-16·70·67·69)
- **v0.34 (12/23)** 베이킹 취향 설문(3-1장): `GET·PUT /users/me/baking-profile/`, `experience` 4단계 + `interests`(중분류 목록), 빈 값 PUT = 건너뜀, `updatedAt: null` = 아직 안 봄. 탈퇴하면 함께 삭제 (OVENOTE-190·191)
- **v0.33 (12/23)** 탐색 목록 페이지 번호 처리: `GET /feed/`·`GET /recipes/`의 `size` 최대 50 → 90(화면은 30·60·90개씩, 기본 30). 공통 규칙에 `size` 기본·최대값과 범위 밖 `page` 404 명시 (OVENOTE-182·183)
- **v0.32 (12/23)** 기록 결과 3단계(6장 `outcome`: `fail` 실패 / `partial` 잘 됐지만 아쉬움 / `success` 만족). 증상 태그는 `fail`만 필수, `success`는 태그 없이 메모도 선택. 기존 별 5개 기록은 `partial`, 나머지는 `fail`. 성공 기준 = 결과 `success` 또는 별 5개, `firstTryBadge`('한 번에 성공') 추가, 대시보드 `firstTryCount`·`firstTry`. `success`는 AI 분석 안 함(400 `OUTCOME_SUCCESS`) (OVENOTE-179·180)
- **v0.29 (12/21)** 메뉴 분류표(Notion '수정사항'): 대분류(제과·제빵·**기타**) › 중분류 › 메뉴. `GET /menus/`에 `group`(중분류) 추가, 분류표 순서로 41개(팀 시드 22 + 새 메뉴 19: 버터쿠키·다쿠아즈·컵케이크·바게트·단팥빵… · 기타). 새 메뉴는 아직 증상 태그·기본 레시피가 없음. 피드에 `group` 필터, `category`에 `기타` (OVENOTE-172·173)
- **v0.31 (12/23)** 증상 태그 보강(4장): 메뉴마다 실패 증상을 더해 6개 이상(166 → 248개) + 메뉴마다 `기타` 태그 41개 = 289개. `기타`는 목록 맨 끝, AI 분석·추천·대시보드 집계에서 제외 (OVENOTE-177·178)
- **v0.30 (12/23)** 회원 탈퇴 `DELETE /users/me/` 구현: 비밀번호 확인(틀리면 400 `WRONG_PASSWORD`), 비활성 + 내 기록·반응·대화·오븐 메모 삭제, 이메일·닉네임 비워 재가입 가능, 남의 글 댓글은 '탈퇴한 회원'으로 표시 (OVENOTE-175·176)
- **v0.28 (12/21)** 버전 분석 결과(8-1 `AnalysisResult`)에 `summary` 추가: 원인 + 다음 시도 제안을 "…것 같아요. 다음번에는 ‘…’, 이렇게 바꿔서 해 보는 걸 추천드려요!" 한 문단으로. AI가 따로 쓰지 않고 검문소를 통과해 저장된 `cause`·`improvements`로 서버가 만들어 이미 저장된 분석에도 붙음. 개선 방법 2개면 "‘A’부터 … 그래도 아쉬우면 ‘B’도", 없으면 같은 조건으로 한 번 더, `isGuess`면 "기록만으로는 확실하지 않지만, "으로 시작 (OVENOTE-170·171)
- **v0.27 (12/21)** 대시보드 개편(15장): `overview`(진행 상태·평균 별점·최근 6개월 기록·자주 만난 증상·자주 바꾼 조건·받은 반응·레시피북 요약), `pages[].latestVersionId·latestRating` 추가. 페이지 상세(5장)에 `ingredientChanges` 추가 — 목표 달성도·배합 변화는 노트 상세에서 봄 (OVENOTE-168·169)
- **v0.26 (12/21)** 피드 대분류 필터(10장): `GET /feed/?category=제과|제빵`. 화면은 대분류(제과·제빵) → 중분류(메뉴) → 소분류(증상)로 단계별로 고르고, 전체·팔로잉은 상단 메뉴 '레시피 탐색'의 서브 메뉴에서 고름 (OVENOTE-166·167)
- **v0.25 (12/21)** 대화로 기록하기(14장): `GET /chat/sessions/{id}/`, `POST /chat/sessions/{id}/record-draft/` — 대화에서 정한 바꿀 값을 기준 버전과 비교해 제안(저장·자동 적용 안 함). LlmUsage `feature: "draft"`
- **v0.24 (12/21)** 챗봇 대화 저장(14장): 화면을 나가면 대화 초기화, `POST·DELETE /chat/sessions/{id}/save/`(AI 요약), 목록에 `summary`·`savedAt`·`?saved=true`. 대시보드에 `savedChats`·`savedChatCount`(15장)
- **v0.23 (12/20)** AI 비교 분석 API 구현 반영(8-2): 검사 순서, 재비교는 버전 id 집합으로 판단, `canRecompare`는 주인에게만, `COMPARISON_NOT_FOUND`·`ANALYSIS_IN_PROGRESS`·`LLM_ERROR`, 응답에 `promptVersion`, PageDetail `comparison` 채움
- **v0.22 (12/20)** "나도 같은 실패" 검색 API 구현 반영(11장): URI 끝 `/`, 응답을 FeedItem + `similarity`·`solvedInVersionId`로, `method`(meaning/text) 추가, 상위 30개 · 요청 제한 · 글자 비교 대신 규칙, POST는 내 기록만(같은 메뉴), 페이지당 1개
- **v0.21 (12/20)** 대시보드 응답에 `recentVersion` 추가(15장): 메인 홈 '최근 남긴 기록' 카드용 가장 최근 버전(바뀐 점·첫 사진·결과·분석 여부)
- **v0.20 (12/20)** 분석 결과에 `photos` 추가(8-1): AI가 함께 본 사진. 분석 입력 사진 수를 실제 동작에 맞춰 최대 3장 → 앞 2장으로 고침
- **v0.19 (12/20)** 맞춤 레시피 추천 API 추가(4-2장): `GET /recipes/recommended/?size`, `RecommendedRecipe`(`difficulty`·`reason`), 고르는 기준
- **v0.18 (12/17)** 레시피북 AI 분석 이력(16장): `GET /recipe-book/analyses/`, `AnalysisNote` 형식
- **v0.17 (12/17)** 챗봇 도구 호출 반영(14장): `sources`·`usedTools`가 채워지는 조건과 도구 4개 이름
- **v0.16 (12/16)** 보안 점검(OVENOTE-38, 0장): 공통 요청 제한 표 추가(토큰 재발급 30회/분, 사진 올리기 20회/분 새로 적용), IP는 프록시가 붙인 값으로 셈, 올린 사진의 EXIF(위치) 제거
- **v0.15 (12/15)** 베이킹 챗봇 구현(14장): 목록·기록에 `page,size,total`, 기록은 오래된 순, 질문·답은 답이 끝난 뒤 함께 저장, 제목 규칙, 1일 제한은 오늘 받은 답 수(429에 `limit`·`resetAt`), 에러 코드(`CHAT_SESSION_NOT_FOUND`, `CHAT_IN_PROGRESS`, `NOT_VERSION_OWNER`), 도구 호출 전이라 `sources`·`usedTools`는 `[]`
- **v0.14 (12/15)** 레시피 포크 구현(12장): `POST /versions/{id}/fork/`는 페이지만 만들고 201 `PageDetail` 반환(ver.1 초안 생성 안 함), 기본 제목·에러 코드, `forkedFrom.versionId`는 원본을 볼 수 없으면 `null`, 포크 목록에 `page,size`
- **v0.13 (12/15)** 남의 프로필 구현(1장): `/users/{userId}/` 이메일 제외·`pageCount` 기준, `/users/{userId}/pages/` 최신순·공개 버전 기준 수·배지, 404 `USER_NOT_FOUND`
- **v0.12 (12/15)** 버전 나란히 비교 구현(9장): `versionIds` 2~4개, 에러, `Compare` 응답 형식, `diffFields` 키 목록, `ratings`는 볼 수 있는 모든 버전
- **v0.11 (12/14)** 분석 결과 `recommendations` 구현(8-1): 추천 기준, 항목에 `versionNo`·`pageTitle`·`symptoms`·`solvedInVersionId` 추가
- **v0.10 (12/14)** 시작할 레시피 저장(5장): `POST /pages/`에 `baseRecipeId`, PageDetail에 `baseRecipe` 추가
- **v0.9 (12/14)** 기본 레시피 탐색 API 추가(4-1장): `GET /recipes/`, `GET /recipes/{recipeId}/`
- **v0.8 (12/14)** 팔로우 구현 반영(2장): 상태 조회 `GET /users/{id}/follow/` 추가, 응답에 `followingCount`, 이미 팔로우 중이면 200, 목록에 `page,size,total`, 에러 코드 정리. 피드 팔로잉 필터 연결
- **v0.7 (12/14)** 피드·하트·댓글 구현 반영(10장): 피드 쿼리 `symptomIds`·`q` 추가, FeedItem에 `pageTitle`·`menuId`·`resultText`·`changes`·`isBookmarked` 추가, 로그인하면 내 글 제외, 목록 응답에 `page,size,total`, Comment에 `versionId`·`updatedAt`, 에러 코드 정리. 증상 태그 전체 목록 `GET /symptoms/` 추가(4장)
- **v0.6 (12/14)** 버전 분석 API 구현 반영(8-1): 409 응답에 기존 결과 포함, `ANALYSIS_IN_PROGRESS`, 답변 뒤 재질문은 `isGuess` 결과로, `sources` 형식(`R1`·본문 앞 40자), 요청 제한 10회/분, `LLM_MOCK` 목 모드
- **v0.5 (12/14)** 레시피북·북마크 API 추가(16장), PageDetail에 `isBookmarked`·`bookmarkCount` 추가
- **v0.4 (12/13)** 대시보드 API 추가(15장)
- **v0.3 (12/11)** 기획서와 경로 통일: 인증 `/auth/...` → `/accounts/...`(재발급은 `/accounts/token/refresh/`), 모든 경로 끝에 `/`
- **v0.2 (12/11)** AI 설계안 회의 결정 반영
  - 버전 분석 응답을 `type: result`(저장) / `type: question`(되묻기, 저장 안 함)으로 분리, 되묻기 답변 API `POST /versions/{id}/analysis/answers` 추가
  - 분석 결과 형식 변경: `causes`·`goalScore`·`imageFindings` 삭제 → `cause`(1줄), `improvements`(최대 2줄), `isGuess`, `sources`, `recommendations`
  - 비교 분석을 `/versions/{id}/comparison/`(두 버전) → `/pages/{id}/comparison/`(모든 버전)으로 이동, 새 버전 추가 시 재비교, 비공개 섞이면 공개 여부 선택
  - AI 목표 달성도(`goalScore`) 삭제 → 사용자 별점 `rating`(1~5, 선택). 비교 화면 `goalScores` → `ratings`
  - 극복 배지: 선언 API(`POST/DELETE /pages/{id}/overcome`) 삭제 → 별 5개 버전이 있으면 자동 부여
  - 베이킹 챗봇 API 추가(14장, SSE 스트리밍)
  - `VersionRequest`에 `additionalInfo`, `rating` 추가 / 스택 Django + Vue로 명시
- **v0.1 (12/11)** 최초 작성
