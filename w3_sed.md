# sed
**S**tream **ED**itor의 약자로, stdout이나 파일 스트림에서 나오는 문자열을 편집할 수 있는 도구
사용법은 regex와 비슷해 익히기도 쉽다

## 핵심 구문
```bash
# 파일에서 가져오기
sed $(rule) $(filename)
or
# stdout에서 가져오기
something | sed $(rule)
```
## Examples
|명령어|동작 내용|
|----|-------|
|sed '/a/d'|a가 포함된 행 삭제|
|sed 's/a//g'|행마다 모든 a만 삭제|
|sed 's/ //g'|행마다 모든 공백 삭제|
|sed '/^$/d'|비어있는 행 삭제|
|sed '/^\s*$/d'|공백만 있는 행 삭제|
|sed 'a\\'|행마다 위, 아래에 공백인 행 추가|
|sed 's/a.*b//'|각 행마다 a로 시작해 b로 끝나는 부분 삭제|
|sed 's/\[//g'|특수문자 '[' 삭제|

# Reference
- https://wiseworld.tistory.com/entry/%EB%A6%AC%EB%88%85%EC%8A%A4-sed-%EB%AA%85%EB%A0%B9%EC%96%B4%EC%9D%98-%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9D%B8-%EC%82%AC%EC%9A%A9%EB%B0%A9%EB%B2%95