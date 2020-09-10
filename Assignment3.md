# Artificial Intelligence
## Programming Assignment 3 : Genetic Algorithm 

### Table of Contents
1. [How to use](#how-to-use)
2. [Parameters](#parameters)
3. [Modeling](#modeling)
4. [Implementation](#implementation)
5. [결과분석](#결과분석)


### How to use
1. assignment3 디렉토리에 3개의 java 파일 Board.java, GeneticAlgorithm.java, SearchTest.java 가 있다.
2. 컴파일을 위해 다음을 입력한다.

```
$ javac *.java -d .
```

3. 컴파일이 완료되면 3개의 class 는 assignment3 package 로 묶여있으므로 assignment3 디렉토리가 생긴다.
4. 프로그램의 main method 는 SearchTest class 에 있다. 실행을 위해 다음을 입력한다.

```
$ java assignment3.SearchTest [N] [출력파일 절대경로]
```

5. 실행 후 출력파일의 절대경로에 resultN.txt 가 생성되는것을 확인 할 수 있다.
6. 또한 assignment2 디렉토리에  runnable jar 파일을 생성해 놓았으니 jar 파일을 이용해 프로그램을 실행 할 수도 있다.

```
$ java -jar 2015004493_assignment3.jar [N] [출력파일 절대경로]
```

프로그램 실행 예시 스크린샷
![스크린샷_2019-10-12_오후_4.56.42](/uploads/b58ffc5a0aaae72651db3d723fa5df5e/스크린샷_2019-10-12_오후_4.56.42.png)
![스크린샷_2019-10-12_오후_4.58.13](/uploads/c27d4ea441b53c414848605b8a9c36f7/스크린샷_2019-10-12_오후_4.58.13.png)

### Parameters

##### Population
Population 이 너무 적으면 다양성이 떨어져 정답을 찾을 수 없을 확률이 높아지고, population 이 너무 많으면 다음 세대를 generate 하고 각 individual 이 정답인지 판별 하는데 너무 많은 시간이 걸린다. 여러번의 test 결과 10000 이 적당 하다고 생각하여 10000 으로 설정 하였다.

##### Parent selection rate
한 세대에서 다음 세대로 넘어 갈 때 같이 넘어가는 parent 들이 있다. 이 parent 의 숫자를 너무 적게 하면 좋은 방향으로 세대가 진행 될 확률이 적어지는 반면 parent 의 숫자를 너무 크게 하면 다양성이 줄어들어 정답을 찾을 수 없을 확률이 높아진다. 여러번의 test 를 통해 총 population 의 10% 로 설정 하였다.

##### Mutation rate
다양성을 추가하기 위해서 돌연변이가 생길 수 있도록 하였다. 돌연변이가 너무 많아지면 세대가 좋은 방향으로 진행 될 확률이 떨어진다. 여러번의 test 를 통해 총 population 의 5% 로 설정 하였다.

##### Tournament candidates
Parent selection 을 할 때 tournament 방법으로 하는데, 한번의 tournament 에서 parent 후보 가 너무 적다면 좋은 방향으로 세대가 진행 할 수 없다. 반면 후보가 너무 많다면 매 tournament 마다 시간이 오래 걸리기 때문에 성능이 떨어진다. 후보가 100 이상이면 한 generation 에서 다음 generation 으로 넘어가는데 시간이 너무 오래 걸려 100 으로 설정 하였다.

### Modeling

##### Individual
각 individual 은 배열 된 queen 들이 있는 체스판이라 생각 하였다. Board class 로 구현을 하였는데, 각 queen 들의 column 별 row 의 위치와 각 queen 들이 다른 queen 들과의 conflict 개수 등을 정보로 갖고 있다.

##### Gene
Gene 은 각 column 별 queen 들 의 위치로 설정 하였다. 즉, 세대가 넘어 갈 때 부모의 queen 들 의 위치를 상속 받는다.

##### Fitness
가장 fit 한 individual 은 queen 간의 conflict 가 전혀 없는, 즉, 문제의 정답일 때의 individual 이다. 얼마나 fit 한지를 판별 하기 위해 체스 보드 위의 queen 간의 conflict 수를 구해 fitness (Board class 의 score) 로 설정 하였다.

##### Parent selection
Parent selection의 방법은 tournament 방법을 사용하였다. 100 개의 parent 후보를 전체에서 무작위로 선택하고, 그 중 가장 fit 한 후보를 parent 로 선택한다.

##### Cross over operator
Parent selection에 의해 선택된 parent 중 무작위로 서로 다른 2개의 individual 을 선택한다. 선택된 2개의 father, mother individual 에서 각각의 gene 들에 대해 father individual 에서 상속 받을지 mother individual 에서 상속 받을지 무작위로 선택하여 father 와 mother 의 gene 이 섞인 새로운 Individual 이 생성된다.

##### Mutation operator
Mutation operator 는 처음 모델링 할 때는 아예 새로운 individual 을 생성 하여 기존 individual 을 대체 하려 했는데, 그런 방식으로는 generation 이 정답으로 가까워 지는 시간이 너무 오래 걸렸다. 따라서 하나의 gene 만 random 으로 변경한다.

##### Random restart
Genetic algorithm 을 실행 하다보면 경우에 따라 local maximum 의 fitness 를 갖는 individual 들이 살아 남아 계속 다음 세대를 생성 하여 cross over 로는 정답을 찾을 수 없는 경우가 생긴다. 이것은 세대가 여러번 진행 되어 대부분의 individual 이 거의 동일한 형태를 갖을 때 발생한다. 이 상황을 탈피 하기 위해 세대가 너무 여러번 진행 되었을 때 (100 세대 이상) restart 를 하여 algorithm 을 다시 실행한다.


### Implementation

#### Board class
Hill climbing 에서 처럼 체스 판 위의 queen 들이 서로 몇개의 conflict 를 갖고 있는지를 heuristic 으로 설정하여 각 board 의 점수를 구했다. 점수가 낮을수록 fit 한 individual 이 되고 점수가 0 이면 정답인 individual 이다.

```java
public int calScore() {
		int score = 0;
		for(int i=0; i<lines; i++) {
			int current = pieces[i];
			for(int j=i+1; j<lines; j++) {
				int compared = pieces[j];
				if(current == compared) {
					score++;
				}
				if(current + (i-j) == compared) {
					score ++;
				}
				if(current - (i-j) == compared) {
					score ++;
				}
			}
		}
		this.score = score;
		return score;
	}
```


#### GeneticAlgorithm class
* Genetic algorithm 을 사용하기 위해서 searchSolution method 가 호출 된다.

```java
public Board searchSolution() {
	while(restart<100) {
		makeRandomGeneration();
		while(generation < 100) {
			for(int i = 0; i<population; i++) {
				if (boards[i].getScore() == 0) {
					return boards[i];
				}
			}
			boards = nextGeneration();
			mutation();
			generation++;				
		}
		generation = 0;
		restart++;
	}
	return null;
}
```

* 처음 genetic algorithm 을 시작하기 위해 입력된 population 만큼 random individual 을 만든다.

```java
private int[] makeRandom() {
	int[] randomBoard = new int[lines];		
	for(int i = 0; i<lines; i++) {
		randomBoard[i] = random.nextInt(lines);
	}
		return randomBoard;
}

private void makeRandomGeneration() {
	for (int i = 0; i< population; i++) {
		boards[i] = new Board(lines, makeRandom(),0);
	}
}
```

* 한 세대의 모든 individual에서 정답이 있는지 확인 한 후 정답이 있다면 정답 board 를 반환 하고, 정답이 없다면 다음 세대를 생성한다.

```java
private Board[] nextGeneration() {
	Board father, mother; 
	Board newGeneration[] = new Board[population];
	for(int i = 0; i < selectionNum; i++) {
		newGeneration[i] = tournament();
	}
	for(int i = selectionNum; i < population; i++) {
		father = boards[random.nextInt(selectionNum)];
		do {
			mother = boards[random.nextInt(selectionNum)];
		}
		while(father == mother);
		newGeneration[i] = crossOver(father.getPieces(), 
										mother.getPieces());
	}
	return newGeneration;
}
```

* Parent selection 으로 다음 세대로 넘어가는 individual 의 수 만큼 tournament 를 진행 하여 parent 를 선택하고, 나머지 population 은 cross over 를 통해 생성한다.

* tournament 에서는 random 으로 후보의 수 (100개) 만큼 individual 을 선택하고, 가장 fit 한 individual 을 parent 로 선택한다.

```java
private Board tournament() {
	Board candidates[] = new Board[candidatesNum];
	for(int i = 0; i < candidatesNum; i++) {
		candidates[i] = boards[random.nextInt(population)];
	}
	Arrays.sort(candidates);
		return candidates[0];
}
```

* Cross over 는 selector 라는 변수에 0 이나 1 을 각 gene 마다 무작위로 선택 한 후에 0일때는 father 의 gene 을, 1 일때는 mother 의 gene 을 상속받고, 모든 gene 을 상속 받은 뒤 새로운 individual 을 생성한다.

```java
private Board crossOver(int[] father, int[] mother) {
		int selector;
		int newPieces[] = new int[lines];
		for(int i=0; i< lines; i++) {
			selector = random.nextInt(2);
			if(selector == 0) {
				newPieces[i] = father[i];
			}
			else {
				newPieces[i] = mother[i];
			}
		}
		return new Board(lines, newPieces, generation);
	}
```


* Cross over 까지 완료 하여 다음세대를 생성 하였다면, mutation 으로 다양성을 보강 해준다. 무작위로 돌연변이 될 individual 을 선택 한뒤, 무작위로 하나의 gene 을 선택하여 그 gene 을 무작위의 값으로 바꾼다.

```java
private void mutation() {
	int mutating;
	int pieces[] = new int[lines];
	for(int i = 0; i<mutationNum; i++) {
		mutating = random.nextInt(population);
		pieces = boards[mutating].getPieces();
		pieces[random.nextInt(lines)] = random.nextInt(lines);
		boards[mutating].setPieces(pieces);
	}
}
```

* 위의 방법으로 세대를 거듭해나가다 100 번째 세대가 넘도록 정답을 찾을 수 없다면 정답을 찾을 가능성이 매우 적은 population 이라 판단하고 restart 한다.


### 결과분석
Population 10000, Selection reate 10%, Mutation rate 5%  
  
N = 10
![n10](/uploads/bba06d464cac7d876eadf8f6a2cb96f2/n10.png)
  
N = 20
  
![n20](/uploads/1d84142f0b9fd19d0f5b4e29a8c81315/n20.png)
  
N = 30
  
![n30](/uploads/0d4dbdd17c63e27c9950e2596715b3c1/n30.png)

* 평균적으로 restart 횟수는 5번 미만으로 나오고, N 이 커질수록 많은 generation이 필요하지만, 평균 50 generation 이면 N = 30 까지 정답을 찾을 수 있었다.
* N = 30 이상부터는 시간이 너무 오래 걸려 평균을 구하는 의미가 없을것이라 생각하여 생략 하였다.
---

N = 20 Selection reate 10%, Mutation rate 5%  
  
Population = 20000
  
![n20_p20](/uploads/fafe00509276d7644692e98add07898b/n20_p20.png)
  
Population = 5000
  
![n20_p5](/uploads/351911df99e1a7bf04f7abb89a0f36ae/n20_p5.png)
  
* Population 이 많아 질수록 적은 수의 Generation 으로도 정답을 찾을 수 있었지만, 한 generation 에 대해 연산 하는데 시간이 오래 걸려 전체적인 시간이 오래 걸린다는것을 발견 하였다.
* Population = 10000 일때와 비교했을 때 20000 일때의 성능이 더 좋은데, N 이 커질 수록 필요한 generation 이 늘어나기 때문에 N = 20 이상에서는 population 이 10000 일때 가장 성능이 좋았다. (Population 이 20000 일때 N = 30 정도로 search 를 하였을 때 30 초 이상의 시간이 걸려 보고서에는 생략 하였습니다.)
---

N = 20, Population 10000, Selection reate 10%, **Mutation rate 10%**
  
![n20_m10](/uploads/a9b60a7d46c0cbdc20128950b0264979/n20_m10.png)
  
* Mutation rate 는 성능에 큰 영향을 끼치지는 않았지만, Mutation 을 하지 않았을 때에는 성능이 훨씬 좋지 않았기 때문에 적당한 정도의 Mutation 이 있느냐 없느냐가 중요한것으로 보인다.
---

N = 20, Population 10000, **Selection rate 5%**, Mutation rate 5%
  
![n20_s5](/uploads/4bc2a62b1dd4bcee152cc4e9235fad09/n20_s5.png)

* Selection rate 를 줄였을 때 많은 차이는 보이지 않았지만 평균적으로 적은 generation 에서 답을 찾을 수 있고, selection 시간 자체가 줄어서 성능이 조금 좋아 진것을 확인 하였다. 그러나 N 이 커질때는 답을 못찾는 횟수가 늘어났다.


##### 구현한 모델링의 장/단점
구현한 모델은 N 이 클때 (30 이상) 에서도 동작 하도록 만들었기 때문에 N 이 20 일때 같이 N 이 작을때는 성능에서 약간 떨어지는 모습을 보였다.   
특히, N 이 2, 3 일 경우에는 답이 없기 때문에 100 개의 generation 생성을 100 번 restart 해서 하기 때문에 매우 오랜 시간이 걸린다.
