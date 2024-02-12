# [Fourier Transform의 정의](https://blog.naver.com/lagrange0115/221029323023)|작성자 [엠에스리](https://blog.naver.com/lagrange0115)
  - 시간이나 공간에서 샘플링된 신호를 시간 주파수 또는 공간 주파수에서 샘플링된 동일한 신호로 변환하는 데 사용되는 수학 공식
  - 신호 처리에서 푸리에 변환은 신호의 주파수 성분(신호의 중요 특성)을 나타낼 수 있다.
  - n개의 균일하게 sampling된 점을 갖는 백터 x에 대해  
    $y_{k+1} = \displaystyle \sum_{j=0} ^{n-1} \omega ^{jk}xj+1$  
    > where, $\omega = e^{−2πi/n}$은 $n$개의 복소 단위근 중 하나, $j$는 허수 단위, $x$와 $y$에 대해 인덱스 $j$와 $k$의 범위는 $0 - (n-1)$ 시이이다.

# Fourier Series
  - Fourier series는 유한 구간의 정의된 함수를 삼각함수의 합으로 나타낼 수 있다는 것
    ※ fourier series를 무한 구간으로 확장한 것이 푸리에 변환(Fourier transform) 이다.  
  - 푸리에 해석은 푸리에 전개나 푸리에 변환을 이용하여 함수의 주파수 성분을 분석하는 용도로 널리 쓰이고 있다. 특히, 공학에서 소리, 진동이나 전기 전자에서 파형 및 노이즈 분석 등에 이르기 까지 매우 다양한 분야에서 활용되고 있다.





