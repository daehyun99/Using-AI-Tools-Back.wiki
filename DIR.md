## app 구조
```
app
├─api
│  ├─exceptions.py
│  ├─request.py
│  └─response.py
├─common
│  ├─status.py
│  ├─const.py
│  ├─lifespan.py
│  ├─logger.py
│  ├─utils.py
│  └─config.py
├─database
│  ├─conn.py
│  └─schema.py
├─prompt
│  ├─[프롬프트1]
│  └─[프롬프트2]
├─routes
│  ├─FileManager.py
│  ├─VideoManager.py
│  ├─TranslateManager.py
│  └─PipeLine.py
├─services
│  ├─videomanage.py
│  ├─filemanage.py
│  ├─translatemanage.py
│  ├─promptmanage.py
│  └─llm_models.py
├─test
│  └─[테스트 코드]
├─tmp
│  ├─docs
│  │  ├─[문서1]
│  │  └─[문서2]
│  └─videos
│     ├─[영상1]
│     └─[영상2]
├─docker-compose.yml
├─Dockerfile
├─init.sql
│
├─main.py
├─models.py
├─requirements.txt
└─README.md
```

- routes/💬💬Manager.py → 라우트 핸들러 (API 엔드포인트)
    - 클라이언트 요청을 처리하고, 서비스 계층(services)을 호출하여 응답을 반환하는 역할.
    - 예외 처리는 여기서 try-except로 감싸거나, FastAPI의 예외 처리 기능을 활용.
    - 예시: TranslateManager.py는 번역 관련 API 요청을 받고, translatemanage.py를 호출.

- services/💬💬manage.py → 비즈니스 로직 (실제 기능 수행)
    - 데이터 가공, 모델 호출, 파일 처리 등 핵심 로직을 수행.
    - routes에서 요청을 받아 필요한 처리를 수행한 후 결과를 반환.