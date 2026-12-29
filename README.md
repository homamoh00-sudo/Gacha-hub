# Gacha Update Hub · Arknights & Zenless Zone Zero Dashboards

Unofficial fan project — a single-page hub that gathers pickup banners, maintenance, events and redemption codes for six subculture gacha games (NIKKE · Genshin Impact · Blue Archive · Zenless Zone Zero · Honkai Impact 3rd · Arknights), plus dedicated Arknights and Zenless Zone Zero dashboards.

비공식 팬 프로젝트입니다. 서브컬처 게임 6종(니케 · 원신 · 블루 아카이브 · 젠존제 · 붕괴3rd · 명일방주)의 픽업 · 점검 · 이벤트 · 리딤코드를 한 화면에 정리한 허브와, 명일방주 · 젠레스 존 제로 전용 대시보드를 제공합니다.

## Structure

| Path | Description |
| --- | --- |
| `index.html` | 종합 허브 (Hub) — overview, schedule, redemption codes, guides |
| `arknights/index.html` | 명일방주 업데이트 대시보드 v1.0.0 (KR · Global) |
| `arknights/assets/` | 명일방주 배너 · 오퍼레이터 이미지 7장 |
| `zzz/index.html` | 젠레스 존 제로 업데이트 대시보드 v1.0.0 (Global · Asia) |
| `zzz/assets/` | 젠존제 배너 이미지 4장 |
| `wrangler.jsonc` | Cloudflare Workers Static Assets 설정 |

## Deploy

Static site — no build step. Served with Cloudflare Workers Static Assets at
`https://gacha-hub.kimhoma.workers.dev/`.

```bash
wrangler deploy
```

## Notes

- Unofficial fan project. Not affiliated with or endorsed by any game publisher.
- All game logos, images and notice text belong to their respective rights holders.
- The pages make no external requests; check marks, wishlist and language settings are kept only in the browser's `localStorage`.
- 비공식 팬 페이지이며 각 게임사와 제휴 · 후원 관계가 없습니다. 게임 로고 · 이미지 · 공지 원문의 저작권은 원 권리자에게 있습니다.
