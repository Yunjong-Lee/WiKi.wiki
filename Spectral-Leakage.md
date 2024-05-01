## A. 쩡의
- Time Domain → Frequency Domain 변환시, 원래의 신호에는 포함되어 있지 않은 주파수 성분이 관측되는 현상.
원래의 주파수 성분의 에너지가 완전히 관측되지 않는 문제가 있다.


## B. 설명  
- 실제 진동데이터는 연속적으로 나타나는 무한 신호이나, 디지털 장치로 얻을 수 있는 데이터는 전체 데이터 중 측정을 시도한 시간동안만 수집된 유한 신호이다. 그래서 데이터를 측정하지 못한 측정 전과 후 시간 동안 발생한 신호는 추정을 통해 얻는다.  

![유한신호](https://oopy.lazyrockets.com/api/v2/notion/image?src=https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F5bef96bf-d2d3-4a84-a113-71e04048b6b6%2FUntitled.png&blockId=cb223b99-8aae-496b-948e-ac853040e28d)  

- 푸리에 변환은 신호가 주기성을 갖고 반복된다는 가정을 바탕으로 측정한 신호가 측정하지 못한 시간 동안에도 반복된다고 가정하여 나머지 신호를 알아내는 방식(측정한 신호를 이어붙여 무한신호로 만드는 방식)이다.  

![측정한 신호를 이어붙여 만들어진 무한신호](https://oopy.lazyrockets.com/api/v2/notion/image?src=https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F5bef96bf-d2d3-4a84-a113-71e04048b6b6%2FUntitled.png&blockId=d171dde7-7264-425a-8c0e-3c286a7e0a2b)  

- 이와같이 유한 신호를 무한 신호로 바꾼 후 푸리에 변환을 통해 frequency domain으로 바꿀 때, Spectral Leakage 현상이 나타난다.  
> 1초 측정 case : Freq. Domain은 19Hz~24Hz까지 퍼짐 현상 았음  
> 4초 측정 case : Freq. Domain은 거의 정확함  

## C. 원인  
### C.1. 측정 시간  
- Time domain을 Fourier 급수를 이용하여 Transform 할 때,  
주파수의 시간적분의 범위는 $- \infty \sim \infty$이다.  

&emsp; &emsp; $X(f) = \int ^\infty _{-\infty} e^{-j 2 \pi f t}x(t) dt$  
하지만 실제 현장에서 진동을 무한대로 측정하는 것은 불가능하기 때문에 Spectral Leakage 현상이 발생한다.  
> 즉, 계산에서는 시간이 무한대로 적용되지만, 실제 측정한 시간이 유한하다 보니 그 시간만큼 파형이 그려내는 범위에 누락이 발생.  
> 파도가 철썩~하고 칠 때 사진을 찍으면, 파도가 오르내리는 전체 파형이 아닌 한 순간만 찍히는 현상이라고 이해하면된다.  

- Sampling Rate가 3330일 때 약 22Hz의 Waveform을 만들고, Fast Fourier Transform(고속 푸리에 변환)을 하면
![FFT](https://oopy.lazyrockets.com/api/v2/notion/image?src=https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F96faf4f0-8d35-4236-9c24-fe884e5a918d%2FUntitled.png&blockId=39685c0c-fd7c-46bd-abad-dcc05724263c)  






