# design-kit

web-hub 앱들(wardrobe/library/fitness/head-console)과 외주 프로젝트에서 재사용하는
디자인 모듈. **컴포넌트는 시맨틱 6변수만 소비한다**는 계약이 전부다.

```
tokens.css       # 시맨틱 6변수 + 상태색 + 타이포/스케일 + 테마 프리셋 3종
components.css   # hub-* 컴포넌트 (버튼/칩/카드/입력/게이지/원장)
demo.html        # 테마 전환 데모 — 브라우저로 열면 됨
```

## 사용법

```html
<link rel="stylesheet" href="tokens.css" />
<link rel="stylesheet" href="components.css" />
```

앱 테마는 6변수만 재정의:

```css
:root { --bg:#101418; --ink:#e8ecef; --muted:#8b969e;
        --line:rgba(232,236,239,.14); --panel:#1a2026; --accent:#d9ff61; }
```

또는 프리셋: `<html data-theme="console">` (paper / console / sepia).

## 배포 방식

- **vendoring 권장**: 두 CSS 를 앱 static/ 에 복사. 원천은 이 레포.
- web-hub 에는 서브모듈로 편입되어 있음 (`design-kit/`).

## 계약 (web-hub#29)

1. components.css 는 `--bg/--ink/--muted/--line/--panel/--accent` 외의 색을 하드코딩하지 않는다.
2. 상태색(`--ok/--warn/--danger`)은 전 테마 공통.
3. 새 컴포넌트는 `hub-` 접두사, 기존 변수만으로 구현.
