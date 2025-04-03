## 실행 코드
```sh
pytest tests/ --cov=.
```

## 테스트 목록
1. API 라우터 테스트 (FastAPI endpoint)
2. 예외 처리
3. 데이터베이스 연결 및 쿼리 테스트
4. 외부 서비스 연동 `mocking` 처리 (?)

## Reference
- [PyTest: 테스팅 프레임워크](https://wikidocs.net/226791)
- [FastAPI 테스트 코드 작성하기. (프로가 되는 길)](https://youtu.be/_ddFPkV5NYA?si=e59tzh7ktfNLIKrv)
- [Jonghyun Park: 파이썬에서 편하게 테스트 케이스 작성하기: pytest, Travis CI, 그리고 도커](https://youtu.be/rxCjxX4tT1E?si=FX6dvLbv4xOTPm3i)