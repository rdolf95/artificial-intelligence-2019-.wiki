# Artificial Intelligence
## Programming Assignment 3 : Genetic Algorithm 

### Table of Contents
1. [How to use](#how-to-use)
2. [Symbols and Formulas](#symbols-and-formulas)   
3. [Implementation](#implementation)
4. [결과분석](#결과분석)


### How to use
1. assignment4 디렉토리에는 파이썬 파일 assignment4.py 와 unix 실행파일 assignment4 가 있다.
2. 파이썬 인터프리터를 이용해 사용하려면 다음을 입력하여 사용한다.

```
python assignment4.py

(mac os 에서는)
python3 assignment4.py
``` 

3. 실행파일을 이용해 실행하려면 다음을 입력한다.

```
./assignment4
```

4. 프로그램이 실행되면 N 을 입력받고, 입력된 N 에 대해 N-queens 문제의 답을 출력한다.

5. 프로그램 실행 예시
![스크린샷_2019-11-02_오후_12.45.12](/uploads/4f7e95ed0d54f9db67afc793ae46da6f/스크린샷_2019-11-02_오후_12.45.12.png)


### Symbols and Formulas

1. Symbols (variables)
각 column 별로 symbol 을 설정해 queen 들의 row 위치를 값으로 갖게 한다.

```python
X = [Int("x_%s" % (row)) for row in range(N)]
```

2. Formulas (constraints)
3 개의 formulas 를 설정했다.

* Domain constraints : 각 symbol 들이 갖을 수 있는 값의 범위를 설정한다.
그 값들은 Queen 들의 row 상 위치 이므로 1~N 의 값을 갖을 수 있다.
```python
domain = [And(X[row] <= N, X[row] >=1) for row in range(N)]
```

* Row constraints : 각 row 는 하나의 queen 만 갖을 수 있다. 즉, symbols 가 서로 다른 값을 갖어야 한다.
``` python
rowConst 
	= [(X[i] != X[j]) for i in range(N) for j in range(i+1, N)]
```

* Diagonal constraints : 각 queen 은 대각선 방향으로 서로 attack 할 수 없는 위치여야 한다.  서로의 row 상 위치의 차이가 column 상 위치의 차이와 같으면 안된다.

```python
digConst 
	= [And((X[j] - X[i]) != (j - i), (X[j] - X[i]) != (i - j))
	for i in range(N) for j in range(i+1,N)]
```


### Implementation

1. 문제에서 사용할 N 을 입력받고, 시간 측정을 시작한다.
```python
print("N: ")
N = int(input())
start = time.time()
```

2. 위에서 정의한 symbols 와 formulas 를 이용하여 문제를 정의한다.
```python
n_queens_c = domain + rowConst + digConst
s = Solver()
s.add(n_queens_c)
```

3. 정의 된 문제에 대해 constraints 를 만족시키는 모델이 있는지 찾아보고, 있다면 모델을 리스트 형태로 출력한다. 만족하는 모델이 없다면 정답 없음을 출력한다.
```python
if s.check() == sat:
    m = s.model()
    result = []
    for i in range(N):
        result.append(m.evaluate(X[i]))
    print(result)
else:
    print("No answer")
```

4. 마지막으로 소요된 총 시간을 출력한다.
```python
print("elapsed time: ", time.time() - start, " sec")
```


### 결과분석
* 결과 스크린샷  

**N = 4**
Naive version
![naive4](/uploads/89273cecdf598df7573e3f1977562abd/naive4.png)

Improved version
![n4](/uploads/94ed48f294051de93de35274ca75a14a/n4.png)

**N = 8**
Naive version
![naive8](/uploads/7f811889a543e88dc2c0dd4006b736a2/naive8.png)

Improved version
![n8](/uploads/9ab665d293870e0b14b18d8b70e45f6d/n8.png)

**N = 12**
Naive version
![naive12](/uploads/b102fa02c302353bf49d2d6a4aeff5a7/naive12.png)

Improved version
![n12](/uploads/76b86ec216aa68c376d166a60eb42dfc/n12.png)

**N = 16**
Naive version
![naive16](/uploads/e27028104e4da8514936a3311caf476d/naive16.png)

Improved version
![n16](/uploads/c16fcfe24fcd9266be28654810a45c13/n16.png)


**N = 20**
Naive version
![naive_20-1](/uploads/4354453b46c80deed5f8d78e34f8f5d1/naive_20-1.png)
(... 배열이 너무 길어 출력이 정상적으로 되지 않을것으로 보인다.)
![naive20-2](/uploads/7d3b63948642c7a09f9ad8fe6673509b/naive20-2.png)

Improved version
![n20](/uploads/5bdc96b6cf407c569c8104736acc02da/n20.png)



1. Column 마다 variable 을 할당하여 모델을 찾는 이 방법이 전체 타일마다 variable 을 할당 했을 때 보다 훨씬 좋은 성능을 보여주었다.

2. N 이 커질수록 성능의 차이가 크게 나는것을 확인 할 수 있었다.  
N = 4 : 약4배  
N = 8 : 약36배  
N = 12 : 약83배  
N = 16 : 약225배  
N = 20 : 약692배  
그 이유는 variable 의 개수가 제곱배로 늘어남에 따라 모델의 개수의 차이가 N 이 클수록 많이 나기 때문이라고 생각한다.

3. 즉, sat solver 를 이용하여 문제에 맞는 모델이 있는지 확인하기 위해서는 각 variable 의 개수와 각 variable 에 할당 될 수 있는 value 의 개수를 적절히 조절하여 전체 모델의 개수가 적어지게 만들어야 효율적으로 문제에 맞는 모델을 찾을 수 있을 것이다.
