# Smart-Home Privacy Policy (GitHub Pages)

Google Play Console **계정 삭제 URL** / **개인정보처리방침** 공개용 페이지입니다.

## Play Console에 넣을 URL

저장소를 GitHub Pages로 공개한 뒤:

```
https://<GitHub사용자명>.github.io/smart-home-privacy/
```

## GitHub Pages 활성화

1. GitHub에서 **Public** 저장소 `smart-home-privacy` 생성
2. 이 폴더 내용 push
3. 저장소 **Settings → Pages**
4. **Source:** Deploy from branch
5. **Branch:** `main` / **Folder:** `/ (root)`
6. Save 후 1~3분 대기

## 로컬 push (최초 1회)

```powershell
cd d:\AndroidProjects\Smart-HOME\github-pages
git remote add origin https://github.com/<사용자명>/smart-home-privacy.git
git push -u origin main
```
