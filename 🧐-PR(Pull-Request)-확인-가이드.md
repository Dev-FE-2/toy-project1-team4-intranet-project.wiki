# Pull Request 확인하기

## 1. 현재 작업 중인 내용 임시 커밋
- 현재 작업 중인 내용을 임시 저장해 안전하게 PR 확인하기!
```bash
git add .
git commit -m "WIP"
```

## 2.PR 체크아웃

### Git을 사용해 PR 체크아웃 하기
```bash
git fetch origin

# 브랜치 목록 확인
git branch -r

# 특정 PR 브랜치로 체크아웃
git checkout origin/PR_브랜치_이름
```

### gh를 사용해 체크아웃 하기

1. Github CLI 설치
    - [cli 레포지토리](https://github.com/cli/cli)의 README.md 참조
        - 운영체제에 맞는 설치 방법 확인하기

2. CLI 로그인
    ```bash
    gh auth login
    ```

3. PR 목록 확인
   ```bash
   gh pr list
   ```

4. PR 브랜치로 체크아웃
   ```bash
   gh pr checkout PR_번호
   ```

## 3. PR 내용 확인 후 원래 작업하던 브랜치로 돌아가기

```bash
git checkout 원래_작업하던_브랜치

# 임시 커밋 삭제 후 작업 내용 되돌리기
git reset HEAD~1
```