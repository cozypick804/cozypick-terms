# CozyPick 서비스 이용약관 페이지

Google Play에 올리는 앱과 CozyPick 웹 서비스에 붙일 **서비스 이용약관(Terms of Service)** 웹 페이지입니다.
파일 하나(`index.html`)로 완결되어 있고, 바깥 라이브러리·CDN·폰트를 쓰지 않아 GitHub Pages, Netlify, 어떤 정적 호스팅에 올려도 그대로 뜹니다.

- 한국어 / English 전환 버튼 내장
- **개별 앱 이름 목록은 두지 않습니다.** "CozyPick이 만들고 배포하는 모든 모바일·웹 서비스에 공통으로 적용됩니다"라는 문구로 안내하므로, 앱을 추가하거나 삭제해도 이 페이지를 고칠 필요가 없습니다.
- 개인정보처리방침 페이지(`cozypick-privacy`)와 같은 레이아웃·색·라이트/다크·접기 카드 방식을 그대로 써서 두 문서가 한 세트처럼 보입니다.
- 결제 및 환불 규정(4번 섹션)은 테두리를 강조해 두었고, 환불 원칙과 예외를 표로 정리했습니다.
- 휴대폰 360px 폭에서도 글자가 크고 읽기 편하도록 만든 모바일 우선 레이아웃
- 다크 모드, 인쇄(PDF 저장) 지원
- 개인정보(전화번호·생년월일 등)는 들어 있지 않습니다. **문의 이메일만** 넣으면 됩니다.

---

## 1. 고칠 곳은 딱 한 군데

`index.html` 맨 위 `<script>` 안의 `CONFIG` 입니다.

```js
const CONFIG = {
  brand: "CozyPick",
  contactEmail: "cozypick804@gmail.com",  // ★ 연락 이메일
  effectiveDate: "2026-12-21",            // 시행일 (약관을 고친 날)
  privacyUrl: "https://cozypick804.github.io/cozypick-privacy/"
};
```

`contactEmail`은 현재 **cozypick804@gmail.com** 으로 설정되어 있습니다. 이 값 하나로 페이지의 모든 문의 표시와 `mailto:` 링크가 함께 바뀝니다.
`effectiveDate`를 바꾸면 머리말의 시행일·최종 개정일이 함께 바뀝니다.

### 담긴 내용 (한국어 · English 동일 구성)

- **요약 — 한눈에 보기**: 무료 앱 결제 없음 · 유료 콘텐츠 사용 시작 후 환불 불가(원칙) · Google Play·법령 정책 우선 · 기기 내 저장
- **1. 목적 및 적용 범위**: 모바일·웹 서비스 공통, 개인정보처리방침과 함께 적용
- **2. Google Play 서비스 약관 및 정책 준수**: Google Play 배포·결제 시 Google Play 약관·정책 함께 적용, 충돌 시 Google Play 약관 우선
- **3. 서비스 이용 및 변경·중단, 기기 내 저장**: 개인적 이용 권한, 오프라인·기기 내 저장, 서비스 변경·중단, 업데이트
- **4. 결제 및 환불 규정** (강조 박스)
  1. 무료 앱에는 유료 결제가 적용되지 않음
  2. 유료 서비스는 Google Play 결제 시스템을 통해 결제, 구독 자동 갱신·해지
  3. **디지털 콘텐츠 특성상 결제 후 사용이 시작되거나 제공이 개시된 경우 원칙적으로 환불(청약철회) 불가** + 유형별 표
  4. **예외 — Google Play 환불 정책 및 관련 법령(전자상거래법상 청약철회, 앱 오류·중복 결제·서비스 미제공 등)이 우선**
  5. 환불 요청 방법 — Google Play 고객센터 또는 `cozypick804@gmail.com`
- **5. 금지 행위 및 지식재산권**: 무단 복제·배포·역설계 금지, 이용자가 만든 내용의 권리는 이용자에게
- **6. 면책 조항**: 참고용 정보(사주·날짜·계산 등)의 한계, 기기 내 데이터 백업 책임, 제3자 서비스·불가항력
- **7. 약관 변경, 준거법 및 관할**: 대한민국 법령, 소비자보호법령 우선
- **8. 문의**: `cozypick804@gmail.com` · 개인정보처리방침 링크

### ⚠ 법률 문구를 고칠 때

- 환불 원칙("사용 시작·제공 개시 후 원칙적으로 환불 불가")은 **반드시** 바로 뒤의 예외 조항("Google Play 환불 정책 및 전자상거래법 등 관련 법령이 우선")과 함께 두세요. 예외를 빼면 소비자보호 법령·Google Play 정책과 충돌할 수 있습니다.
- "법령상 소비자의 권리를 제한하지 않습니다" 문구도 유지하세요.
- 이 페이지는 일반적인 정보 제공을 위한 초안 성격이 있으므로, 중요한 사업 변경 전에는 법률 전문가의 확인을 받는 것이 안전합니다.

---

## 2. 올라가 있는 곳 (GitHub Pages)

- 저장소: https://github.com/cozypick804/cozypick-terms (Public)
- 공개 주소: https://cozypick804.github.io/cozypick-terms/
- 짝 문서 — 개인정보처리방침: https://cozypick804.github.io/cozypick-privacy/

고칠 내용이 있으면 저장소의 `index.html`을 직접 고치거나 새 파일을 올리면 1~2분 뒤 주소에 반영됩니다.

### 처음부터 다시 만들 때

1. GitHub에서 새 저장소 `cozypick-terms`를 만듭니다. (**Public** — 무료 플랜에서 Pages를 쓰려면 공개여야 합니다)
2. 이 폴더의 `index.html`, `README.md`를 저장소 최상위에 올립니다.
3. 저장소 `Settings → Pages` → **Source: Deploy from a branch**, Branch: `main`, Folder: `/ (root)` → **Save**
4. 1~2분 뒤 `https://cozypick804.github.io/cozypick-terms/`가 열립니다.

### 확인해 둘 것

- 시크릿 창에서도 로그인 없이 열리는지
- 한국어/English 버튼이 모두 동작하고, 영어 본문에도 결제·환불 규정이 그대로 나오는지
- 4번 섹션에 환불 원칙·예외·문의처가 보이고, 개별 앱 이름 목록이 없는지
- 다크 모드와 360px 화면에서 글자가 넘치지 않는지
- 문의 이메일 링크(`mailto:cozypick804@gmail.com`)가 동작하는지

## 3. 앱에 링크할 주소

- 개인정보처리방침: `https://cozypick804.github.io/cozypick-privacy/`
- 서비스 이용약관: `https://cozypick804.github.io/cozypick-terms/`
