# silu.at

silu.at 사이트 사양 문서

## Color scheme

### 개요
- Light, Dark 두 가지의 color scheme을 제공한다.
- 기본 설정으로는 사용자 시스템 설정의 Light, Dark 모드 설정을 따른다.
- 사용자가 직접 Light, Dark 모드를 설정할 수 있도록 UI 및 기능을 제공한다.

### 사용자 설정값의 저장
- Color scheme 설정값은 local storage에 저장한다.
- local storage에 키값은 `color-scheme`을 사용한다.


### color scheme 값의 종류와 의미
- `system`: 기본값, 사용자의 시스템 light, dark 설정을 따른다.
- `light`: Light mode color scheme을 사용한다.
- `dark`: Dark mode color scheme을 사용한다.