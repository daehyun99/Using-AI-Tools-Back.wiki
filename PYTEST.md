## 실행 코드
```sh
pytest tests/ --cov=. -s

# or

pytest tests/ --cov=. --cov-report=term-missing -s
```

## 테스트 목록
1. 통합 테스트 (FastAPI Endpoint)
    - test_integration_speech2text.py
    - test_integration_translate.py
```sh
set RUN_INTEGRATION=true && pytest tests/test_integration_speech2text.py -s --cov=app --cov-report=term-missing

# or

set RUN_INTEGRATION=true && pytest tests/test_integration_speech2text.py -s --cov=. --cov-report=term-missing
```
2. 예외 처리
3. 데이터베이스 연결 및 쿼리 테스트
    - test_database_connection.py
4. 외부 서비스 연동 `mocking` 처리 (?)

## 주의할 점
1. 파일 이름은 `test_*.py` 또는 `*_test.py` 형식이어야 함
2. 테스트 함수는 반드시 `def test_*():` 형태여야 `pytest`가 인식함

## Reference
- [PyTest: 테스팅 프레임워크](https://wikidocs.net/226791)
- [FastAPI 테스트 코드 작성하기. (프로가 되는 길)](https://youtu.be/_ddFPkV5NYA?si=e59tzh7ktfNLIKrv)
- [Jonghyun Park: 파이썬에서 편하게 테스트 케이스 작성하기: pytest, Travis CI, 그리고 도커](https://youtu.be/rxCjxX4tT1E?si=FX6dvLbv4xOTPm3i)