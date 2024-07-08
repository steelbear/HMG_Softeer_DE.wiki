# `logging`
- 파이썬에서 로크 기능을 관리하는 내장 라이브러리
  - 로그 파일 지정
  - 로그 정책 지정
  - 로그 형식 지정
  - 직관적인 로깅 함수

```python
import logging


logging.basicConfig(
    filename='elt_project_log.txt', # 로그 파일
    format='%(asctime)s, %(message)s', # 로그 형식
    datefmt='%Y-%b-%d-%H-%M-%S', # 타임스템프 형식
    level=logging.INFO) # 로그를 저장할 단계

logging.debug('log debug')
logging.info('log info')
logging.error('log error')
```