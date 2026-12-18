# 이직 현황 보고: 어디에 몰렸고 무엇을 할까

IBM HR Analytics 데이터로 만든 이직 현황 보고 화면입니다. 인사팀장이 경영진에게 어느 조직에 이직이 몰렸는지 보고하고, 진단 착수와 업무량 점검을 요청하는 용도입니다.

- 데이터: 수업용 Google Sheet를 브라우저가 열 때마다 직접 불러옵니다(gviz CSV). CSV 파일은 저장소에 없습니다.
- 계산: 조직과 직무마다 직급별 인원에 전사 동일 직급 이직 비율을 곱해 예상 이직을 구하고, 실제와의 차이로 순위를 매깁니다. 제목과 요청 사항 문장도 이 계산에서 만들어집니다.
- 빌드 없음: `index.html`, `tokens.css`, `base.css` 세 파일이 전부입니다.

## 화면 주소 옵션

- `#view=notes`: 근거와 방법 탭으로 바로 엽니다.
- `#q=1` ~ `#q=3`: 기준 1~3을 선택한 상태로 엽니다. `&job=Sales+Executive`처럼 직무를 함께 지정할 수 있습니다.
- `?motion`: 컴퓨터에 "동작 줄이기"가 켜져 있어도 순위 재정렬 애니메이션을 보여 줍니다. 발표용입니다.

## GitHub Pages로 배포하기

개인 GitHub 계정으로 하세요. 회사 계정이나 조직(Organization)은 쓰지 않습니다.

### 방법 A: 웹에서 올리기 (git 필요 없음, 권장)

1. github.com에 개인 계정으로 로그인합니다.
2. 오른쪽 위 `+` → `New repository`를 누르고, 이름을 `ibm-hr-dashboard`, 공개 범위를 `Public`으로 정한 뒤 `Create repository`를 누릅니다.
3. 새 저장소 화면에서 `uploading an existing file`을 누르고, 이 폴더의 `index.html`, `tokens.css`, `base.css`, `README.md`를 끌어다 놓은 뒤 `Commit changes`를 누릅니다.
4. 저장소 `Settings` → `Pages`로 갑니다. `Source`는 `Deploy from a branch`, `Branch`는 `main`과 `/ (root)`로 정하고 `Save`를 누릅니다.
5. 1~2분 뒤 같은 화면 위쪽에 주소가 나타납니다: `https://<아이디>.github.io/ibm-hr-dashboard/`

### 방법 B: 명령줄로 올리기

이 폴더는 홈 폴더 전체를 잡고 있는 git 저장소 안에 있습니다. **반드시 이 폴더에서 `git init`부터 하세요.** 그러지 않으면 홈 저장소에 커밋됩니다.

```powershell
cd "C:\Users\jmoh\Documents\Codex\2026-12-18\new-chat-2\outputs\ibm-hr-dashboard-pages"
git init -b main
git add index.html tokens.css base.css README.md .nojekyll
git commit -m "IBM HR attrition dashboard"
gh auth status
gh repo create ibm-hr-dashboard --public --source . --push
```

`gh auth status`에 나오는 계정이 개인 계정인지 확인한 뒤에 `gh repo create`를 실행하세요. 그 다음 위 4번처럼 `Settings` → `Pages`에서 `main` / `(root)`를 켭니다.

## 수정한 뒤 다시 올리기

- 방법 A: 저장소에서 `Add file` → `Upload files`로 같은 이름의 파일을 다시 올리면 덮어씁니다.
- 방법 B: `git add` → `git commit` → `git push`.

1~2분 안에 배포된 화면이 바뀝니다. 바로 안 바뀌면 브라우저에서 `Ctrl+Shift+R`로 새로고침하세요.

## 발표 전 확인

- 발표장 네트워크에서 배포 주소를 한 번 열어 시트(1,470명)가 불러와지는지 확인합니다.
- 시트 공개 설정이 바뀌면 화면이 오류 상태로 바뀝니다. 그때는 교수님께 시트 공개 여부를 확인합니다.
- 네트워크가 불안할 때를 대비해 화면 녹화 영상을 백업으로 준비합니다.
