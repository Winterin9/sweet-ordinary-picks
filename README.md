# Sweet Ordinary Picks

**달콤한 보통날이 직접 골라 둔 실속템 모음** — 정적 1페이지 큐레이션 사이트 (GitHub Pages).

- 🌐 사이트: <https://winterin9.github.io/sweet-ordinary-picks/>
- 🗂️ 화면: `index.html` · 상품 데이터: `data/products.json`

> 이 페이지의 일부 링크는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.
> 이 포스팅은 네이버 쇼핑 커넥트 활동의 일환으로, 판매 발생 시 수수료를 제공받습니다.

## 파일 구조

```
sweet-ordinary-picks/
├── index.html            # 1페이지 화면 (HTML/CSS/JS 내장, 외부 CDN 없음)
├── data/
│   └── products.json     # 상품 목록 데이터
├── assets/
│   └── favicon.svg       # 데이지 아이콘
├── .nojekyll             # GitHub Pages에서 Jekyll 처리 없이 그대로 서빙
└── README.md
```

## 상품 추가·수정 방법

1. `data/products.json`을 연다.
2. `products` 배열에 아래 형식의 상품 객체를 하나 추가한다.
3. `updatedAt`을 수정한 날짜(`YYYY-MM-DD`)로 바꾼다.
4. 커밋·푸시하면 1~2분 뒤 GitHub Pages에 반영된다.

### 상품 객체 필드

| 필드 | 형식 | 설명 |
| --- | --- | --- |
| `id` | 문자열 | 고유 ID (영문 소문자·하이픈 권장) |
| `title` | 문자열 | 상품명 |
| `category` | 문자열 | `생활·겨울` · `뷰티` · `IT·고단가` · `도서` (새 카테고리는 탭에 자동으로 추가됨) |
| `priceTier` | 문자열 | `저단가` 또는 `고단가` (비우면 tier 칩 없음) |
| `origin` | 문자열 | 원산지 표기 (예: `국내 제조`, `부산 삼진식품 (국내)`) |
| `price` | 문자열 | 확인 시점 가격 표기 (예: `20,400원`) |
| `pros` | 문자열 | 추천 이유 1줄 |
| `con` | 문자열 | 솔직한 단점 1줄 |
| `verifiedAt` | 문자열 | 최종 확인일 `YYYY-MM-DD` (비우면 "확인 전"으로 표시) |
| `platform` | 문자열 | `coupang` 또는 `naver`. 카드 배지(`쿠팡 파트너스` / `네이버 쇼핑 커넥트`)·버튼 라벨(`쿠팡에서 보기 ↗` / `네이버에서 보기 ↗`)이 자동 분기됨. 비우면 `url` 도메인으로 추정 |
| `url` | 문자열 | 제휴 링크(`https://link.coupang.com/a/…` 또는 `https://naver.me/…`). **비우면 "링크 준비 중" 비활성 버튼으로 표시**. 링크가 있으면 카드에 주소(`link.coupang.com/…` / `naver.me/…`)도 함께 표시됨 |
| `badge` | 문자열 | 짧은 배지 (예: `국내 제조`, `KC 인증`, `로켓배송`) |

### 예시

```json
{
  "id": "winter-carbon-mat",
  "title": "국내 제조 카본매트",
  "category": "IT·고단가",
  "priceTier": "고단가",
  "origin": "국내 제조",
  "pros": "KC 인증과 원산지를 확인한 겨울 침실용 카본매트",
  "con": "고단가라 판매가 변동이 큼",
  "verifiedAt": "2026-12-31",
  "platform": "naver",
  "url": "https://naver.me/...",
  "badge": "KC 인증"
}
```

## 운영 메모

- `url`이 `https://`로 시작하면 카드 버튼이 활성 링크로 바뀌고 `rel="nofollow sponsored noopener"`가 자동으로 붙는다(새 창으로 열림).
- 큐레이션 사이트 유입은 쿠팡 파트너스 `subId` **`hub_web`** 으로 구분한다.
- `?from=x` 같은 유입 파라미터는 현재 화면·콘솔·저장소 어디에도 남기지 않고 조용히 무시한다(향후 분석 확장용 주석이 `index.html` 안에 있음).
- 쿠팡 파트너스·네이버 쇼핑 커넥트 정책상 **상단 대가성 문구 두 줄은 삭제하지 않는다.** 카드마다 실제 제휴 주소(`link.coupang.com/…` / `naver.me/…`)를 버튼 아래에 텍스트로도 노출한다. 같은 단축 URL을 여러 번 복붙하지 말고 상품마다 링크를 따로 만든다.
- **수수료율·예상 수익은 공개 페이지에 적지 않는다.**
- 가격·재고는 시점에 따라 변동될 수 있어 푸터의 "가격·재고는 쿠팡·네이버 상품 페이지 기준이며 변동될 수 있습니다." 안내로 갈음한다.

## 로컬 미리보기

```bash
cd sweet-ordinary-picks
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 열기
```

`data/products.json`을 불러와 그리므로 `file://` 대신 로컬 서버로 여는 것을 권장한다.

## 공개 표기 원칙

- 이 저장소에는 실명·생년월일·거주지·직장 등 개인정보와 내부 메모, 계정 정보를 넣지 않는다.
- 공개 표기는 `달콤한 보통날` / `Sweet Ordinary Picks`만 사용한다.
