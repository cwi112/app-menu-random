# 메뉴 뽑기

내가 등록한 메뉴 중에서 오늘 점심을 무작위로 골라 주는 앱입니다.

<img src="docs/screenshot.png" width="240" alt="메뉴 뽑기 화면">

## 주요 기능

- 슬롯머신처럼 굴러가다 멈추는 메뉴 뽑기
- 바로 전에 뽑힌 메뉴는 연달아 나오지 않음
- 메뉴 추가 · 수정 · 밀어서 삭제 · 되돌리기
- 기기에 저장, 다크 모드

## 사용 기술

Flutter, `ChangeNotifier`, `shared_preferences`

뽑기 규칙(`MenuStore`)과 화면을 나눠, 규칙만 따로 테스트합니다.

## 실행

```bash
fvm flutter pub get
fvm flutter run
```

배포 방법은 [docs/DEPLOY.md](docs/DEPLOY.md)에 있습니다.

## 출처

그림 [Fluent Emoji](https://github.com/microsoft/fluentui-emoji)(MIT) · 아이콘 [Lucide](https://lucide.dev)(ISC) · 글꼴 [Pretendard](https://github.com/orioncactus/pretendard)(OFL)
