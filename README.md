# 나주상회 공식 소개 페이지 — 웹 배포용 폴더

이 폴더는 그대로 웹 호스팅에 올리면 동작하는 정적 사이트입니다. 빌드 도구·서버·JS가 필요 없습니다.

```
site/
├── index.html      # 페이지 (약 30KB)
└── assets/         # 리사이즈된 사진 7장 (WebP, 합계 약 534KB)
    ├── hero.webp   800×922   매장 매대 (상단 히어로)
    ├── owner.webp  720×957   사장님 매장 컷
    ├── face.webp   280×373   사장님 프로필 (서명란)
    ├── hoe.webp    700×700   삭힌홍어(홍어회)
    ├── muchim.webp 700×700   홍어무침
    ├── mix.webp    700×546   무침 버무리는 컷
    └── market.webp 660×740   양동시장 매대
```

## GitHub Pages에 올리기 (예시)

```bash
cd site
git init
git add .
git commit -m "나주상회 공식 소개 페이지"
git branch -M main
git remote add origin https://github.com/<계정>/<저장소>.git
git push -u origin main
```
저장소 Settings → Pages → Branch `main` / `/ (root)` 저장 → `https://<계정>.github.io/<저장소>/` 로 열립니다.
개인 도메인을 붙이면 그 주소가 대표 웹사이트 주소가 됩니다.

## 수정할 때

- 문구·가격은 `index.html` 안에서 직접 고치면 됩니다(별도 데이터 파일 없음).
- 사진을 바꾸려면 `assets/`의 같은 파일명으로 교체하면 됩니다(권장: 가로 800px 이하 WebP/JPEG).
- 두 버전(단일 HTML·호스팅 폴더)을 동시에 다시 만들려면 워크스페이스의 `work/naju-site/build.py`를 실행하세요.
  원본 사진 경로와 리사이즈 폭은 그 스크립트 상단 `SRC`에 정리되어 있습니다.

## 확인이 필요한 값 (현재 비어 있음)

- 사업자등록번호 / 통신판매업 신고번호 — 스마트스토어(나주상회)와 당근·2호점(피쉬커머스)의 사업자 명의가 달라 임의로 적지 않았습니다. 확정 후 푸터에 추가하면 됩니다.
- 매장 정기 휴무일·영업시간 — 확인되지 않아 "방문 전 연락" 문구로 대체했습니다.
