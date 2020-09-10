# # Artificial Intelligence
## Programming Assignment 2 : Local Search - Hill Climbing 

### How to use
1. assignment2 디렉토리에 2개의 java 파일 HillClimbing.java, SearchTest.java 가 있다.
2. 컴파일을 위해 다음을 입력한다.

```
$ javac *.java -d .
```

3. 컴파일이 완료되면 5개의 class 는 assignment2 package 로 묶여있으므로 assignment2 디렉토리가 생긴다.
4. 프로그램의 main method 는 SearchTest class 에 있다. 실행을 위해 다음을 입력한다.

```
$ java assignment2.SearchTest [N] [출력파일 절대경로]
```

5. 실행 후 출력파일의 절대경로에 resultN.txt 가 생성되는것을 확인 할 수 있다.
6. 또한 assignment2 디렉토리에  runnable jar 파일을 생성해 놓았으니 jar 파일을 이용해 프로그램을 실행 할 수도 있다.

```
$ java -jar 2015004493_assignment2.jar [N] [출력파일 절대경로]
```

프로그램 실행 예시 스크린샷

<img width="1264" alt="스크린샷 2019-09-30 오후 8 19 32" src="https://user-images.githubusercontent.com/52916418/92688362-2fb15f80-f378-11ea-9e33-33f7c40758d4.png">
<br><br><br>
### Algorithm and Objective function
###### Algorithm
* Hill climbing 알고리즘은 local search 로써 현재의 state 의 정보만 갖고 있고, 현재 state 의 neighbor 중 자신보다 높은 (혹은 낮은) 곳으로 이동하며 점차적으로 정답에 가까워지는 search 알고리즘이다.

###### State and action
* N queens 문제를 풀기 위해 queen 들의 각 배치를 state 로 보았고, 한 action 으로는 N 개의 queens 중 하나의 queen 을 자신의 column 안에서 이동 시킬 수 있도록 하였다.(이동의 칸 수는 무제한)
* 즉, 각 queen 이 N 개의 칸으로 이동 할 수 있고, N개의 queen 이 있기 때문에 가만히 있는 경우를 제외한 (N^2) -1 개의 neighbor 를 갖는다.

###### Objective function
* 각 state 에서 다음 state 로 이동을 하기 위해서는 자신보다 높은(낮은) 곳이 어떤 state 인지 알아야 한다. 
* 그것을 위해 objective function 을 만들어 각 state 의 점수를 계산하여 각 state 가 얼마나 높은지(낮은지) 알 수 있게 한다.
* N queens 문제에서는 objective function 을 queen 들이 서로를 공격 할 수 있는 conflict 의 개수로 만들었다.
* 즉, N 개의 queen 중 2개의 queen 들이 서로 공격을 할수 있게 되면 conflict 는 1개 이므로 objective function 으로 구한 점수는 1 이다.
* Objective function 으로 구한 점수가 낮은곳으로 이동하여 최대한 conflict 가 생기지 않도록 이동한다.
* 매 이동 후 goal test 를 통해 state 가 문제의 답인지 확인한다.

###### First - choice
* Objective function 이 완벽한 이론의 기반이 없는 heuristic 함수 이기 때문에 objective function 으로 나온 점수가 가장 낮은 state 라도 그 state 가 정답에 가장 가까운 state 라는것을 보장 할 수 없다.
* 그렇기 때문에 모든 neighbor 의 score 를 검색하며 시간을 소비하는것 보다 현재 state 보다 조금이라도 낮은 점수를 얻은 state 로 이동하여 빠르게 진행한다.

###### Random restart
* Hill climbing 알고리즘을 사용하다보면 local maximum 이나, 주변이 모두 같은 점수를 갖는 state 에 빠져 더이상 진행을 할 수 없게 될 때가 있다.
* 그럴때는 random restart 를 통해 임의의 state 에서 재시작하여 답을 찾아본다.
<br><br><br>

### Implementation

#### HillClimbing class

* 이전 과제에서는 queen 들의 배치를 갖는 체스 판 (Board) 를 객체로 만들었다. 그러나 이번과제를 하며 객체를 생성하는것 자체가 시간이 오래걸려 성능을 높이기 위해서 queen 들의 배치를 배열로 관리 하기로 했다.

* HillClimbing class 는 local search 이기 때문에 현재 state 만 갖고 있으면 된다. 현재 state 인 queen 의 배열을 maxSuccessor 로 저장 하였다. <br>
* 또한 N queens 문제의 N 을 lines 로, random restart 의 횟수를 세고, 제한을 두기 위해 restart, maxRestart 를 멤버 변수로 선언 하였다.<br>
* 그리고 처음과 random restart 때 사용할 random 객체를 만들었다. <br>

```{.java}
private int lines;
private int maxRestart;
private int restart;
private int[] maxSuccessor;
Random random;
```


* 처음시작과 random restart 시에 사용할 새로운 queen 들의 배치를 만들기 위해 makeRandom 함수를 만들었다.

