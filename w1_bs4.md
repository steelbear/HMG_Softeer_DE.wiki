# Beautiful Soup 4
- HTML이나 XML과 같은 마크업 언어로 작성된 텍스트 파싱을 도와주는 라이브러리

```python
from bs4 import BeautifulSoup


soup = BeautifulSoup(text, 'html.parse') # (파싱할 텍스트, 파싱 함수)

soup.find('a') # 가장 먼저 발견되는 태그 찾가

# attribute 추가로 검색
tag = soup.find('a', href='...')
soup.find('a', classes=['...'])
soup.find('a', attrs={'value': '0'}) 

# 해당하는 모든 태그 검색
soup.findall('a')

# 태그 속 컨텐츠
tag.content
tag.text

# 부모, 자식, 형제 태그
tag.parent
tag.child
tag.children
tag.next_sibling
tag.prev_sibling

# 검색으로 부모 태그와 형제 태그 검색
tag.find_parent(...)
tag.find_next_sibling(...)
```