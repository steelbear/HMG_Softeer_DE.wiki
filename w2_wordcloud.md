# Word cloud
![image](https://github.com/steelbear/HMG_Softeer_DE/assets/12878951/594b84e8-88bc-4422-9cec-e24b419899ea)

Word cloud란 단어들을 구름처럼 군집을 이루듯 배치한 시각 자료를 말한다. 단어의 크기와 색을 통해 각 단어별의 상대적인 크기나 비율을 나타낸다.
위의 그림은 긍정적/부정적 tweet들을 모으고 단어 빈도를 폰트 크기로 나타낸 Word Cloud다. 이를 통해 각 긍정적 또는 부정적 tweet에서 어떤 단어가 많이 나오는지 한눈에 알 수 있다.

# `wordcloud`
Word cloud를 손쉽게 그릴 수 있도록 도와주는 파이썬 라이브러리다.
```python
pip install wordcloud
```
- [Github Repository](https://github.com/amueller/word_cloud)
- [Official Documentation](https://amueller.github.io/word_cloud/)
  - 간단한 사용법 정도는 알 수 있으나, 그리 자세하게 나오지 않는다.

## 코드
```python
import matplotlib.pyplot as plt
from wordcloud import WordCloud


# WordCloud 생성시 인자값으로 이미지 크기나 불용어 등 다양한 옵션을 추가할 수 있다
wc = WordCloud()

plt.imshow(wc.generate(text)) # text: str
                              # WordCloud가 불용어 제거나 토큰화 등을 스스로 하기 때문에
                              # text에 전처리를 하지 않아도 된다.
                              # 이때 처리된 단어 빈도 수가 객체에 저장된다

wc.to_file('wordcloud.png') # 이미지 파일 저장

word_freq = wc.process_text(text) # text 빈도수 계산 + 텍스트 전처리(불용어 제거, 복수형 명사 단수화 등)
plt.imshow(wc.generate_from_frequencies(word_freq)) # word_freq: dict, collections.Counter
                                                    # 빈도수로 word cloud 그리기
```
