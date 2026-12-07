# 웹 보안 체험 실습

비전공자 대상 2시간 웹 보안 실습 파일입니다. 아래 파일은 수업용 연습 코드이며, 일부러 취약하게 만든 코드가 포함되어 있습니다. 실제 서비스에 그대로 쓰지 마세요.

## 파일
| 파일 | 내용 |
|---|---|
| `index.html` | 실습 메뉴 |
| `lab1-memo.html` | 실습 1 · localStorage 메모 앱 |
| `lab2-guestbook.html` | 실습 2 · 방명록 (innerHTML, 취약) |
| `lab2-guestbook-fixed.html` | 실습 2 · 방명록 (textContent, 수정본) |

## GitHub Pages 배포
1. 이 폴더의 파일을 저장소에 업로드
2. 저장소 Settings → Pages → Branch를 `main` / `(root)` 로 선택 후 Save
3. `https://계정이름.github.io/저장소이름/` 접속

## 실습 3 · 비밀정보 노출 (직접 만들기)
**반드시 가짜 키로만 실습하세요.**
1. 테스트 저장소에 `config.js` 를 만들고 `const API_KEY = "abc123-테스트키";` 커밋
2. `config.js` 삭제 후 다시 커밋
3. Commits 탭에서 이전 커밋을 열어 키가 남아 있는지 확인

## 실습 4 · 점검 항목
- 구글폼 응답 시트 공유 범위, 수집 항목 최소화
- giscus: Discussions 설정, 댓글 관리 권한
