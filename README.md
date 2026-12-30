# Gacha Update Hub · 10종 완전체

Unofficial fan project — a single-page hub that gathers pickup banners, maintenance, events and redemption codes for ten subculture gacha games (NIKKE · Arknights · Zenless Zone Zero · Blue Archive · Genshin Impact · Honkai: Star Rail · Wuthering Waves · Limbus Company · Silver Palace · Umamusume: Pretty Derby), plus a dedicated web dashboard for each game.

비공식 팬 프로젝트입니다. 서브컬처 게임 10종(니케 · 명일방주 · 젠레스 존 제로 · 블루 아카이브 · 원신 · 붕괴: 스타레일 · 명조 · 림버스 컴퍼니 · 실버 팰리스 · 우마무스메 프리티 더비)의 픽업 · 점검 · 이벤트 · 리딤코드를 한 화면에 정리한 허브와, 게임별 전용 대시보드를 제공합니다.

## Structure

| Path | Description |
| --- | --- |
| `index.html` | 종합 허브 (Hub) — 10종 배너 (데스크톱 2×5, 상단 고정 탭바), 픽업·일정, 통합 리딤코드, 특성·공략 |
| `arknights/index.html` | 명일방주 업데이트 대시보드 v1.3.4 (KR · Global) |
| `zzz/index.html` | 젠레스 존 제로 업데이트 대시보드 v1.2.4 (Global · Asia) |
| `blue-archive/index.html` | 블루 아카이브 업데이트 대시보드 v1.2.5 (KR/GL · JP) |
| `genshin/index.html` | 원신 업데이트 대시보드 v1.0.3 (KR · Asia) |
| `hsr/index.html` | 붕괴: 스타레일 업데이트 대시보드 v1.0.3 (KR · Asia) |
| `wuwa/index.html` | 명조 업데이트 대시보드 v1.0.3 (KR/GL · Asia) |
| `limbus/index.html` | 림버스 컴퍼니 업데이트 대시보드 v1.0.1 — 관리자 업무 일지 (KR/GL) |
| `silver-palace/index.html` | 실버 팰리스 업데이트 대시보드 v1.0.1 — 탐정 사건 수첩 (KR/GL) |
| `umamusume/index.html` | 우마무스메 프리티 더비 업데이트 대시보드 v1.0.0 — 트레이너 훈련 일지 (KR · Global · JP) |
| `support/index.html` | 🦝 저 줄 돈으로 가챠를 더 하십쇼 — 흑백 미어캣 이스터에그 페이지 (실제 결제·광고 없음 · KR/EN · OG 미리보기) |
| `assets/`, `*/assets/` | 허브 · 게임별 배너와 캐릭터 이미지 |
| `wrangler.jsonc` | Cloudflare Workers Static Assets 설정 |

## Live URLs

Static site — no build step. Served with Cloudflare Workers Static Assets.

| Game | URL |
| --- | --- |
| 종합 허브 (Hub) | https://gacha-hub.kimhoma.workers.dev/ |
| 명일방주 | https://gacha-hub.kimhoma.workers.dev/arknights/ |
| 젠레스 존 제로 | https://gacha-hub.kimhoma.workers.dev/zzz/ |
| 블루 아카이브 | https://gacha-hub.kimhoma.workers.dev/blue-archive/ |
| 원신 | https://gacha-hub.kimhoma.workers.dev/genshin/ |
| 붕괴: 스타레일 | https://gacha-hub.kimhoma.workers.dev/hsr/ |
| 명조 | https://gacha-hub.kimhoma.workers.dev/wuwa/ |
| 림버스 컴퍼니 | https://gacha-hub.kimhoma.workers.dev/limbus/ |
| 실버 팰리스 | https://gacha-hub.kimhoma.workers.dev/silver-palace/ |
| 우마무스메 프리티 더비 | https://gacha-hub.kimhoma.workers.dev/umamusume/ |
| 🦝 저 줄 돈으로 가챠를 더 하십쇼 (Easter egg) | https://gacha-hub.kimhoma.workers.dev/support/ |
| 니케 (전용 대시보드) | https://nikke-dashboard.kimhoma.workers.dev/ |

## Notes

- Unofficial fan project. Not affiliated with or endorsed by any game publisher.
- All game logos, images and notice text belong to their respective rights holders.
- The pages make no external requests; check marks, wishlist and language settings are kept only in the browser's `localStorage`.
- 비공식 팬 페이지이며 각 게임사와 제휴 · 후원 관계가 없습니다. 게임 로고 · 이미지 · 공지 원문의 저작권은 원 권리자에게 있습니다.
