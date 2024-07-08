# SQLite 집계함수 정의하기
- SQLite는 프로시저만 정의할 수 없지, 함수는 정의가능
- `Connection.create_aggretation`함수로 정의

```python
class Top5Mean:
    '''
    상위 5개의 평균을 구하는 SQLite 집계 함수
    '''
    def __init__(self):
        self.nums = []
    
    def step(self, value): # 각 row마다 진행
        self.nums.append(value)

    def finalize(self): # 집계 결과 뽑아내기
        self.nums.sort(reverse=True)

        return sum(self.nums[:5]) / 5.0


conn.create_aggregate('top5mean', 1, Top5Mean) # (SQL내 함수 이름, 파라미터 수, 파이썬 객체)
```