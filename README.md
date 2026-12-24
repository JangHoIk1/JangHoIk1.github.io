# GitHub Pages 사용자 사이트 루트(`https://janghoik1.github.io/`) 준비 파일

## 왜 필요한가

- Google AdSense에 사이트 **`janghoik1.github.io`**(도메인 기준)를 등록했는데, 소유 확인이 **"사이트를 확인할 수 없습니다"**로 실패했습니다.
  - 이유: `https://janghoik1.github.io/` 루트가 **404(GitHub Pages "Site not found")**입니다. 머니툴스는 `Web-Programming` 저장소의 `gh-pages` 브랜치라 `https://janghoik1.github.io/Web-Programming/` 경로에만 있고, 루트를 서비스하는 `JangHoIk1.github.io` 저장소가 없습니다.
  - AdSense 소유 확인(스크립트/메타태그)과 `ads.txt` 확인은 모두 **도메인 루트**를 봅니다. (`/Web-Programming/ads.txt`는 Google이 읽지 않음)
- 이 폴더의 파일을 `JangHoIk1.github.io` 저장소(Public) 루트에 올리고 GitHub Pages를 켜면:
  - `https://janghoik1.github.io/` → 머니툴스 소개·계산기 6종 링크 랜딩 페이지(AdSense 스크립트 포함)
  - `https://janghoik1.github.io/ads.txt` → `google.com, pub-8363592531094246, DIRECT, f08c47fec0942fa0`
  - AdSense 사이트 목록에서 **확인** 버튼을 다시 누르면 소유 확인이 통과됩니다.

## 남은 1단계 (사용자/메인 에이전트)

1. https://github.com/new 에서 저장소 이름 **`JangHoIk1.github.io`** (Public, README 추가 안 함) 생성
2. Pickle 앱 GitHub 연결에서 새 저장소 접근 허용 (https://github.com/apps/pickle/installations/new)
3. 그다음은 명령 두 줄:

```bash
cd work/side-income/github-pages-root
git init -b main && git add . && git commit -m "feat: 머니툴스 루트 랜딩 페이지 + ads.txt (AdSense pub-8363592531094246)"
git remote add origin https://github.com/JangHoIk1/JangHoIk1.github.io.git
git push -u origin main
gh api -X POST repos/JangHoIk1/JangHoIk1.github.io/pages -f 'source[branch]=main' -f 'source[path]=/'
```

4. `https://janghoik1.github.io/` 와 `https://janghoik1.github.io/ads.txt` 가 200인지 확인
5. AdSense → 사이트 → `janghoik1.github.io` → "코드를 삽입했습니다" 체크 → **확인** 클릭

> 참고: GitHub App(Pickle)은 `createRepository` 권한이 없어 저장소 생성 자체는 대행할 수 없었습니다(2026-12-25 00:53 403 `Resource not accessible by integration`). 저장소가 만들어지면 push·Pages 설정은 위 명령으로 바로 진행 가능.
