# 상동역 롯데캐슬 시그니처 — 고객요청용 서브 홈페이지 (전화 상담 전용 · 예약폼 없음)

- 원본: `attachments/2026-12-27/상동역 롯데캐슬 시그니처 홈페이지 HTML (1)-64e9c97b5c17406c9b04354ae379f56e.html`
  (Muse 내보내기 단일 HTML 22.86MB · `data:image/jpeg` 내장 75개 · 외부 요청 0 · 예약폼 없음)
- 완성본: 이 폴더(`work/sangdong-vip/`)를 그대로 정적 배포하면 됩니다. 외부 링크·스크립트·폰트·이미지 요청 0.

## 파일 구성

| 파일 | 크기 | 내용 |
|---|---:|---|
| `index.html` | 83KB (81.4 KiB) | 원본 22.85MB → 1/274로 축소. CSS·JS·SVG 인라인 유지 |
| `assets/` | 35개 · 3.90MB | 원본 내장 75개(중복 참조 46개 포함) → **고유 이미지 29종** WebP로 분리 + 히어로 타일 썸네일 5종 + 방문상담 카드 배경 1종 |
| `og-vip.jpg` | 251KB | 1200×630 JPG 야간 조감도(문구·워터마크 없음) — 카카오톡/OG 공유 카드 |

## 원본에서 바뀐 점

1. **견본주택 주소 5곳** (`529-38` → 0건)
   - `경기도 부천시 원미구 길주로 1 (상동 529-2)`
   - `영상문화단지(야인 공영주차장 내)`
   - `7호선 삼산체육관역 5번 출구에서 200m 지점`
   - 위치: ① 견본주택 방문상담 카드 주소 배지(3줄) ② 사업개요 견본주택 행 ③ 평면안내 하단 안내문 ④ 분양 상담 안내 메타 배지 3개(주소·영상문화단지·삼산체육관역) ⑤ 푸터 주소
2. **`⬇ HTML 파일 다운로드` 버튼 3개 삭제** (사이드바 · 모바일 메뉴 · 푸터) + `downloadHtml`/`blobToDataUrl` JS, `ASSETS` 배열, `.dl-btn` CSS 전부 제거 (`data-download`·`downloadHtml`·`다운로드` 0건)
3. **소유팩토리 사업자 정보 푸터 추가** — 기존 상동역 사이트(`work/gh-sangdong/index.html`)와 동일한 값
   - 상호명 `소유팩토리` · 대표자 `소지훈` · 사업자등록번호 `761-29-01819` · 문의전화 `1668-2927` · 사업장 주소 `충청북도 청주시 서원구 호국로 101, 5층 25호 디-비25호(사직동, 장미맨션)`
   - `© 2026 소유팩토리 · 상동역 롯데캐슬 시그니처 분양안내`
4. **OG / 카카오톡 메타**
   - `og:title` `상동역 롯데캐슬 시그니처 | 분양 안내`
   - `og:description` `계약금 2.5%(1차 1,000만 원) · 초기비용 3,000만 원대 · 황금열쇠 증정 · 전매 2027.09.01~ · 대표번호 1668-2927`
   - `og:type` website · `og:site_name` · `og:locale` ko_KR · `og:image`(+width 1200/height 630/alt) · `twitter:card` summary_large_image · `twitter:title/description/image` · `theme-color`
   - `og:url` · `canonical` = `https://vip.bunyanghomeflix.kr/` 활성화 · `og:image` · `twitter:image` = `https://vip.bunyanghomeflix.kr/og-vip.jpg`
5. **이미지 최적화**
   - 75개 base64 내장 → 고유 29개 WebP로 분리, 동일 이미지 중복 참조(ASSETS 복사본 등 46개) 제거
   - 해상도는 그대로 유지(1160px). 텍스트 위주 이미지는 고화질: 평면도 12종 q88 / 커뮤니티 4종 q85 / 단지·동호수 배치도 q84~86 / 입지도 q85 / 프리미엄 q84~86, 조감도·투시도 q80
   - 히어로 바로가기 타일 5개는 600px 썸네일(각 23~53KB), 방문상담 카드 배경은 900px 변형(64KB) 사용
   - `hero-mobile.webp`(≤767px) / `hero-night.webp`(≥768px) preload + `fetchpriority="high"`, 나머지는 `loading="lazy"`, 정적 이미지에 `width/height` + `decoding="async"` 지정
   - 라이트박스 이미지는 src를 비워 두고 열 때 로드(모바일에서 데스크톱 히어로를 미리 받지 않음)

## 배포

- 저장소: `eldpdpstm04-code/SANGDONG-VIP` (public) · GitHub Pages `main` / root · 커스텀 도메인 `vip.bunyanghomeflix.kr`
- [x] `index.html`의 `og:image` · `twitter:image` 호스트 `https://vip.bunyanghomeflix.kr/og-vip.jpg` 확인
- [x] `canonical` / `og:url` 두 줄 활성화 (`https://vip.bunyanghomeflix.kr/`)
- [x] `CNAME`(`vip.bunyanghomeflix.kr`) · `.nojekyll` 추가 → 저장소 push
- [ ] 가비아 DNS: `CNAME vip → eldpdpstm04-code.github.io.` (TTL 600) 등록 → 전파 후 GitHub Pages `Enforce HTTPS` 켜기

## 로컬 미리보기

```bash
cd work/sangdong-vip && python3 -m http.server 8080   # http://localhost:8080/
```

## 재빌드 · 검증

- 빌드: `python3 work/sangdong-vip-qa/build.py` — 첨부 원본에서 `index.html`을 다시 만듦(결정적, 같은 해시)
- 검증: `python3 work/sangdong-vip-qa/verify.py` — Playwright 390×844 / 1440×900 → `work/sangdong-vip-qa/verify.json` + 스크린샷
- QA 요약: `work/sangdong-vip-qa/QA-요약.md`