```{.java}
private int[] makeRandom() {
	int[] randomBoard = new int[lines];
	for(int i = 0; i<lines; i++) {
		randomBoard[i] = random.nextInt(lines);
	}
	return randomBoard;
}
```

* get_score 함수로 objective function 을 구현하였다. 각 state 의 score 를 구하여 어느 state 로 이동 해야 할 지 결정 한다. 
* Score 는 낮을수록 답에 가깝다. (score = 0 이면 solution 이다.) Score는 각 queen 이 다른 queen 을 attack 할 수 있는 conflict 가 생기면 각 conflict 마다 score 를 1씩 높힌다. 

```{.java}
public int get_score(int[] pieces) {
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
	return score;
}
```

* goal_Test 함수에서는 n queens 문제의 답인지 확인한다. 구현 방법은 지난 과제와 같다.

* nextSuccessor 함수에서 다음 state 로 이동한다. Queen 들은 자신의 column 안에서 어디로든 이동 할 수 있도록 하였다. 단, 한번의 state 이동마다 하나의 queen 만을 이동시킬 수 있다. 
* 첫번째 column 부터 queen 을 이동시켜 score 가 현재 state 보다 작은 state 를 찾는다. 찾았다면 first - choice 방법으로 처음 찾은 state 를 다음 state 로 선택한다.
* 만약 모든 이동에서 현재 점수보다 적은 점수의 state 를 찾을 수 없다면 false 를 반환 하여 restart 할 수 있도록 한다.

```{.java}
private boolean nextSuccessor() {
	int[] compared = new int[lines];
	int currentScore = get_score(maxSuccessor);
	int[] currentPieces = maxSuccessor;
	for(int i=0; i<lines; i++) {
		for(int j=0; j<lines; j++) {
			System.arraycopy(currentPieces, 0, 
				compared, 0, lines);
			compared[i] = j;
			if(get_score(compared) < currentScore) {
				maxSuccessor = compared;
				return true;
			}
		}
	}
	return false;
}
```


* 마지막으로 searchSolution 에서는 다음 state 를 찾는 것을 반복하고, 다음 state 를 찾았다면 goal test 를, 찾지 못했다면 random restart 를 반복한다. random restart 는 처음 주어진 maxRestart 만큼까지만 반복한다.
* maxRestart 를 넘어까지 답을 찾지 못하면 null 을 반환하여 답을 찾지 못했다는 것을 알려준다.
* 제출한 프로그램에서는 maxRestart 를 넉넉히 10000으로 설정 했는데, N=50 일때 70~80 번정도 restart 를 하는것으로 미루어봤을 때 N 이 어마어마 하게 커지지 않는 이상 10000 번 restart 를 할 확률은 적어보인다.

```{.java}
public int[] searchSolution() {
	maxSuccessor = makeRandom();
	while(restart <= maxRestart) {
		if(goal_Test(maxSuccessor)) {
			return maxSuccessor;
		}
		if(!nextSuccessor()) {
			restart++;
			maxSuccessor = makeRandom();
		}
	}
	return null;
}
```

#### SearchTest class

* 프로그램이 처음 실행되는 main 함수가 있는 class 이다. 파일 출력과 검색을 위한 HillClimbing 객체를 생성하고, N queens 문제의 정답을 검색한다. 
* 자세한 구현은 이전 과제와 비슷 하므로 생략한다.
<br><br><br>

###  결과 분석
* N = 10, N=20, N=30, N=40, N=50 때 각각 100번씩 실행시켜 평균 시간과 평균 restart 횟수를 구해보았다.

N=10

<img width="626" alt="n10" src="https://user-images.githubusercontent.com/52916418/92688450-51124b80-f378-11ea-9d32-df7d3c7190b1.png">

N=20

<img width="626" alt="n20" src="https://user-images.githubusercontent.com/52916418/92688451-52437880-f378-11ea-922d-1004a8076f51.png">

N=30

<img width="624" alt="n30" src="https://user-images.githubusercontent.com/52916418/92688456-5374a580-f378-11ea-892a-00c6fc1dd304.png">

N=40

<img width="626" alt="n40" src="https://user-images.githubusercontent.com/52916418/92688515-70a97400-f378-11ea-9a72-042809f9d09f.png">

N=50

<img width="627" alt="n50" src="https://user-images.githubusercontent.com/52916418/92688524-743cfb00-f378-11ea-9ae4-7c684a0000f7.png">

* 전체적으로 보면 N 의 값이 커질수록, 평균 시간이 늘어나는 것은 물론 평균 restart 횟수도 증가 하였다.
* Objective function 이 명확한 근거가 없는 heuristic 이기 때문에 경우의 수가 많아질수록 잘못된 search를 자주 하는것이라 생각된다.
* 그러나 전체적으로 지난 과제인 BFS, DFS, DFID 와 비교하면 성능면에서도 좋아졌고, 특히 memory 면에서 많은 향상을 확인 할 수 있었다.








