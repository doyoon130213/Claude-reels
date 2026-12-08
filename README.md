# Claude-reels — 릴스 만드는 법 조사 노트

`comment-apartment`(랜선아파트) 저장소가 인스타 릴스를 **어떻게 만드는지** 조사해서 정리한 곳이에요.
(조사 기준: 2026-12-08, comment-apartment 커밋 `0ff4368` · 마지막 편 = 2026-12-07 4일차 편)

## 한 줄 요약
> 댓글을 모아 명단(`data/residents.js`)에 넣고 → 설정(`config.js`)을 고치면 → **three.js 3D 장면(`reel.html`)이 시간 t 하나로 그려지고** → 스크립트(`scripts/render.mjs`)가 t마다 한 장씩 캡처해 **ffmpeg로 mp4**를 만든다. 매 편 작업은 Claude 스킬 `reel-episode`가 순서대로 처리한다.

## 흐름 한눈에

```
 인스타 댓글
    │  (-lanseon-inbox: GitHub Actions 30분마다 수집 · 분류 · 답글)
    ▼
 inbox/new.md 의 '입주 후보' 줄
    │  (reel-episode 스킬 1~2: 걸러 내고 명단에 붙이기)
    ▼
 data/residents.js  +  config.js (하이라이트 3명 · newFrom · 예고 …)
    │
    ▼
 reel.html + js/reel.js  ── 장면 전체가 t(초)의 함수 · window.renderAt(t)
    │
    ├─ node scripts/render.mjs --info   → 구간표(sections) → 나레이션 대본
    ├─ npm run shots                    → 확인 캡처 (out/shots/)
    └─ npm run render                   → out/episode-날짜.mp4 (1080×1920 · 30fps · 무음)
    ▼
 사람이 소리·나레이션 입혀 릴스 업로드 + caption.txt 캡션
```

## 문서

| 파일 | 내용 |
|---|---|
| [docs/01-전체-흐름.md](docs/01-전체-흐름.md) | 저장소 두 개(수집기·아파트)가 어떻게 이어지는지, 데이터가 어디서 어디로 가는지 |
| [docs/02-장면-구조.md](docs/02-장면-구조.md) | 한 편의 타임라인(초 단위), 오픈 편, 첫 4초(opener) 세 가지, 덤 장면 |
| [docs/03-기술.md](docs/03-기술.md) | three.js 장면, 't 하나로 계산' 원칙, mp4 뽑는 방법, 화면 규칙, 파일 지도 |
| [docs/04-매편-작업.md](docs/04-매편-작업.md) | `reel-episode` 스킬 8단계 (댓글 → 명단 → 하이라이트 → 대본 → 캡션 → 확인 → mp4 → 커밋) |
| [docs/05-배운-점.md](docs/05-배운-점.md) | 편마다 바뀐 이력, 인사이트 숫자, 🧹 '혼잡하지 않게' 규칙과 다음에 고칠 10가지 |
| [images/](images/) | 가짜 주민 30명(`?demo=30`)으로 뽑은 장면 캡처 |

> 실제 주민 아이디는 이 노트에 옮기지 않았어요. 캡처도 가짜 주민(`demo=30`)으로 뽑았어요.
